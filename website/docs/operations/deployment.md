---
title: Deployment Guide
description: Deploy services to Kubernetes with zero-downtime rollouts, pipeline-driven workflows, private endpoint networking, and automatic health checking.
sidebar_position: 1
---

# Deployment Guide

Eve Horizon deploys your services to Kubernetes with automatic ingress, TLS, health checking, and pipeline-driven workflows. This guide covers the deployment architecture, strategies, monitoring, and recovery procedures.

## Deployment overview

Every deployment in Eve follows a consistent flow: resolve the manifest, build container images, create a release, and roll out to the target environment. The platform handles namespace creation, ingress routing, secret injection, and health verification automatically.

The deployment flow from commit to live traffic looks like this:

```mermaid
graph LR
    A[Manifest Sync] --> B[Build]
    B --> C[Release]
    C --> D[Deploy]
    D --> E[Health Check]
    E --> F[Traffic Live]
```

## Kubernetes architecture

Eve runs three core deployments in the `eve` namespace, plus ephemeral runner pods for job execution:

| Component | Type | Purpose |
|-----------|------|---------|
| **API** | Deployment | REST API, auth, project management |
| **Orchestrator** | Deployment | Job scheduling, claim/dispatch loop |
| **Worker** | Deployment | Runner pod management, build execution |
| **Postgres** | StatefulSet | Platform database with persistent volume |
| **Runner pods** | Ephemeral pods | Isolated per-job execution containers |

The worker is not deployed per-environment. It manages ephemeral runner pods that are spawned for each job attempt and destroyed after completion.

### Runner pod start-up: warm pools and spares

A new runner pod takes a few seconds to schedule and boot before it can take its job. Two instance settings let jobs skip that:

| Setting | What it keeps | Use it when |
|---|---|---|
| `runner.warm_pool.chat`, `runner.warm_pool.job` | Pre-started pods shared by every project; a job claims one and the pod is then labelled with its project | Projects not under the `strict` profile, on a cluster whose network layer applies a pod's new labels at once |
| `runner.spares.chat`, `runner.spares.job` | A spare pod per active project, created with that project's labels; a job takes one, and once that job is over a new spare is started for the project's next job | `strict` projects, and any cluster that applies a running pod's new labels late (GKE Dataplane V2, for one) |

Jobs of a `strict` project never take a shared warm pod: their network policies select pods by project label, which a warm pod gets only when claimed. On a cluster that applies label changes late, a claimed pod cannot reach the API for tens of seconds; keep `runner.warm_pool.*` at 0 there and use spares. `runner.spares.idle_seconds` (default 900) is how long an untaken spare waits before it exits, and `runner.spares.max_total` (default 4) caps them across the instance. Idle spares hold their class's resource requests on the runner nodes.

```bash
eve system settings set runner.spares.chat 1
eve system settings set runner.spares.job 1
```

When web auth is enabled, the stack also includes Supabase Auth (GoTrue), an SSO broker, and Mailpit for local email capture.

### Ingress routing

Deployed app services are accessible via Ingress resources with automatic URL generation:

```
URL pattern:   {service}.{orgSlug}-{projectSlug}-{env}.{domain}
Example:       web.acme-myapp-staging.apps.yourdomain.com
Namespace:     eve-{orgSlug}-{projectSlug}-{env}
```

Domain resolution follows a priority order:

1. **Manifest override** -- `x-eve.ingress.domain` on the service (per-app)
2. **Cluster default** -- `EVE_DEFAULT_DOMAIN` environment variable
3. **No ingress** -- if neither is set, no Ingress resource is created

For local development, Eve uses `lvh.me` which resolves to `127.0.0.1` -- no `/etc/hosts` editing required.

A service gets an Ingress only when it is public. Declare `x-eve.ingress.public: true` on every routed service: under the `strict` [security profile](/docs/guides/security-profiles), a service with ports and no `x-eve.ingress` block is private, and its next deploy removes the Ingress Eve made for it.

HTTP ingresses can be tuned per service with `x-eve.ingress.timeout` and `x-eve.ingress.max_body_size`. On nginx-backed clusters, Eve applies `proxy-read-timeout`, `proxy-send-timeout`, and body-size annotations to the default host, aliases, and custom domains. `eve env diagnose <project> <env> --json` includes `.http_ingress[]` rows showing requested and effective values plus controller support.

Custom domains are owned by exactly one environment at a time. If two environments declare the same hostname, the first binding wins and later deploys skip that hostname with an `ingress_conflict` diagnostic. Use:

```bash
eve domain list --project proj_xxx
eve domain transfer api.example.com --to staging --project proj_xxx
eve domain unbind api.example.com --project proj_xxx
```

After transferring ownership, deploy the losing environment to remove the stale Ingress and deploy the winning environment to create the new one.

### TCP ingress

Services that declare `x-eve.tcp_ingress` get a public LoadBalancer service for raw TCP listeners in addition to their normal in-cluster ClusterIP service. This is for device protocols and other long-lived TCP sessions that cannot use HTTP ingress.

`eve env diagnose <project> <env> --json` reports `.tcp_ingress[]` with each service, provider, listener, state, host, and port. Listener states are:

| State | Meaning |
|-------|---------|
| `pending` | Manifest opts in but the TCP Service is absent |
| `provisioning` | LoadBalancer exists but has no external hostname/IP yet |
| `ready` | Host and port are ready to probe |

```bash
eve tcp-ingress test <project> <env> --listener a1-gt06
eve tcp-ingress test <project> <env> --listener a1-gt06 --timeout 10 --json
```

Public TCP listeners are not admitted under the `strict` security profile.

### TLS certificates

App ingresses can be issued TLS certificates automatically via cert-manager:

| Variable | Purpose |
|----------|---------|
| `EVE_DEFAULT_TLS_CLUSTER_ISSUER` | Cert-manager issuer (e.g., `letsencrypt-prod`) |
| `EVE_DEFAULT_TLS_SECRET` | Wildcard cert secret name (optional alternative) |
| `EVE_DEFAULT_INGRESS_CLASS` | Ingress controller class (e.g., `traefik`) |

When `EVE_DEFAULT_TLS_CLUSTER_ISSUER` is set, every app ingress includes a `tls` block and cert-manager annotations so certificates are issued per host automatically.

### Private endpoint networking

Services registered as [private endpoints](/docs/guides/services-and-databases#private-endpoints) are accessible from any pod in the cluster via the `eve-tunnels` namespace. Eve creates an `ExternalName` Service that routes through the Tailscale Kubernetes Operator's egress proxy to a device on your tailnet.

From a deployment perspective, private endpoints are infrastructure — they exist independently of any specific environment or deploy cycle. Once registered with `eve endpoint add`, the in-cluster DNS name is immediately available to all deployed services, agent runtime pods, and worker runner pods. No per-environment configuration or deploy-time wiring is needed beyond setting the appropriate secrets.

Check endpoint health before deploying services that depend on private connectivity:

```bash
eve endpoint show lmstudio --verbose
eve endpoint diagnose lmstudio
```

## Deployment strategies

Eve supports two deployment paths: **pipeline deploy** and **direct deploy**, plus a **fast-path** helper for local development. The path is determined by your environment configuration.

### Pipeline deploy (recommended)

When an environment has a `pipeline` configured in the manifest, `eve env deploy` triggers that pipeline. This is the standard path for production workflows:

```yaml
environments:
  staging:
    pipeline: deploy
    pipeline_inputs:
      smoke_test: true

pipelines:
  deploy:
    steps:
      - name: build
        action: { type: build }
      - name: release
        depends_on: [build]
        action: { type: release }
      - name: deploy
        depends_on: [release]
        action: { type: deploy }
```

```bash
eve env deploy staging --ref main --repo-dir .
```

The CLI automatically syncs the manifest when `--repo-dir` points to a repository containing `.eve/manifest.yaml`, eliminating the need for a separate `eve project sync` step.

### Direct deploy

Bypass the pipeline and deploy immediately using the `--direct` flag:

```bash
eve env deploy staging --ref main --repo-dir . --direct
```

Direct deploys skip build and release steps -- useful when you already have a release or need to redeploy an existing image.

### Fast-path app deploy (local k3d)

For local k3d development, the `eh app` helper orchestrates the full build-import-deploy cycle in a single command. It builds the Docker image, imports it into the k3d cluster, and triggers a direct deploy — skipping the registry round-trip entirely:

```bash
# Build, import, and deploy in one step
eh app deploy my-project staging ../my-app

# Or run each step individually
eh app build ../my-app              # docker build
eh app import                       # k3d image import
eve env deploy my-project staging --direct --image-tag local
```

The fast path uses `--direct` and `--skip-preflight` under the hood, making the feedback loop significantly faster for local iteration. Image tags default to `local` and can be overridden with `--tag`.

:::info
`eh app` is a local development tool. For staging and production, use the standard pipeline deploy path which handles image builds, registry pushes, and release tracking.
:::

### Manifest auto-sync on deploy

When `--repo-dir` is provided and the directory contains `.eve/manifest.yaml`, the CLI:

1. Reads `.eve/manifest.yaml` from the repo directory
2. Posts the manifest YAML with the current git SHA and branch
3. Uses the returned manifest hash for the deploy request

If no manifest exists in the repo directory, the CLI falls back to fetching the latest manifest hash from the server.

## Environment variable interpolation

Manifest environment values support variable interpolation at deploy time:

| Variable | Replaced with | Example value |
|----------|---------------|---------------|
| `${ENV_NAME}` | Environment name | `staging` |
| `${PROJECT_ID}` | Project ID | `proj_01abc...` |
| `${ORG_ID}` | Organization ID | `org_01xyz...` |
| `${ORG_SLUG}` | Organization slug | `acme` |
| `${COMPONENT_NAME}` | Current service name | `api` |
| `${SSO_URL}` | Platform SSO broker URL | `https://sso.eve.example.com` |
| `${secret.KEY}` | Secret value | `${secret.DB_PASSWORD}` |
| `${managed.<svc>.<field>}` | Managed DB value | `${managed.db.url}` |

### Platform-injected variables

Eve automatically injects these environment variables into every deployed service container:

| Variable | Purpose |
|----------|---------|
| `EVE_API_URL` | Internal cluster URL for server-to-server calls |
| `EVE_PUBLIC_API_URL` | Public ingress URL for browser-facing apps |
| `EVE_SSO_URL` | SSO broker URL for app login/session bootstrap |
| `EVE_PROJECT_ID` | Current project ID |
| `EVE_ORG_ID` | Current organization ID |
| `EVE_ENV_NAME` | Current environment name |
| `EVE_SERVICE_TOKEN` | Scoped service JWT for Eve API calls, refreshed on deploy |

Use `EVE_API_URL` for backend calls from your containers. Use `EVE_PUBLIC_API_URL` for browser or client-side code. Use `EVE_SSO_URL` with `@eve/auth` and `@eve/auth-react` when adding app login.

### Service secrets

Credentials never sit in a Deployment or Job spec, on every security profile. At each deploy, Eve writes one Kubernetes Secret per service, `<env>-<service>-eve-secrets`, holding every `environment` value that references `${secret.KEY}` or `${managed.*}`, plus `EVE_SERVICE_TOKEN` and app-link tokens. Containers read them through `secretKeyRef` under the same variable names, so your app sees no change; plain values stay inline.

- A changed secret value rolls the pods at the next deploy.
- Job services (such as migrations) read their values from a Secret made for the run and removed when it ends.

## Deploying under the strict profile

When a project runs under the `strict` [security profile](/docs/guides/security-profiles), the deployer checks more before it applies anything:

- **Pod Security.** Tenant pods and job service pods run with the restricted Pod Security context and a numeric non-root user, from `x-eve.security.run_as_user` or the image's numeric `USER`. A service with neither is refused before anything is applied, with a message naming the fields. The namespace gets Pod Security `warn` and `audit` labels at `restricted` (or `baseline` after an opt-out such as `run_as_root`), and from rule set 3 `enforce` at that level once the rollout succeeds.
- **Egress policies.** The deployer writes the namespace's network policies before any workload starts; under `strict` a failure to write them fails the deploy. With host allow lists (rule set 3), the instance needs an egress provider, or deploys fail with "egress allow lists need a provider (EVE_EGRESS_FQDN_PROVIDER)".
- **Ingress isolation.** From rule set 3, pods accept connections only from the Eve API, the project's own namespaces and job runners, the ingress controller on a routed service's port, and app-link consumers with a live grant.
- **Managed database credentials.** From rule set 3, a long-running service that reads the database owner's URL or password is refused; use a declared role.

Under `audit` the same checks only record findings. A system admin can see them with `eve doctor security --project <id>` and can move a project back to `audit` at once if a fix needs platform work.

## Zero-downtime deployments

Eve uses Kubernetes rolling updates by default. When a deploy step executes, the worker applies new manifests and Kubernetes rolls out pods progressively -- new pods start before old pods terminate.

The deploy polling flow ensures the CLI waits for full health before declaring success:

```mermaid
graph TD
    A[Start Deploy] --> B{Pipeline configured?}
    B -->|Yes| C[Poll pipeline run]
    B -->|No| D[Poll health directly]
    C --> E{Pipeline status}
    E -->|succeeded| D
    E -->|failed| F[Report failure]
    E -->|running| C
    D --> G{Health status}
    G -->|ready + no active pipeline| H[Deploy complete]
    G -->|deploying| D
    G -->|degraded| I[Report degraded]
```

### Health check endpoint

The environment health endpoint is pipeline-aware -- it reports `deploying` while a pipeline run is active, preventing false-positive "ready" results from stale pods:

| Status | Meaning |
|--------|---------|
| `ready` | All pods healthy, no in-flight pipeline |
| `deploying` | Pods rolling out or pipeline active |
| `degraded` | Some pods unhealthy |
| `unknown` | Kubernetes unavailable |

A deploy is fully complete when all three conditions hold: `ready === true`, `active_pipeline_run === null`, and `status === "ready"`.

## Container registry

Eve supports three registry modes:

| Mode | Manifest value | Behavior |
|------|---------------|----------|
| **Eve-native** | `registry: "eve"` | Uses internal registry with API-issued JWT -- no external setup needed |
| **External** | `registry: { host: ..., auth: ... }` | Uses external registry with configured credentials |
| **None** | `registry: "none"` | Disables registry handling -- assumes public images |

For external registries, configure auth secrets:

```yaml
registry:
  host: ghcr.io
  namespace: example-org
  auth:
    username_secret: REGISTRY_USERNAME
    token_secret: REGISTRY_PASSWORD
```

### Worker image registry

Eve publishes pre-built worker images to public ECR for runner pods:

| Image | Contents |
|-------|----------|
| `worker-base` | Node.js, worker harness, base utilities |
| `worker-python` | Base + Python 3.11, pip, uv |
| `worker-rust` | Base + Rust 1.75, cargo |
| `worker-java` | Base + OpenJDK 21 |
| `worker-kotlin` | Base + Kotlin 2.0, JDK 21 |
| `worker-full` | All toolchains (default) |

Configure the runner image via `EVE_RUNNER_IMAGE` on the worker deployment. Pin to semantic versions in production (e.g., `worker-full:0.1.0`). Use SHA tags or `latest` only in development.

## Rollback procedures

If a deployment introduces issues, you can redeploy a known-good release:

```bash
# List recent releases
eve release list --project proj_xxx

# Deploy a specific release tag
eve env rollback staging --release rel_xxx
```

For pipeline-driven rollbacks, you can promote a previous release:

```bash
# Resolve the release from a previous deploy
eve release resolve v1.1.0

# Deploy that release to the target environment
eve env deploy production --ref <sha> --inputs '{"release_id":"rel_xxx"}'
```

## Environment lifecycle controls

Use environment lifecycle commands to manage non-running states and emergency recovery:

- **Suspend** an environment to block traffic quickly:

```bash
eve env suspend staging
```

- **Resume** from suspend without redeploying:

```bash
eve env resume staging
```

- **Check** current environment health and lock status:

```bash
eve env health <project> <env>
eve env health <project> <env> --json
```

- **Recover** failed or stuck environments:

```bash
eve env recover <project> <env>
```

- **Rollback** to a specific release:

```bash
eve env rollback staging --release rel_xxx
eve env rollback production --release rel_xxx --project proj_xxx
```

- **Reset** an environment from a clean state:

```bash
eve env reset <project> <env>
```

## Teardown and Cleanup

### Undeploy (keep config)

Take an environment offline while preserving its configuration, secrets, and history. The K8s resources are torn down but the environment record remains and can be redeployed later.

```bash
eve env undeploy <env> --project <id>
```

### Delete environment (permanent)

Permanently remove an environment and its K8s namespace. This is irreversible.

```bash
eve env delete <env> --project <id> [--force]
```

### Delete project (cascades to all environments)

Delete a project and all its environments, jobs, builds, and releases. Use `--hard` for permanent deletion.

```bash
eve project delete <id> [--hard] [--force]
```

### Delete organization (cascades to all projects)

Delete an organization and everything it contains. Use `--hard` for permanent deletion.

```bash
eve org delete <id> [--hard] [--force]
```

## Deployment monitoring

### Real-time observation

Monitor deployments with a three-terminal approach:

```bash
# Terminal 1: Pipeline/job progress
eve job follow <job-id>

# Terminal 2: Environment health
eve env diagnose <project> <env>

# Terminal 3: System-level logs
eve system logs worker
```

### Environment diagnostics

```bash
# Deep diagnostics including pod state, events, and conditions
eve env diagnose <project> <env>

# Quick health check
eve system health
```

Diagnostics include deployment drift (`current_release_id` vs. last applied release), HTTP ingress tuning, TCP ingress readiness, custom-domain ownership, pod readiness, events, and recent deploy failure context.

### Environment logs

Use `eve env logs` for service-level logs from an environment:

```bash
eve env logs <project> <env>
eve env logs <project> <env> --since 10m --tail 200
eve env logs <project> <env> --all-pods --grep "panic"
eve env logs <project> <env> --pod api --container api --previous
```

| Flag | Purpose |
|------|---------|
| `--since` | Time window (e.g., `5m`, `1h`) |
| `--tail` | Number of lines to keep (default from API) |
| `--grep` | Filter logs by text |
| `--pod` | Target a specific pod |
| `--container` | Target a specific container within a pod |
| `--previous` | Include terminated previous container logs |
| `--all-pods` | Include every pod in the environment |

## Debugging failed deploys

When a deployment fails, follow this recovery ladder:

### 1. Check the pipeline run

```bash
eve job list --phase active
eve job diagnose <job-id>
```

The `diagnose` command shows the job timeline, attempt history, error messages, and diagnostic recommendations.

### 2. Check build logs

If the failure is in the build step:

```bash
eve build list --project <project_id>
eve build diagnose <build_id>
eve build logs <build_id>
```

Common build failures include registry auth issues (verify `REGISTRY_USERNAME` and `REGISTRY_PASSWORD` secrets for custom registries), missing Dockerfiles (check `build.context` path in manifest), and workspace errors.

### 3. Check environment health

```bash
# Health endpoint with pod readiness details
eve env diagnose <project> <env>
```

### 4. Check system logs

```bash
eve system logs api
eve system logs orchestrator
eve system logs worker
```

### Common deploy errors

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | Token expired | `eve auth login` |
| `git clone failed` | Missing credentials | Set `github_token` or `ssh_key` secret |
| `service not provisioned` | Environment not created | `eve env create <env>` |
| `image pull backoff` | Registry auth failed | Verify registry credentials; use `registry: "eve"` for managed apps |
| `healthcheck timeout` | App not starting | Check app logs, verify ports in manifest |
| `ingress_conflict` | Another environment owns a hostname | `eve domain list`, then `eve domain transfer` or `eve domain unbind` |
| `readiness_timeout` | Pods deployed but readiness probes did not pass | `eve env diagnose`, then inspect pod and service logs |
| `dependency_timeout` | A dependency service did not become healthy | `eve env logs <dependency>` and healthcheck settings |
| Refused, naming `x-eve.security.run_as_user` | Under `strict`, the image `USER` is a name, root or unset | Set a numeric `USER` in the Dockerfile, or `x-eve.security.run_as_user` |
| Refused, naming `${managed.<db>.roles.<role>.url}` | Under `strict`, a long-running service reads the owner URL | Declare a database role and use its URL |
| `egress allow lists need a provider (EVE_EGRESS_FQDN_PROVIDER)` | The instance has no egress provider for a `strict` project | Platform operator configures one; keep the project on `audit` until then |

## Workspace janitor

Production deployments require active disk management for agent workspaces. The worker runs a janitor that enforces budgets and TTLs:

| Variable | Purpose |
|----------|---------|
| `EVE_WORKSPACE_MAX_GB` | Total workspace budget per instance |
| `EVE_WORKSPACE_MIN_FREE_GB` | Hard floor -- refuse new claims below this |
| `EVE_WORKSPACE_TTL_HOURS` | Idle TTL for job worktrees |
| `EVE_SESSION_TTL_HOURS` | Idle TTL for session workspaces |
| `EVE_MIRROR_MAX_GB` | Cap for bare git mirrors |

The janitor uses LRU eviction when over budget and TTL cleanup for idle worktrees. In Kubernetes, per-attempt PVCs are deleted after completion.

### Runner pod reaper

The worker runs a periodic reaper that cleans up orphaned runner pods and PVCs after job completion, preventing resource leaks if the worker restarts mid-poll:

| Variable | Purpose |
|----------|---------|
| `EVE_RUNNER_REAPER_ENABLED` | Enable the pod reaper |
| `EVE_RUNNER_REAPER_INTERVAL_MS` | Sweep interval |
| `EVE_RUNNER_REAPER_GRACE_SECONDS` | Grace period before cleanup |

## Runtime modes

Eve supports two runtime modes for different stages of development:

| Aspect | Docker Compose | Kubernetes (k3d) |
|--------|----------------|-------------------|
| Startup time | ~10 seconds | ~60 seconds |
| Resource usage | Lower | Higher |
| Production parity | Moderate | High |
| Runner pods | No (local process) | Yes (ephemeral pods) |
| Primary use | Daily dev, quick iteration | Integration testing, staging, production |

For local Kubernetes development:

```bash
# Start the local k3d cluster
eve local up

# Check health
eve local health

# Stop when done
eve local down
```

:::info
Docker Compose mode is for development only. It exposes services on localhost with simple defaults and should never run in shared or internet-exposed environments.
:::

## CLI reference

| Command | Purpose |
|---------|---------|
| `eve env deploy <env> --ref <sha>` | Deploy to an environment |
| `eve env deploy <env> --ref <sha> --direct` | Bypass pipeline, deploy directly |
| `eve env diagnose <project> <env>` | Deep environment diagnostics |
| `eve job follow <job-id>` | Stream deployment job logs |
| `eve job diagnose <job-id>` | Full job diagnostic |
| `eve build diagnose <build-id>` | Build failure diagnostic |
| `eve system health` | Quick platform health check |
| `eve system logs <service>` | View platform service logs |
| `eve env suspend <env>` | Temporarily block traffic to an environment |
| `eve env resume <env>` | Restore a suspended environment |
| `eve env health <project> <env>` | Inspect health and readiness state |
| `eve env recover <project> <env>` | Recover a degraded or broken environment |
| `eve env rollback <env> --release <id>` | Roll back to a previous release |
| `eve env reset <project> <env>` | Recreate environment resources from scratch |
| `eve env undeploy <env> --project <id>` | Tear down K8s deployment, keep config |
| `eve project delete <id> [--hard] [--force]` | Delete project and cascade to all environments |
| `eve org delete <id> [--hard] [--force]` | Delete organization and cascade to all projects |
| `eve release list --project <id>` | List releases for rollback |
| `eve local up` | Start local k3d cluster |
| `eve local health` | Check local cluster health |
| `eve endpoint list` | List private endpoints for an org |
| `eve endpoint show <name>` | Show endpoint details and cluster DNS |
| `eve endpoint diagnose <name>` | Run connectivity diagnostics on an endpoint |
| `eh app deploy <project> <env> [dir]` | Fast-path build, import, and deploy to local k3d |

See [CLI Commands](/docs/reference/cli-commands) for the full command reference.
