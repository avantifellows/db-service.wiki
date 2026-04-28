# db-service: EC2 → ECS Fargate Migration Plan

## Current State

- Phoenix/Elixir app running as raw BEAM process on EC2 (`t3.small`) via `mix phx.server`
- No Docker, no OTP release, no external process-manager supervision (OTP supervision tree exists internally)
- PostgreSQL on RDS (`af-database`, `db.t4g.large`, Postgres 14.17)
- Deploy: GitHub Actions → SSH → git pull → mix compile → restart
- No TLS, no load balancer, no health checks, no centralized logging

## Target State

- Dockerized OTP release running on ECS Fargate
- TLS via shared `af-load-balancer` ALB (`*.avantifellows.org` wildcard cert)
- CloudWatch Logs for centralized logging
- All config via ECS task definition environment variables
- GitHub Actions → ECR push → ECS deploy (rolling update)
- Health check endpoint for ALB target group
- CSV imports stored in S3 (multi-task safe)
- **Infrastructure managed via Terraform** (parameterized for staging/prod)
- **Staging first** (`staging-db.avantifellows.org`), then prod (`db.avantifellows.org`)

## Decisions Made

| Decision | Choice |
|----------|--------|
| ALB | Reuse `af-load-balancer` (shared, host-based routing) |
| ECS Cluster | Dedicated `db-service` cluster |
| ECR Repository | Single repo, environment-specific image tags |
| Secrets management | ECS task definition environment variables (all config, including secrets) |
| CSV uploads | S3 bucket (required for auto-scaling with multiple tasks) |
| Google credentials | `GOOGLE_CREDENTIALS_JSON` env var (raw JSON string) |
| IaC | Terraform, parameterized by environment |
| Staging domain | `staging-db.avantifellows.org` |
| Production domain | `db.avantifellows.org` |
| Log retention | 30 days |
| CI AWS credentials | Dedicated IAM user `db-service-ci-deploy`, GitHub secrets prefixed `DB_SERVICE_` |
| mix.lock | Un-ignore (commit to repo for reproducible Docker builds) |
| Task sizing | 0.5 vCPU / 1 GB, 1-3 tasks (auto-scaling on CPU 70%) |

## Phase Index

- [[Current Infrastructure]]
- [[Phase 0: Pre-Migration Code Changes]]
- [[Phase 1: Terraform Project Setup]]
- [[Phase 2: Dockerize]]
- [[Phase 3: ECS Task Definition & Service]]
- [[Phase 4: CI/CD Pipeline]]
- [[Phase 5: Migration Execution]]
