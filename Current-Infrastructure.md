# db-service Infrastructure & Deployment

## Overview

db-service is a Phoenix/Elixir application deployed on **bare EC2 instances** in AWS **ap-south-1** (Mumbai). There is no containerization (Docker) or orchestration (ECS/K8s) — the Elixir app runs directly via `mix phx.server` in detached mode. Deployment is automated through GitHub Actions workflows that SSH into the EC2 instances.

---

## Environments

### Production

| Resource | Details |
|----------|---------|
| **EC2 Instance** | `af-db` / `i-059a8afe4ba3b5205` |
| **Instance Type** | `t3.small` (2 vCPU, 2 GB RAM) |
| **Public IP** | `3.108.135.26` |
| **EBS Volume** | 20 GB gp2 |
| **App Path** | `/var/www/html/db-service-prod/` |
| **App Port** | Configured via `PRODUCTION_PORT` secret (kill script targets 8080) |
| **Security Group** | `launch-wizard-9` (`sg-0d1e68f91926f26e7`) |
| **RDS Instance** | `af-database` |
| **RDS Class** | `db.t4g.large` (2 vCPU, 8 GB RAM) |
| **RDS Engine** | PostgreSQL 14.17 |
| **RDS Storage** | 148 GB gp2 (storage encrypted) |
| **RDS Endpoint** | `af-database.ct2k2vwmh0ce.ap-south-1.rds.amazonaws.com:1357` |
| **RDS Backups** | 7-day retention, daily window 17:54–18:24 UTC |
| **RDS Multi-AZ** | No |
| **Deploy Trigger** | Push to `release` branch |

### Staging

| Resource | Details |
|----------|---------|
| **EC2 Instance** | `staging-af-db` / `i-0efdebba928428d19` |
| **Instance Type** | `t2.small` (1 vCPU, 2 GB RAM) |
| **Public IP** | `13.233.126.27` |
| **EBS Volume** | 8 GB gp3 |
| **App Path** | `/var/www/html/db-service/` |
| **App Port** | Configured via `STAGING_PORT` secret (deploy script targets 4000) |
| **Security Group** | `AF-DB` (`sg-06cd641826dd8e4b3`) |
| **RDS Instance** | `staging-af-db` |
| **RDS Class** | `db.t4g.small` (2 vCPU, 2 GB RAM) |
| **RDS Engine** | PostgreSQL 16.8 |
| **RDS Storage** | 20 GB gp2 |
| **RDS Endpoint** | `staging-af-db.ct2k2vwmh0ce.ap-south-1.rds.amazonaws.com:1357` |
| **RDS Backups** | Disabled (0-day retention) |
| **RDS Multi-AZ** | No |
| **Deploy Trigger** | PR to `main` or manual workflow_dispatch |

Both RDS instances use a **non-standard port (1357)** instead of the default 5432.

---

## Networking & DNS

### Domain

- Hosted zone: `avantifellows.org` (Route53, zone `Z07416201O7H3W00UKZYD`)
- **No DNS record exists** that points to the db-service EC2 instances directly. The app is accessed by IP or through an application that knows the endpoint.
- There is an ALB (`af-load-balancer`) but its HTTPS listener rules only route `superset.avantifellows.org` and `scripts.avantifellows.org` — **db-service is not behind the load balancer**.

### Security Groups

**Production EC2** (`launch-wizard-9`): Ports 22, 80, 443, 4000 open to `0.0.0.0/0`

**Staging EC2 + Both RDS** (`AF-DB`): Ports 22, 80, 443, 4000, 5432, 1357 open — notably **port 5432 and 1357 (Postgres) are open to 0.0.0.0/0**. The RDS instances are publicly accessible.

### TLS/SSL

There is **no TLS termination** for db-service. The app serves plain HTTP on its port. No reverse proxy (nginx, Caddy) is configured in front of it. The Phoenix endpoint config sets `url: [host: host, port: 443]` for URL generation but the actual HTTP listener is unencrypted.

---

## CI/CD Pipelines

All workflows are in `.github/workflows/`.

### 1. `ci.yml` — Continuous Integration

- **Trigger**: All PRs (no branch filter) and pushes to `main`
- **Runs**: Format check, Credo (linting), Dialyzer (type analysis)
- **Tests**: Commented out (`mix test` is skipped)
- **Services**: PostgreSQL 13 container for CI
- **Caching**: deps, `_build`, PLTs, yarn

### 2. `staging_deploy.yml` — Staging Deployment

- **Trigger**: PRs to `main`, or manual dispatch with branch name
- **Environment**: `staging` (GitHub environment)
- **Process**:
  1. SSH into EC2 with private key from GitHub Secrets
  2. Update `config/.env` with staging secrets via `sed`
  3. Kill process on port 4000 (`fuser -k`)
  4. `git fetch` + `git checkout` the PR branch
  5. `mix deps.get` → `deps.compile` → `ecto.migrate` → `phx.swagger.generate` → `assets.deploy`
  6. Kill port 4000 again, start with `nohup` + `--detached`
  7. Health check: curl `http://localhost:4000/api/session?limit=1` for HTTP 200 (warning only — does not fail the workflow)

### 3. `production_deploy.yml` — Production Deployment

- **Trigger**: Push to `release` branch
- **Process**:
  1. SSH into EC2, update `config/.env` with production secrets
  2. `git pull origin release`
  3. Build first (deps, compile, migrate, swagger, assets) — if build fails, old server stays running
  4. Kill process on port 8080 via `/var/www/html/kill_process_on_port_8080.sh`
  5. Start with `--detached` mode (no nohup, no health check)
- **Extra secrets**: `PRODUCTION_DASHBOARD_USER`, `PRODUCTION_DASHBOARD_PASS` (written to `.env` as `DASHBOARD_USER`, `DASHBOARD_PASS`) for admin routes

### 4. `run_migrations.yml` — Staging Migration Runner

- **Trigger**: PRs that modify `priv/repo/migrations/**`
- **Gated**: Uses GitHub `Staging` environment (approval requirements configured in repo settings, not in YAML)
- **Process**:
  1. SSH in, back up `config/.env` (since git checkout would overwrite it)
  2. Checkout PR branch, restore `.env`, run `mix ecto.migrate`
  3. Switch back to `main`, restore `.env`, clean up backup

---

## How the App Runs

The application runs as a **raw BEAM process** — not inside a container, systemd service, or OTP release. The deployment scripts start it with:

```bash
# Staging
nohup sudo env MIX_ENV=prod elixir --erl "-detached" -S mix phx.server > /tmp/phx_server.log 2>&1 &

# Production
sudo MIX_ENV=prod elixir --erl "-detached" -S mix phx.server
```

Key characteristics:
- **No process supervisor** (systemd, upstart, etc.) — if the BEAM crashes, nothing restarts it
- **No graceful shutdown** — staging kills with `fuser -k 4000/tcp`; production uses an external script
- **No connection draining** — active requests are dropped during deploy
- **Runs as root** (`sudo`) — the entire app runs with root privileges
- **No OTP release** — runs from source via `mix`, not a compiled release binary
- **Logs**: Staging writes to `/tmp/phx_server.log`; production has no stdout redirect

### Background Jobs

Uses **Oban** with a single queue (`imports: 10` max workers) for CSV import processing. Oban runs in-process — no separate worker nodes.

### Google Cloud Integration

Uses **Goth** for Google service account authentication (Google Sheets API). Requires `PATH_TO_CREDENTIALS` env var pointing to a service account JSON file.

---

## Secrets Management

Secrets are managed through **GitHub Actions Secrets** and written to `config/.env` on the EC2 instances during deployment via `sed` replacements.

| `.env` Key | GitHub Secret (Staging) | GitHub Secret (Production) |
|------------|------------------------|---------------------------|
| DATABASE_URL | `STAGING_DATABASE_URL` | `PRODUCTION_DATABASE_URL` |
| SECRET_KEY_BASE | `STAGING_SECRET_KEY_BASE` | `PRODUCTION_SECRET_KEY_BASE` |
| PHX_HOST | `STAGING_PHX_HOST` | `PRODUCTION_PHX_HOST` |
| WHITELISTED_DOMAINS | `STAGING_WHITELISTED_DOMAINS` | `PRODUCTION_WHITELISTED_DOMAINS` |
| POOL_SIZE | `STAGING_POOL_SIZE` | `PRODUCTION_POOL_SIZE` |
| PORT | `STAGING_PORT` | `PRODUCTION_PORT` |
| BEARER_TOKEN | `STAGING_BEARER_TOKEN` | `PRODUCTION_BEARER_TOKEN` |
| DASHBOARD_USER | — | `PRODUCTION_DASHBOARD_USER` |
| DASHBOARD_PASS | — | `PRODUCTION_DASHBOARD_PASS` |

---

## Architecture Diagram

```
                    Internet
                       │
                       ▼
               ┌───────────────┐
               │  EC2: af-db   │
               │  t3.small     │
               │  3.108.135.26 │
               │               │
               │ ┌───────────┐ │         ┌─────────────────────────┐
               │ │  PROD     │ │         │  RDS: af-database       │
               │ │  :8080    │─┼────────▶│  db.t4g.large           │
               │ │  mix phx  │ │         │  PostgreSQL 14.17       │
               │ └───────────┘ │         │  148 GB, port 1357      │
               └───────────────┘         └─────────────────────────┘

           ┌────────────────────┐
           │ EC2: staging-af-db │
           │ t2.small           │
           │ 13.233.126.27     │
           │                    │        ┌─────────────────────────┐
           │ ┌────────────────┐ │        │  RDS: staging-af-db     │
           │ │  STAGING       │ │        │  db.t4g.small           │
           │ │  :4000         │─┼───────▶│  PostgreSQL 16.8        │
           │ │  mix phx       │ │        │  20 GB, port 1357       │
           │ └────────────────┘ │        └─────────────────────────┘
           └────────────────────┘

    GitHub Actions ──SSH──▶ EC2 (deploy via git pull + mix)
```

---

## Infrastructure Concerns

### Security
1. **RDS publicly accessible** with Postgres port open to `0.0.0.0/0`
2. **App runs as root** — any vulnerability gives full system access
3. **No TLS** — API traffic (including bearer tokens) travels unencrypted
4. **SSH open to 0.0.0.0/0** on both instances

### Reliability
1. **No process supervision** — a crash means manual intervention
2. **No load balancer** in front of db-service — single point of failure
3. **No Multi-AZ** on either RDS instance
4. **Ungraceful deployment** — active requests dropped during deploy

### Operations
1. **No infrastructure as code** — EC2/RDS were manually provisioned
2. **No containerization** — environment drift between local dev and production
3. **No centralized logging** — must SSH into EC2 to view logs
4. **No automated rollback** — a bad deploy requires manual intervention

---

*Generated 2026-04-25 from live AWS account inspection and codebase analysis.*
