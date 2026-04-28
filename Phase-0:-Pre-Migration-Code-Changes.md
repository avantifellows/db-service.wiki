# Phase 0: Pre-Migration Code Changes

These are code-level changes that need to happen **before** we containerize the app. The idea is to make and test them while still running on EC2, so we can verify each change independently without also debugging Docker/ECS issues at the same time.

---

### 1. Add Health Check Endpoint

**What's happening now:** There is no health check endpoint. The app runs on EC2 and we just SSH in to check if it's alive.

**Why this needs to change:** When we move to Fargate, an Application Load Balancer (ALB) sits in front of the app and routes traffic to it. The ALB needs a URL it can ping periodically to know whether the app is healthy. If the health check fails, the ALB stops sending traffic to that container and ECS replaces it with a new one.

**What to do:** Create a `GET /api/health` endpoint that returns HTTP 200. It should also check that the database is reachable (e.g., run a simple query), so the health check catches DB connectivity issues too.

**Files to create/modify:**
- Create `lib/dbservice_web/controllers/health_controller.ex`
- Add route in `lib/dbservice_web/router.ex` (outside the auth pipeline)

---

### 2. Replace File Logger with Console Logger

**What's happening now:** The app writes logs to a file on disk (`logs/info.log`). This is configured in `config/config.exs` using the `:logger` file backend, and it applies to all environments including production.

**Why this needs to change:** Fargate containers have ephemeral storage — when a container stops, everything on its filesystem is gone. Fargate captures anything written to stdout/stderr and forwards it to CloudWatch Logs automatically. We just need to tell Elixir's logger to write to the console instead of a file.

**What to do:** Override the logger config in `config/prod.exs` to use only the console backend:

```elixir
config :logger, backends: [:console]
```

---

### 3. Refactor Google Credentials Loading

**What's happening now:** The app reads a service account JSON file from disk via the `PATH_TO_CREDENTIALS` environment variable.

**Why this needs to change:** In Fargate, we can't easily put a credentials file on disk inside the container. The standard approach for containers is to pass the entire JSON content as an environment variable.

**What to do:** Update `lib/dbservice/application.ex` to support a new env var `GOOGLE_CREDENTIALS_JSON` that contains the raw JSON string (not a file path). Fall back to `PATH_TO_CREDENTIALS` for backward compatibility.

---

### 4. Configure OTP Release

**What's happening now:** The app runs from source code using `mix phx.server`. This requires the full Elixir toolchain at runtime.

**Why this needs to change:** An OTP release is a compiled, self-contained package — no Elixir or Mix needed at runtime. This means a smaller Docker image, faster startup, and is the standard way to deploy Elixir apps in production.

**Important gotcha:** When you run an OTP release with `bin/dbservice start`, Phoenix doesn't automatically start listening for HTTP requests — you have to explicitly configure `server: true`.

**Files to create/modify:**
- Add `releases` config to `mix.exs`
- Create `rel/env.sh.eex` with `export PHX_SERVER=true`
- Add server config to `config/runtime.exs`
- Create `lib/dbservice/release.ex` with a `migrate/0` function

---

### 5. Move CSV Upload Storage to S3

**What's happening now:** CSV uploads are saved to `priv/static/uploads/` on the local filesystem. An Oban background job picks up the file path and processes it.

**Why this needs to change:** On Fargate with auto-scaling (1–3 tasks), Task A might receive the upload but Task B picks up the Oban job — and the file only exists on Task A's filesystem. Even with a single task, Fargate's filesystem is ephemeral.

**What to do:** Upload CSVs to an S3 bucket instead. The Oban job stores the S3 key, and any task can download the file to process it.

**Files to modify:**
- `lib/dbservice/data_import.ex` — write CSV to S3 instead of local disk
- `lib/dbservice/utils/import_worker.ex` — read CSV from S3
- Add `ex_aws` and `ex_aws_s3` dependencies to `mix.exs`
- Add `CSV_BUCKET` environment variable

**S3 Bucket:** `db-service-{environment}-csv-imports`, created by Terraform per environment.

**Mapping of local file operations to S3 equivalents:**

| Local Operation | S3 Equivalent |
|----------------|---------------|
| `File.write` | `ExAws.S3.put_object` |
| `File.read` / `File.read!` | `ExAws.S3.get_object` |
| `File.rm` | `ExAws.S3.delete_object` |
| `File.mkdir_p!` | Not needed (S3 has no directories) |
| `File.stat` | `ExAws.S3.head_object` |
| `File.stream!` | Download to `/tmp` then stream |

---

### 6. Fix Dotenvy to Read System Environment Variables

**What's happening now:** Dotenvy's `source()` calls only read from `.env` files on disk.

**Why this needs to change:** On ECS Fargate, environment variables are injected into the container's system environment via the task definition — there are no `.env` files. Without `System.get_env()` in the `source()` calls, `env!()` won't see any of the ECS-injected variables and the app will crash on startup.

**What to do:** Add `System.get_env()` to every `source()` call:

```elixir
# Before:
source(["config/.env", "config/.env.#{config_env()}"])
# After:
source(["config/.env", "config/.env.#{config_env()}", System.get_env()])
```

**Files to update:**
1. `config/runtime.exs` (line 4)
2. `lib/dbservice/application.ex` (line 12)
3. `lib/dbservice_web/router.ex` (lines 151 and 206)
4. `lib/dbservice_web/plugs/authentication_middleware_plug.ex` (line 17)
5. `lib/dbservice_web/plugs/domain_whitelist_plug.ex` (line 27)

---

### 7. Fix Production Endpoint Security

**What's happening now:** Production endpoint has `debug_errors: true` and `check_origin: false`.

**Why this needs to change:** On Fargate behind the ALB, the app will be publicly accessible. `debug_errors: true` leaks stack traces; `check_origin: false` weakens CSRF protection.

**What to do in `config/runtime.exs`:**
- Set `debug_errors: false`
- Set `check_origin` to allowed origins list or `true`

---

### 8. Fix Dashboard Auth Defaults

**What's happening now:** The router reads credentials using `env!("DASHBOARD_USER", :string!)` which rejects empty strings. But Terraform defaults these to `""`.

**Why this needs to change:** Empty defaults in Terraform → app crash on startup.

**What to do:** Make `dashboard_user` and `dashboard_pass` required variables in Terraform (no defaults).

---

### 9. Configure Oban Shutdown Grace Period

**What's happening now:** Oban's default `shutdown_grace_period` is 15 seconds.

**Why this needs to change:** ECS `stopTimeout` is 120 seconds, but Oban will still kill jobs after 15 seconds, interrupting long-running CSV imports.

**What to do:** Set Oban's `shutdown_grace_period` to match:

```elixir
config :dbservice, Oban,
  repo: Dbservice.Repo,
  plugins: [Oban.Plugins.Pruner],
  queues: [imports: 10],
  shutdown_grace_period: 120_000
```
