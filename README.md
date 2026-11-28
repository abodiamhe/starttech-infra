# starttech-infra

Terraform for the StartTech platform on AWS (region `eu-west-1`): VPC, EKS, S3, CloudFront,
ElastiCache Redis and ECR. The application code and Kubernetes manifests are in
[`starttech-application`](https://github.com/abodiamhe/starttech-application).

## Architecture

```
Browser --HTTPS--> CloudFront (one distribution)
                    |-- /*      -> S3 bucket (React build)      origin "S3-Frontend", via OAC
                    |-- /api/*  -> ALB (HTTP) -> EKS pods :8080  origin "ALB-Backend"
                                                  |-> ElastiCache Redis (private subnets)
                                                  |-> MongoDB Atlas (out through the NAT gateway)
```

## Resources

| Resource | Name |
|---|---|
| VPC (10.0.0.0/16, 2 public + 2 private subnets, NAT, IGW) | `starttech-vpc` |
| EKS cluster (1.34) | `starttech-cluster` |
| Managed node group (2 x t3.medium) | `starttech-node-group` |
| S3 bucket (private, public access blocked) | `starttech-frontend-bucket-<account-id>` |
| ElastiCache Redis (1 node, cache.t3.micro) | `starttech-redis` |
| ECR repository | `starttech-backend-api` |
| CloudFront origins | `S3-Frontend`, `ALB-Backend` |
| Read-only grader user | `start-tech-grader` |

## Layout

```
terraform/            root module (main.tf, variables.tf, outputs.tf, terraform.tfvars.example)
terraform/modules/    networking, eks, storage, cdn, database
scripts/              deploy-infrastructure.sh (Terraform + AWS Load Balancer Controller install)
.github/workflows/    infrastructure-deploy.yml
```

## How it is deployed

1. **One-time bootstrap (manual):** create the S3 bucket for Terraform state, then run
   `terraform apply` locally once. This creates the GitHub OIDC provider and the pipeline role.
2. **Load Balancer Controller:** installed with Helm by `scripts/deploy-infrastructure.sh`
   (Terraform creates its IAM role; the Helm release is kept outside Terraform on purpose, because
   the Helm provider needs the cluster to exist before it can configure itself).
3. **Pipeline:** every push to `main` that changes `terraform/` runs
   `terraform fmt -check`, `validate`, `plan` and `apply -auto-approve`, authenticated with
   GitHub OIDC (no stored AWS keys).

Pipeline variables (repo Settings, Actions variables): `AWS_ROLE_ARN`, `ALB_DNS_NAME`.

## The ALB / CloudFront handoff

The ALB is created by the Kubernetes Ingress, after Terraform runs, but CloudFront needs its DNS
name. So `alb_dns_name` is a Terraform variable (placeholder on the first apply). After the
Ingress exists:

1. `kubectl get ingress backend-api` and copy the ADDRESS.
2. Set it as the GitHub Actions variable `ALB_DNS_NAME` and re-run the pipeline.

Set it in GitHub, not only locally: CI is the source of truth, and a run without it would reset
the origin to the placeholder. If the Ingress is ever deleted and recreated, the ALB address changes
and this step must be repeated.

## Design decisions

- **One CloudFront distribution** serves the SPA and proxies `/api/*`, so the browser only ever
  talks to one HTTPS origin. This removes the mixed-content problem without buying a domain.
- **SPA routing:** CloudFront maps S3 403/404 responses to `/index.html` with status 200, so
  refreshing a client-side route works.
- **API behavior:** TTLs are 0, and all headers, cookies and query strings are forwarded. This uses
  `forwarded_values` (legacy but explicit), so the settings are visible in the code.
- **OAC** (not the older OAI) is used for S3; the bucket policy only allows this distribution.
- **Redis** accepts traffic only from the EKS cluster security group.

## Known trade-offs

- CloudFront's 403/404 rewrite applies to the whole distribution, including `/api/*`. The API
  therefore avoids 403/404 for application errors (see the application README).
- The ALB is reachable over HTTP from the internet, so it can be called without going through
  CloudFront. Production would restrict its security group to CloudFront's address ranges.
- `terraform apply -auto-approve` has no human gate (required here). Production would add a plan
  review or a protected GitHub Environment.
- The pipeline roles are broad: the Terraform role is effectively admin, and the application role
  has cluster-admin through an EKS access entry. Production would scope both down.
- A single NAT gateway saves cost but is a single point of failure.

## Cost and teardown

EKS, two t3.medium nodes, a NAT gateway and an ALB cost roughly a few dollars per day. To tear
down: `kubectl delete -f k8s/` first (so the ALB is removed), then `terraform destroy`.