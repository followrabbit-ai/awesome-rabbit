# Rabbit BQ Reverse Proxy

**Rabbit BQ Reverse Proxy** is a lightweight, transparent reverse proxy that sits between your BigQuery clients and the Google BigQuery API. It forwards all traffic unchanged while selectively optimizing job submissions to reduce your BigQuery costs — with zero changes to your existing queries, tools, or workflows.

> This package deploys the current generation of the proxy (service name `bq-reverse-proxy`). It replaces the earlier `bq-proxy` service; if you are running the old proxy, see [Migrating from the old BQ Proxy](#migrating-from-the-old-bq-proxy).

## How It Works

```
┌──────────────┐         ┌──────────────────┐         ┌──────────────────────┐
│  Your Tools  │         │ BQ Reverse Proxy │         │  BigQuery API        │
│  (Looker,    │──req──▶ │                  │──req──▶ │  bigquery.googleapis │
│   dbt, etc.) │◀─res──  │    Cloud Run     │◀─res──  │  .com                │
└──────────────┘         └────────┬─────────┘         └──────────────────────┘
                                  │
                          ┌───────▼───────┐
                          │  Rabbit API   │
                          │  (Optimizer)  │
                          └───────────────┘
```

1. **Your BigQuery clients** send requests to the proxy instead of directly to `bigquery.googleapis.com`.
2. **The proxy forwards everything transparently** — reads, metadata calls, and results stream through unchanged. Only two endpoints are ever intercepted: `jobs.insert` and `jobs.query` (job submissions).
3. **For job submissions**, the proxy consults Rabbit's BQ Job Optimizer to determine the most cost-effective execution strategy (e.g., routing to reservations vs. on-demand pricing). All optimization behavior — pricing mode, reservations, enabled optimizations — is configured on the Rabbit side, keyed by your API key. There is nothing to tune in the proxy itself.
4. **The optimized request** is forwarded to BigQuery. If anything goes wrong during optimization — timeout, error, oversized body — the **original request is forwarded unchanged** (fail-open design).

### Key Properties

- **Zero client changes** — point your BigQuery endpoint to the proxy URL and everything works.
- **Fail-open** — if the optimizer is unreachable or returns an error, the original query runs as-is. Your workloads are never blocked.
- **Bounded optimizer response** — the proxy checks what the optimizer changed before forwarding it, and rejects anything outside the pricing surface. See [What the optimizer may change](#what-the-optimizer-may-change).
- **Streaming** — responses are streamed, not buffered. Even large result sets pass through without extra memory overhead.
- **No credential handling** — OAuth tokens from your clients pass through to BigQuery untouched. The proxy does not store, inspect, or refresh credentials, and its service account needs no BigQuery permissions.
- **Stateless & single-tenant** — one deployment per organization. No datastore, no cache, no query logging.

### What the optimizer may change

The optimizer's answer **replaces your request body**, and BigQuery then runs it
under *your* credentials. Since proxy image `v0.3.0` the proxy bounds what that
answer is allowed to touch, so a compromised or simply buggy optimizer response
cannot turn into a different job.

Only the pricing surface may differ from what your client sent:

| May change | Why |
| --- | --- |
| `configuration.reservation` | the routing decision itself |
| `configuration.labels.rabbit-*` | attribution (optimization id, reservation hash, source project) |
| the query text | statement-level routing, by insertion only — see below |

Everything else is protected by omission: **destination table, write/create
disposition, default dataset, `jobReference`, `dryRun`, and the load/copy/extract
configurations**.

The query text is checked by inverse rather than by allowlist. Statement-level
routing rewrites by pure insertion — it splices `SET @@reservation = '...';` into
your SQL and never deletes or alters your own text — so the proxy strips the
injected statements and requires the remainder to equal your original byte for
byte. With statement-level routing off, nothing is injected and the rule reduces
to "the SQL must be identical". A response cannot claim a mode it was not granted,
and it cannot remove a reservation you pinned yourself.

A violation is treated like any other optimizer failure: your original request is
forwarded unchanged and `bq_proxy_fail_open_total{reason="unexpected_body_change"}`
increments. A bad response degrades to *not optimized*, never to *a different job*.

**Redirects are not followed.** Go strips `Authorization` and `Cookie` across a
cross-host redirect but not custom headers, so a `3xx` could have carried
`rabbit-api-key` — and, on a 307/308, the request body — to the redirect target.
All outbound clients now surface a `3xx` as a non-2xx and fail open instead
(`v0.3.0`).

### Limitations

- Only the global BigQuery endpoint (`https://bigquery.googleapis.com`) is supported. Regional endpoints (`bigquery.<region>.rep.googleapis.com`) are not supported yet.
- Only the BigQuery REST API is proxied. The current proxy does not implement forwarding to the BigQuery Storage Read/Write API (`bigquerystorage.googleapis.com`, gRPC); leave those endpoints at their Google defaults. Cloud Run [supports end-to-end HTTP/2](https://cloud.google.com/run/docs/configuring/http2), but enabling it alone does not add Storage API support to this proxy. Some Storage Read failures cause Simba JDBC to fall back to paged REST downloads, which can increase large-result fetch times. Rabbit optimizes job submission; Storage API traffic does not need to pass through the Rabbit reverse proxy.

## Prerequisites

Before deploying, ensure you have:

1. **A GCP project** with the following APIs enabled:
  - Service Usage API (`serviceusage.googleapis.com`) — required to enable and manage the other APIs. On a brand-new project this is often disabled; enable it first (Console: [enable here](https://console.developers.google.com/apis/api/serviceusage.googleapis.com/overview), or `gcloud services enable serviceusage.googleapis.com --project YOUR_PROJECT`).
  - Cloud Run API (`run.googleapis.com`)
  - IAM API (`iam.googleapis.com`) — Terraform creates a runtime service account for the proxy
  - BigQuery API (`bigquery.googleapis.com`)

  Enable them all in one command:

  ```bash
  gcloud services enable \
    serviceusage.googleapis.com \
    run.googleapis.com \
    iam.googleapis.com \
    bigquery.googleapis.com \
    --project YOUR_PROJECT
  ```

  If you store the Rabbit API key in Secret Manager (recommended — see [Storing the API Keys in Secret Manager](#storing-the-api-keys-in-secret-manager)), also enable `secretmanager.googleapis.com`.
2. **Terraform** >= 1.6 installed locally ([install guide](https://developer.hashicorp.com/terraform/install)), with the **Google provider >= 7.7.0** (the release that promoted `default_uri_disabled` to GA — the module pins `>= 7.7.0, < 8.0`). If you are upgrading from an older pin, run `terraform init -upgrade`.
3. **gcloud CLI** authenticated with a principal that has permissions to create Cloud Run services, service accounts, and IAM bindings. You need **two** logins:
  - `gcloud auth login` — for gcloud CLI commands
  - `gcloud auth application-default login` — Terraform's Google provider authenticates via [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials) (ADC), which is separate from your gcloud CLI login. Without ADC, `terraform plan`/`apply` fails with a credentials error.
4. **A Rabbit API key** — create one yourself in the Rabbit UI at [app.followrabbit.ai/api-keys](https://app.followrabbit.ai/api-keys) (no need to contact Rabbit support). Without it the proxy runs in pass-through mode (no optimization).
5. **On-demand reservation overrides allowed in BigQuery** — set `reservation_override_mode` to `ALLOW_ANY_OVERRIDE` on every project that runs jobs through the proxy, in every region those jobs run in (or once per region on the organization). See [Allowing on-demand reservation overrides](#allowing-on-demand-reservation-overrides) below.

### Allowing on-demand reservation overrides

When the optimizer decides a job is cheaper on-demand than on your reservation, the proxy adds `"reservation": "none"` to the job. That is a per-job *reservation override*: it tells BigQuery to ignore the project's reservation assignment and bill this one job on-demand.

BigQuery gates such overrides with the regional [`reservation_override_mode`](https://docs.cloud.google.com/bigquery/docs/default-configuration) configuration setting (Preview):

| Value | Effect |
| --- | --- |
| `ALLOW_ANY_OVERRIDE` | All overrides are allowed, including forcing on-demand (`none`). **Required for the optimizer.** |
| `DENY_OVERRIDE_TO_NONE` (default) | Overrides to another reservation are allowed, but overrides to on-demand (`none`) fail. |
| `DENY_ANY_OVERRIDE` | Any attempt to override the assigned reservation fails. |

With the default, BigQuery **rejects** every job the optimizer routes to on-demand — the job fails, it does not fall back to the reservation:

```
Override to 'none' is not enabled. The option 'reservation_override_mode' is set to 'RESERVATION_OVERRIDE_MODE_UNSPECIFIED'.
```

Enable it before routing production traffic through the proxy. The setting is **per region**, so run the statement once for each region your jobs run in (`region-eu`, `region-us`, `region-europe-west1`, ...):

```sql
-- Per project: repeat for every project that runs jobs through the proxy
ALTER PROJECT `YOUR_PROJECT`
SET OPTIONS (`region-eu.reservation_override_mode` = 'ALLOW_ANY_OVERRIDE');

-- Or once for the whole organization (projects inherit it unless they set their own value)
ALTER ORGANIZATION
SET OPTIONS (`region-eu.reservation_override_mode` = 'ALLOW_ANY_OVERRIDE');
```

- It must be in effect on the project the **job runs in** (the billing project of the query), not on the project hosting the proxy or the reservation.
- BigQuery has no folder-level configuration: to cover a folder, set it on each project in the folder or on the organization. A project-level value overrides the organization-level one.
- Setting it requires `bigquery.config.update` (included in `roles/bigquery.admin`) on the project or organization.
- A new value can take a few minutes to apply. Check the effective value, including what is inherited from the organization:

  ```sql
  SELECT * FROM `region-eu`.INFORMATION_SCHEMA.EFFECTIVE_PROJECT_OPTIONS
  WHERE option_name = 'reservation_override_mode';
  ```

## Container Images

The proxy image is published to Rabbit's central Artifact Registry and replicated to three regional mirrors. **Choose the one closest to the region where you deploy the proxy** to minimize image pull time:


| Region           | Image registry                                                          |
| ---------------- | ----------------------------------------------------------------------- |
| **Americas**     | `us-docker.pkg.dev/followrabbit-ai-public/images/bq-reverse-proxy`     |
| **Europe**       | `europe-docker.pkg.dev/followrabbit-ai-public/images/bq-reverse-proxy` |
| **Asia-Pacific** | `asia-docker.pkg.dev/followrabbit-ai-public/images/bq-reverse-proxy`   |


These are the same image — only the registry location differs. The registry is public: anyone can list the tags and pull these images without Google credentials (the repositories grant `roles/artifactregistry.reader` to `allUsers`). The Cloud Run service agent in your project pulls them with no extra IAM setup, and an update bot such as Renovate can watch for new tags without a Google login. Images are versioned with semver tags (e.g. `v0.1.0`) plus a `latest` tag pointing at the newest release. The [release notes](CHANGELOG.md) list what changed in each tag, with its image digest. The Terraform in this package deploys `latest` by default; set the `image_tag` variable to a release tag to pin the version (recommended if you want explicit control over upgrades).

## Deployment with Terraform

The [terraform/](terraform/) directory contains the official deployment module for the proxy — the same code Rabbit uses for its own environments and integration tests. You can run it directly as shown below, or consume it as a Terraform module from your own configuration:

```hcl
module "bq_reverse_proxy" {
  source = "git::https://github.com/followrabbit-ai/awesome-rabbit.git//bq-reverse-proxy/terraform"

  project_id      = "my-gcp-project"
  region          = "europe-west3"
  api_keys = { default = var.rabbit_api_key }
}
```

> **Pin the module for production.** The `source` above tracks the default
> branch, so `terraform init` picks up module changes as they land. Note this
> is the opposite of how the image behaves: `image_tag = "latest"` is resolved
> to a digest when a revision is created and will **not** move on its own,
> whereas the module is re-resolved on every `init`.
>
> If you manage change explicitly, pin the module to a commit and bump it
> deliberately — the same discipline as pinning `image_tag` to a release tag
> rather than `latest`:
>
> ```hcl
> source = "git::https://github.com/followrabbit-ai/awesome-rabbit.git//bq-reverse-proxy/terraform?ref=<commit-sha>"
> ```

### Step 1: Configure Variables

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` with your values:

```hcl
project_id      = "my-gcp-project"
region          = "europe-west3"
api_keys = { default = "your-rabbit-api-key" }

allow_unauthenticated = true
ingress               = "INGRESS_TRAFFIC_ALL" # or INGRESS_TRAFFIC_INTERNAL_ONLY, see below
```

See [Choosing an Access Model](#choosing-an-access-model) and the [Configuration Reference](#configuration-reference) below. `api_keys` as a plain variable is the quickest start, but it ends up as a plain-text env var on the service — for production, use the Secret Manager-backed setup instead (see [Storing the API Keys in Secret Manager](#storing-the-api-keys-in-secret-manager)).

### Step 2: Initialize and Deploy

```bash
terraform init
terraform plan
terraform apply
```

After deployment, Terraform outputs the proxy URL:

```
service_url = "https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app"
```

### Step 3: Verify

```bash
curl https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app/readyz
# Expected: {"ready":true,...}
```

> Use `/readyz` for external health checks. (`/healthz` also exists but is used by Cloud Run's liveness probe and may be intercepted by the platform.) To see what the proxy is doing, see [Monitoring](#monitoring).

## Storing the API Keys in Secret Manager

Setting `api_keys` injects the keys as plain-text env vars: they are stored in the Cloud Run revision spec and visible in the console to anyone with `run.services.get`. The module supports sourcing the whole key map from a **single** Secret Manager secret instead — Cloud Run then resolves it at instance startup, and the console/revision spec only ever show the secret *reference* (e.g. `bq-reverse-proxy-api-keys:latest`), never the keys. Reading the value requires `secretmanager.versions.access` on the secret, which is separately granted and audited.

The secret value is the exact string `api_keys` renders to — `alias=key` pairs, comma-separated, with the reserved alias `default` carrying the fallback key:

```
default=rabbit-key-root,dbt=rabbit-key-dbt,looker=rabbit-key-looker
```

A single-key deployment's secret is just `default=rabbit-key-root`. Alias rules (single path segment, no reserved segments — see [Using Multiple API Keys](#using-multiple-api-keys-with-one-deployment)) still apply; with the secret path they are enforced by the proxy at startup rather than by Terraform.

Prerequisites: `secretmanager.googleapis.com` enabled in the project (see [Prerequisites](#prerequisites)), and proxy image **v0.2.0 or newer** (the first release that understands the `default` alias — older images would treat it as a routable path and start without a fallback key).

### Option A: Module-managed secret

```hcl
# instead of api_keys = { ... }
create_api_keys_secret = true
```

The module creates a secret named `<service_name>-api-keys` and grants the proxy's runtime service account `roles/secretmanager.secretAccessor` on it. The secret is created **empty** — the keys never pass through Terraform, so they appear in neither the Terraform state nor the revision spec. You add them as a secret version out-of-band, and the Cloud Run rollout only succeeds once a version exists, so deploy in two steps:

```bash
# 1. Create the secret first (prefix the address with module.<name>. if you
#    consume this as a module):
terraform apply -target='google_secret_manager_secret.api_keys'

# 2. Add the keys as a secret version:
printf '%s' 'default=YOUR_RABBIT_API_KEY' | gcloud secrets versions add \
  bq-reverse-proxy-api-keys --data-file=- --project YOUR_PROJECT

# 3. Deploy everything else:
terraform apply
```

To rotate keys later, add a new version with the same `gcloud secrets versions add` command (the full mapping each time — versions are immutable snapshots). With the default `api_keys_secret_version = "latest"` the new version takes effect on the next revision rollout (any `terraform apply` that touches the service, or `gcloud run services update <service> --region <region>`); running instances keep the value they resolved at startup.

### Option B: Bring your own secret

If the keys already live in a secret you manage elsewhere (possibly in another project), in the same `default=key0,alias1=key1` format:

```hcl
api_keys_secret         = "my-rabbit-api-keys"                   # short id: secret in project_id
# api_keys_secret       = "projects/other-proj/secrets/my-keys"  # full name: secret in another project
api_keys_secret_version = "latest"                               # or pin a version, e.g. "3"
```

The module does not manage IAM on secrets it doesn't own — grant the proxy's runtime service account access yourself:

```bash
gcloud secrets add-iam-policy-binding my-rabbit-api-keys \
  --member "serviceAccount:bq-reverse-proxy-sa@YOUR_PROJECT.iam.gserviceaccount.com" \
  --role roles/secretmanager.secretAccessor \
  --project PROJECT_OF_THE_SECRET
```

(The runtime service account email is available as the `service_account_email` Terraform output.)

### Permissions needed by whoever runs Terraform

- **Option A** additionally requires permission to create secrets and set IAM policy on them — `roles/secretmanager.admin` on the project covers both.
- **Option B** requires no Secret Manager permission for the Terraform principal at all: the module only writes the secret *reference* into the service config and never reads the secret. Only the runtime service account needs `secretAccessor`, granted by the secret's owner as shown above.

`api_keys`, `create_api_keys_secret`, `api_keys_secret`, and the deprecated `default_api_key`/`api_key_routes` pair are mutually exclusive ways to configure the keys — Terraform fails the plan if more than one is set.

### Pinning secrets to a region

By default Secret Manager replicates a secret automatically across regions (Google-managed, global). If your organization requires secrets to stay in named locations, set `secret_locations`:

```hcl
create_api_keys_secret = true
secret_locations       = ["europe-west3"]   # or [var.region], or several regions
```

This is module-wide rather than per-secret: it applies to every secret the module creates, so residency is configured once. It does **not** apply to a secret you bring yourself via `api_keys_secret` — that one is replicated however you created it.

> **Replication is immutable.** Adding, changing, or removing `secret_locations` on an existing module-managed secret makes Terraform **destroy and recreate** it, which deletes all of its versions. Check the plan, and re-add the keys (`gcloud secrets versions add …`) after the apply.

## Per-Workload Optimizer Configuration

Optimization behavior (pricing mode, reservations, statement-level routing) is normally configured on the Rabbit side per API key. `optimizer_configs` overrides it from your own deployment — self-service, no Rabbit UI involvement — keyed by the same aliases as `api_keys`, with `default` covering root traffic and any alias without its own entry:

```hcl
optimizer_configs = {
  default = { statementLevelOverride = true }
  dbt     = { reservationIds = ["my-project:EU.my-reservation"] }
}
```

Each config object is passed to the optimizer as JSON **verbatim** (camelCase field names, the optimizer's contract), so new optimizer capabilities work without a module update. Currently accepted fields, all optional — absent means "derived by the optimizer": `reservationIds` (list of `project:location.name` or full reservation resource names) and `statementLevelOverride` (bool). The pricing mode is always derived per job project by the optimizer; `defaultPricingModeOverride` is rejected at plan time (and by the optimizer) from this path. Other field-level validation happens per request in the optimizer: an invalid config is logged on both sides and the query fails open (runs unoptimized, never blocked).

How it works: the proxy forwards the matching alias's config with each job submission (the `x-rabbit-optimizer-config` header), where it takes precedence over the API key's server-side configuration. The config is not secret and is deliberately visible: it appears as a plain env var on the service, in the proxy's startup log, and on every optimizer request log line (`configSource: header`) — so "why did this query route on-demand?" is always answerable from the logs. Requires proxy image **v0.2.0 or newer**; against older Rabbit optimizer deployments the header is ignored and the server-side config applies.

## Choosing an Access Model

The proxy forwards your clients' BigQuery OAuth tokens as-is, so a request without a valid BigQuery credential can never read your data. However, the standard BigQuery client SDKs send OAuth access tokens scoped to BigQuery — **not** ID tokens audience-bound to the proxy URL — so they **cannot pass a Cloud Run IAM invoker gate**. Setting `allow_unauthenticated = false` for SDK/tool traffic results in HTML `401` responses from Cloud Run before requests ever reach the proxy.

Protect the endpoint at the network layer instead:


| Model | Settings | When to use |
| ----- | -------- | ----------- |
| **Internal (recommended)** | `allow_unauthenticated = true`, `ingress = "INGRESS_TRAFFIC_INTERNAL_ONLY"` | All clients run inside your GCP project / VPC / VPC-SC perimeter (Composer, in-VPC Airflow, dbt on GCE). The URL is unreachable from the internet. |
| **Internal + Load Balancer** | `allow_unauthenticated = true`, `ingress = "INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER"` | You want to front the proxy with your own Google Cloud Load Balancer (custom domain, Cloud Armor allowlists). |
| **Public** | `allow_unauthenticated = true`, `ingress = "INGRESS_TRAFFIC_ALL"` | You use SaaS clients that connect from outside your network (Looker, dbt Cloud). |

Orthogonal to all three: `default_uri_disabled = true` turns off public resolution of the built-in `*.run.app` hostname, so the service is only reachable through an entry point you control. `ingress` decides *where traffic may come from*; this decides *whether the default hostname exists at all*. Pair it with the load-balancer model when policy forbids a Google-assigned public hostname. Note that Cloud Run then reports no URI for the service at all, so the **`service_url` output is an empty string** — point clients at your own endpoint, and don't wire `service_url` into anything downstream that expects a URL.

For the **public** model, note what exposure actually means: the proxy is stateless and holds no data — an anonymous caller without a valid BigQuery OAuth token gets errors from BigQuery, exactly as if they hit `bigquery.googleapis.com` directly. If you want to additionally restrict which networks can reach a public endpoint, put it behind a load balancer with [Cloud Armor](https://cloud.google.com/armor) IP allowlists.

## Using Multiple API Keys with One Deployment

Optimization behavior (pricing mode, reservations, enabled optimizations) is configured on the Rabbit side **per API key**. If all your traffic should use the same settings, `api_keys = { default = "..." }` is all you need — skip this section.

To give different workloads different settings (e.g. dbt production on a reservation, Looker dashboards on-demand), create one API key per workload in the [Rabbit UI](https://app.followrabbit.ai/api-keys) and route each workload to its key. The proxy resolves the key for each request in this order:

1. **`rabbit-api-key` request header** (optional) — for custom code using the BigQuery SDKs, where you can inject HTTP headers (Java's `FixedHeaderProvider`, a custom `http.Client` in Go). Standard tools (Looker, dbt, Airflow, `bq` CLI, JDBC/ODBC drivers) **cannot** send custom headers — see the [capability summary](#client-capability-summary).
2. **Path alias** — the mechanism for everything else. Configure aliases in Terraform:

   ```hcl
   api_keys = {
     default = "rabbit-key-fallback"
     dbt     = "rabbit-key-for-dbt"
     looker  = "rabbit-key-for-looker"
   }
   ```

   This puts the keys in a plain-text env var; to keep them out of the Cloud Run console, source the mapping from Secret Manager instead via `create_api_keys_secret` or `api_keys_secret` — see [Storing the API Keys in Secret Manager](#storing-the-api-keys-in-secret-manager).

   Then point each workload's BigQuery endpoint at `https://<proxy-url>/<alias>`:

   ```
   dbt    →  https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app/dbt
   Looker →  https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app/looker
   ```

   Every client appends the standard `/bigquery/v2/...` path to the endpoint it is given, so requests arrive as `/<alias>/bigquery/v2/...`; the proxy strips the alias, uses that alias's API key, and forwards the canonical path to BigQuery. The API key itself never appears in URLs or request logs — only the alias does.
3. **The `default` key** (`api_keys` entry `default`) — fallback for requests that match neither.

Aliases are single path segments of your choosing (they cannot be `bigquery`, `upload`, `batch`, `discovery`, `healthz`, `readyz`, or `metrics`). Adding, removing, or rotating a routed key is a `terraform apply` (in-place revision, no downtime). Requests with an unknown first path segment are forwarded to BigQuery unchanged, which returns a normal 404.

All client integration guides below work identically with an alias URL — wherever a guide says to use the proxy URL, append `/<alias>`.

### Client Capability Summary

How each supported client points at the proxy, and which options it has for supplying a dedicated API key. Every client can always fall back to the `default` key (no key configuration on the client at all). The `rabbit-api-key` header is always optional — where it is supported it is simply an alternative to a path alias.

| Client | Endpoint configuration | `rabbit-api-key` header | Path alias |
|---|---|---|---|
| Python (`google-cloud-bigquery`) | `client_options.api_endpoint` or `BIGQUERY_EMULATOR_HOST` | ❌ | ✅ |
| Java (`google-cloud-bigquery`) | `BigQueryOptions.setHost(...)` | ✅ `FixedHeaderProvider` | ✅ |
| Node.js (`@google-cloud/bigquery`) | `apiEndpoint` constructor option | ❌ | ✅ |
| Go (`cloud.google.com/go/bigquery`) | `option.WithEndpoint(.../bigquery/v2/)` | ✅ custom `http.Client` | ✅ |
| C# / .NET (`Google.Cloud.BigQuery.V2`) | `BigQueryClientBuilder.BaseUri` | ❌ | ✅ |
| dbt Core v1 (Python, `dbt-bigquery`) | `BIGQUERY_EMULATOR_HOST` env var | ❌ | ✅ |
| dbt Core v2 / dbt Fusion engine | `api_endpoint` in `profiles.yml` — see [dbt Core v2 and the dbt Fusion engine](#dbt-core-v2-and-the-dbt-fusion-engine) | ❌ | ❌ bare host only |
| dbt Cloud | Extended Attributes `api_endpoint` | ❌ | ✅ |
| Airflow / Cloud Composer / Astronomer | `BIGQUERY_EMULATOR_HOST` env var | ❌ | ✅ |
| Dagster / Mage / Prefect | `BIGQUERY_EMULATOR_HOST` env var | ❌ | ✅ |
| Looker | JDBC `rootUrl` via user attribute | ❌ | ✅ |
| Metabase | **Alternate hostname** field | ❌ | ✅ |
| Lightdash | **BigQuery URL override** field | ❌ | ✅ |
| `bq` CLI | `--api` flag | ❌ | ✅ |
| JDBC (Simba driver) | `PrivateServiceConnectUris=BIGQUERY=…` — see [JDBC](#jdbc-simba-driver) | ❌ | ✅ |

Only custom code using the Java or Go SDK can send the header; every standard tool relies on a path alias for a dedicated key, or on the `default` key. dbt Core v2 and the dbt Fusion engine accept neither, so they always use the `default` key of the deployment they point at.

## Connecting Your Clients to the Proxy

Once deployed, configure your BigQuery clients to send requests to the proxy URL instead of the default `bigquery.googleapis.com` endpoint. Below are integration guides for common tools.

> **Multiple workloads?** Each example below uses the bare proxy URL, which resolves to the `default` key. To route a client to a specific API key, use `https://<proxy-url>/<alias>` instead — see [Using Multiple API Keys with One Deployment](#using-multiple-api-keys-with-one-deployment).

### Python (google-cloud-bigquery)

Use the `client_options` parameter to override the API endpoint:

```python
from google.api_core.client_options import ClientOptions
from google.cloud import bigquery

client = bigquery.Client(
    project="my-gcp-project",
    client_options=ClientOptions(
        api_endpoint="https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app"
    ),
)

results = client.query("SELECT 1").result()
for row in results:
    print(row)
```

All queries and job submissions made through this client will be routed through the proxy. Authentication (OAuth tokens) continues to work as before — the proxy passes them through to BigQuery unchanged.

**Alternative: environment variable**

You can also set the `BIGQUERY_EMULATOR_HOST` environment variable. The `google-cloud-bigquery` Python library reads this variable and routes all API traffic to the specified host:

```bash
export BIGQUERY_EMULATOR_HOST=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

With this set, any `bigquery.Client()` created in the same shell session will automatically route through the proxy — no code changes required.

### dbt Core v1

This section applies to Python-based dbt Core 1.x with `dbt-bigquery`. For dbt Core v2 and the dbt Fusion engine, see the [next section](#dbt-core-v2-and-the-dbt-fusion-engine) — they ignore `BIGQUERY_EMULATOR_HOST`.

dbt Core v1 uses the `google-cloud-bigquery` Python library under the hood. Set the `BIGQUERY_EMULATOR_HOST` environment variable before running dbt:

```bash
export BIGQUERY_EMULATOR_HOST=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
dbt run
```

This applies to all dbt commands (`dbt run`, `dbt test`, `dbt build`, etc.) in the same shell session. No changes to `profiles.yml` are needed.

### dbt Core v2 and the dbt Fusion engine

dbt Core v2 and the dbt Fusion engine are supported through the proxy. They are a Rust binary with built-in adapters and cannot load the `dbt-rabbit-bigquery` adapter (`type: rabbitbigquery` is rejected as an unknown adapter type), so the proxy is the way to optimize their BigQuery jobs.

Set `api_endpoint` on the BigQuery target in `profiles.yml`:

```yaml
my_project:
  target: prod
  outputs:
    prod:
      type: bigquery
      method: oauth
      project: my-gcp-project
      dataset: my_dataset
      location: EU
      api_endpoint: https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app/
```

Then run dbt as usual. Every job dbt submits (`jobs.insert`) goes through the proxy and is optimized; nothing else in the project changes.

**A few things that are easy to miss:**

- **Use dbt 2.0.0-preview.165 or newer.** Older Fusion builds ignore `api_endpoint` without any warning and send jobs straight to BigQuery. Check with `dbt --version`.
- **`api_endpoint` must be a bare host:** scheme, hostname, optional port, trailing slash. dbt rejects anything with a path (`'api_endpoint' must be a bare host`), so a [path alias](#using-multiple-api-keys-with-one-deployment) such as `https://<proxy-url>/dbt` cannot be used, and neither can a load balancer path prefix. dbt therefore always uses the deployment's `default` key. To give dbt a dedicated key, run a separate proxy deployment whose `default` key is the dbt key.
- **`BIGQUERY_EMULATOR_HOST` has no effect.** That variable is read by the Python client library, which dbt Core v2 and Fusion do not use.
- **Query results do not pass through the proxy.** dbt reads results over the BigQuery Storage Read API, which stays on its Google default endpoint. This is expected — see [Limitations](#limitations).

To confirm traffic is flowing through the proxy, run `dbt run` and look at the proxy's logs for the forwarded job submissions (see [Monitoring](#monitoring)).

Verified with dbt 2.0.12: `dbt run` with table and view models, with all job submissions rewritten by the proxy.

### dbt Cloud

In dbt Cloud, you can route BigQuery traffic through the proxy using **Extended Attributes** on your environment:

1. Navigate to **Environments** in your dbt Cloud project.
2. Select the environment you want to configure and open its **Settings**.
3. In the **Extended Attributes** section, add the following YAML:

```yaml
api_endpoint: bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

   Enter the hostname **without** the `https://` prefix — dbt Cloud adds it automatically.

4. Click **Save**.

All dbt jobs running in that environment will now route their BigQuery API calls through the proxy. You can configure this per-environment, so you can test with a staging environment first before applying to production.

> dbt Cloud connects from outside your network, so this requires the **public** access model.

**A few things that are easy to miss:**

- **Your BigQuery credential still does the authentication.** The proxy only changes *where* the API calls go — it forwards your connection's existing credential (service-account key, OAuth, or WIF) to BigQuery untouched. It does not authenticate on your behalf, and it needs no BigQuery permissions of its own. If your connection's credential is missing or invalid, jobs fail with a normal BigQuery auth error, not a proxy error.
- **Extended Attributes are set per environment.** Each environment you want routed — every deployment environment *and* the development (IDE) environment — needs its own `api_endpoint`. In dbt Cloud they are stored as a separate object attached to the environment, so be careful editing an environment through the API: an update that omits the extended-attributes reference will detach it and silently send traffic straight to BigQuery again.
- **Include the full path if the proxy is behind a load balancer.** The example URL is a bare Cloud Run hostname, which is correct for the public access model. If you front the proxy with a load balancer on a path prefix (e.g. `api.example.com/bq-reverse-proxy`), set `api_endpoint` to that host and path including the prefix — still without `https://`.

To confirm traffic is actually flowing through the proxy, run a model and look at the proxy's logs for the forwarded job submissions (see [Monitoring](#monitoring)).

### Apache Airflow

For Airflow deployments running BigQuery operators (e.g. `BigQueryInsertJobOperator`), set the `BIGQUERY_EMULATOR_HOST` environment variable on your Airflow workers:

```bash
export BIGQUERY_EMULATOR_HOST=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

All BigQuery API calls made by Airflow operators in that worker process will be routed through the proxy.

### Google Cloud Composer

For Cloud Composer environments, set the `BIGQUERY_EMULATOR_HOST` environment variable through the Composer configuration. See the [Composer environment variables documentation](https://docs.cloud.google.com/composer/docs/composer-3/set-environment-variables#gcloud) for all available methods (Console, gcloud, API, Terraform).

**gcloud CLI:**

```bash
gcloud composer environments update ENVIRONMENT_NAME \
  --location LOCATION \
  --update-env-variables=BIGQUERY_EMULATOR_HOST=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

**Terraform:**

```hcl
resource "google_composer_environment" "test" {
  name   = "mycomposer"
  region = "us-central1"

  config {
    software_config {
      env_variables = {
        BIGQUERY_EMULATOR_HOST = "https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app"
      }
    }
  }
}
```

All DAGs running in the Composer environment will automatically route their BigQuery API calls through the proxy.

### Astronomer

Astronomer-hosted Airflow works the same way as self-managed Airflow: set `BIGQUERY_EMULATOR_HOST=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app` as a deployment environment variable (Deployment → Variables in the Astronomer UI, or via `astro deployment variable create`). See the [Astronomer environment variables documentation](https://www.astronomer.io/docs/astro/environment-variables).

> Astronomer deployments connect from outside your network, so this requires the **public** access model.

### Dagster / Mage / Prefect

These orchestrators all use the `google-cloud-bigquery` Python library under the hood, so the same environment variable works — set it on the workers/agents that execute your pipelines (Docker, Kubernetes, etc.):

```bash
export BIGQUERY_EMULATOR_HOST=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

### Looker

Looker connects to BigQuery via JDBC. You can route Looker's BigQuery traffic through the proxy by overriding the JDBC `rootUrl` parameter using a **user attribute**. This approach lets you roll out the change gradually — starting with a few test users before enabling it for everyone.

> Looker (hosted) connects from outside your network, so this requires the **public** access model.

#### Step 1: Create a User Attribute

1. In Looker, navigate to **Admin > User Attributes** ([docs](https://docs.cloud.google.com/looker/docs/admin-panel-users-user-attributes)).
2. Click **Create User Attribute** and configure it as follows:


| Setting           | Value                             |
| ----------------- | --------------------------------- |
| **Name**          | `rabbit_bq_proxy_url`             |
| **Label**         | Rabbit BQ Proxy URL               |
| **Data Type**     | String                            |
| **User Access**   | None                              |
| **Default Value** | `https://bigquery.googleapis.com` |


The default value points to the standard BigQuery API, so all users continue working normally until you explicitly override it.

#### Step 2: Override the Value for Test Users or Groups

1. On the same User Attribute page, click the **Group Values** tab (or **User Values** for individual users).
2. Click **+ Add Group** and select the group you want to test with (e.g. a "BQ Proxy Pilot" group). See the [Groups documentation](https://docs.cloud.google.com/looker/docs/admin-panel-users-groups) for managing groups.
3. Set the **Value** to your proxy Cloud Run URL:

```
https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

4. Click **Save**. Only users in this group will have their traffic routed through the proxy.

#### Step 3: Configure the BigQuery Connection

1. Navigate to **Admin > Connections** and click **Edit** on your BigQuery connection.
2. In the **Additional Settings** section, find the **Additional JDBC parameters** field.
3. Add the following parameter:

```
rootUrl={{ _user_attributes['rabbit_bq_proxy_url'] }}
```

4. Click **Save**.

This uses Looker's [Liquid templating](https://docs.cloud.google.com/looker/docs/admin-panel-users-user-attributes#database_connections) to dynamically inject the proxy URL from the user attribute. Users with the default value will continue connecting directly to BigQuery; users with the override will go through the proxy.

#### Step 4: Reauthenticate the Connection

For the JDBC parameter change to take effect, you must **reauthenticate** the connection. On the connection edit page, reauthenticate and test the connection to confirm it works through the proxy.

#### Step 5: Roll Out to All Users

Once you've validated that the proxy works correctly with your test users/groups:

1. Go back to **Admin > User Attributes** and select `rabbit_bq_proxy_url`.
2. Change the **Default Value** to your proxy URL:

```
https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

3. Remove any group-level overrides that are no longer needed.

All Looker users will now have their BigQuery traffic routed through the proxy. To revert at any time, change the default value back to `https://bigquery.googleapis.com`.

### Metabase

1. Navigate to **Admin → Databases** and select your BigQuery database.
2. Expand the advanced options and set the **Alternate hostname** field to the proxy URL:

```
https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

3. Save. All Metabase queries against that database now route through the proxy.

> Metabase Cloud connects from outside your network, so this requires the **public** access model. Self-hosted Metabase inside your VPC can use the internal model.

### Lightdash

In your project's connection settings, find the **BigQuery URL override** section and set it to the proxy URL:

```
https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

> Lightdash Cloud connects from outside your network, so this requires the **public** access model.

### bq CLI

```bash
bq --api https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app query "SELECT 1"
```

### JDBC (Simba driver)

Use `PrivateServiceConnectUris` to route BigQuery query submissions through Rabbit while keeping authentication and Storage API requests on Google's endpoints. Storage Read provides fast downloads for eligible large results.

This guidance applies to **Simba JDBC 1.8.0.1001 with access-token authentication**. For service-account authentication, other driver versions, or managed SaaS applications such as Strategy, contact Rabbit to confirm a compatible setup before changing your connection.

#### Why large result downloads can become slow

A connection can succeed and small queries can work normally while large results take much longer to download. BigQuery may finish executing the query at its usual speed, but the application then spends longer fetching the rows. This can happen when the driver switches from the Storage Read API to paged REST downloads.

The driver uses separate clients for different parts of a request:

| Endpoint setting | Purpose | Destination for this integration |
|---|---|---|
| `BIGQUERY` | Submit queries, check jobs, and retrieve results through REST when needed | Rabbit's REST proxy |
| `OAUTH2` | Obtain access tokens when required by the authentication method | Google's authentication endpoint |
| `READ_API` | Stream eligible large results using the Storage Read API over gRPC | `bigquerystorage.googleapis.com:443` |

Rabbit optimizes the query when it is submitted. The result can then be downloaded using Storage Read without passing through the Rabbit reverse proxy. The driver's High-Throughput API option is enabled by default when `AllowLargeResults` is off, but result size and other eligibility checks still determine whether it is used.

#### How endpoint validation affects the driver

Simba 1.8.0.1001 treats the `PrivateServiceConnectUris` values as more than routing addresses. It also uses them to identify the Google cloud environment, called a **universe domain**, associated with the connection:

1. **The BigQuery endpoint determines the expected universe.** The driver takes the part after `.p.` in the endpoint name, or after the first dot if `.p.` is absent. For example, `rabbit.p.googleapis.com` produces `googleapis.com`, while `proxy.example.com` produces `example.com`. It compares this value with the credentials' universe, normally `googleapis.com`. A mismatch can prevent the connection from opening.
2. **Overriding OAuth can change the credentials' universe.** In the service-account authentication path, pointing `OAUTH2` at the same corporate hostname can cause the driver to assign that hostname's universe to the credentials. This can allow REST requests to proceed, but it does not make those credentials compatible with every Google client. If the service-account key explicitly declares a different universe, the driver can reject the connection at this stage instead.
3. **Storage Read validates the shared credentials separately.** Its client uses the same credentials but connects to the Google Storage endpoint, whose default universe is `googleapis.com`. Credentials assigned to `example.com` fail this check even if REST requests through the proxy succeed.
4. **The driver can fall back to REST.** For this Storage Read failure, the default behavior is to log the exception and `Fallback to using the standard API`, then fetch results through REST. The application may receive a successful result without displaying the underlying error. Other errors, or settings that force Storage API use, can cause the query to fail instead.

REST fetching retrieves results in pages using `jobs.getQueryResults`. Each page needs another request through the proxy to BigQuery, so network round-trip time becomes more significant as the result grows. This explains why the slowdown may appear mainly during large downloads, rather than during query execution.

Leaving `READ_API` at its default endpoint is necessary, but does not fix credentials whose universe was changed by an `OAUTH2` override. Pointing `READ_API` at Rabbit also cannot resolve the issue: the current reverse proxy does not forward Storage API traffic. Enabling HTTP/2 on Cloud Run alone does not change either limitation.

#### Prepare the endpoint

This integration requires a custom TLS endpoint in front of Rabbit, in addition to the default Cloud Run deployment:

- **Hostname:** use a name such as `rabbit.p.googleapis.com`, served on port 443. This naming pattern satisfies the driver's Google universe-domain validation. A standard Cloud Run URL or corporate hostname does not satisfy that check with default Google credentials.
- **DNS and network access:** the JDBC client must resolve the hostname and reach the endpoint. A [private DNS zone](https://cloud.google.com/dns/docs/zones/zones-overview) and internal load balancer can provide this within a connected VPC. For an externally hosted application, confirm DNS and network access with the hosting provider; a zone in your VPC alone is not sufficient.
- **TLS certificate:** the endpoint needs a certificate covering the hostname, issued by a private CA trusted by the client. A public certificate cannot be obtained through ordinary domain validation for a name under Google's domain. Keep certificate and hostname verification enabled.
- **Truststore:** if you configure `SSLTrustStore`, include both the endpoint's private CA and the public roots required for Google's HTTPS endpoints. This setting replaces the driver's default HTTPS CA store rather than extending it. Storage uses a separate gRPC transport, so verify its TLS trust and connectivity separately.

#### Configure the connection

Add this property to your JDBC connection string, replacing `rabbit` with your configured endpoint name:

```text
PrivateServiceConnectUris=BIGQUERY=https://rabbit.p.googleapis.com;
```

Omit the explicit `:443` from the URI. In this driver version, including it causes a universe-domain mismatch.

Leave `OAUTH2`, `READ_API`, and `WRITE_API` at their Google defaults. Overriding `OAUTH2` can cause credential validation failures or prevent Storage Read from working. The Rabbit reverse proxy handles the BigQuery REST API; Storage Read/Write requests must reach Google's Storage API endpoint separately.

Changing only the hostname in the JDBC URL does not configure the REST endpoint override in this driver version.

#### Verify the connection

Run a representative large query and confirm that:

1. Rabbit receives the query submission.
2. The complete result is returned with the expected download performance.
3. The driver uses Storage Read for an eligible result. With `LogLevel=4`, look for `Read session Name` and `Retrieving data using the Storage API`.

Storage Read use depends on result eligibility, configured thresholds, permissions, and connectivity. If the log reports `Fallback to using the standard API`, inspect the preceding exception to identify why the driver switched to REST.

| Symptom | What to check |
|---|---|
| Universe-domain mismatch | Use the configured `.p.googleapis.com` endpoint without an explicit port and leave authentication and Storage endpoints at their defaults. |
| `PKIX path building failed` | Check the certificate chain and trusted CAs for the failing endpoint. |
| Slow downloads with REST fallback | Inspect the preceding driver error and verify Storage API access and connectivity. |
| Queries succeed but Rabbit receives no submissions | Check the `PrivateServiceConnectUris` setting and the endpoint's routing to Rabbit. |

### Java (google-cloud-bigquery)

```java
BigQuery bigquery = BigQueryOptions.newBuilder()
    .setProjectId("my-gcp-project")
    .setHost("https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app")
    .build()
    .getService();
```

Java is also one of the few clients that can send the `rabbit-api-key` header directly — an alternative to path aliases for per-workload keys:

```java
import com.google.api.gax.rpc.FixedHeaderProvider;

BigQuery bigquery = BigQueryOptions.newBuilder()
    .setProjectId("my-gcp-project")
    .setHost("https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app")
    .setHeaderProvider(FixedHeaderProvider.create("rabbit-api-key", System.getenv("RABBIT_API_KEY")))
    .build()
    .getService();
```

### Node.js (@google-cloud/bigquery)

```js
const { BigQuery } = require("@google-cloud/bigquery");

const bigquery = new BigQuery({
  projectId: "my-gcp-project",
  apiEndpoint: "https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app",
});
```

### Go (cloud.google.com/go/bigquery)

The Go client takes the full API base URL including the `/bigquery/v2/` path:

```go
client, err := bigquery.NewClient(ctx, "my-gcp-project",
    option.WithEndpoint("https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app/bigquery/v2/"))
```

For per-workload keys, either use a path alias (`.../myalias/bigquery/v2/`) or inject the `rabbit-api-key` header with a custom `http.Client` via `option.WithHTTPClient`.

### C# / .NET (Google.Cloud.BigQuery.V2)

The .NET client takes the full API base URL including the `/bigquery/v2/` path:

```csharp
var client = new BigQueryClientBuilder
{
    ProjectId = "my-gcp-project",
    BaseUri = "https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app/bigquery/v2/",
}.Build();
```

### Clients that cannot be routed

These tools offer no BigQuery API endpoint override, so they cannot use the proxy (or any BigQuery proxy):

- Google Looker Studio (Data Studio)
- Google Connected Sheets
- GCP-managed Dataform
- BigQuery console UI

## Monitoring

There are three ways to see what the proxy is doing. On Cloud Run, use the first two.

| What you want to know | Where to look | Setup |
|---|---|---|
| Traffic, errors, latency, instance count | Cloud Run's built-in metrics | None |
| What the optimizer did with each job, per project | Log-based metrics in Cloud Monitoring | `create_log_metrics = true` |
| The same counters in Prometheus | The proxy's `/metrics` endpoint | `METRICS_PORT` (off by default) |

### Cloud Run metrics

Cloud Run records request count, latency and instance count for the service with no setup and at no charge. Open the service in the Cloud Run console and choose **Metrics**, or chart `run.googleapis.com/request_count` and `run.googleapis.com/request_latencies` in Cloud Monitoring. These metrics do not know what the optimizer did with a job.

### Log-based metrics

From image `v0.4.0`, the proxy writes JSON log lines with an `event` field as it handles job submissions:

| `event` | Fields | Meaning |
|---|---|---|
| `optimize` | `project`, `outcome` | A job submission that did not fail open, and what happened to it. `outcome` is `optimized`, `not_query` (a load, copy or extract job), `disabled` (the request had no API key) or `auth_error` (the optimizer rejected the API key; the job ran unoptimized) |
| `fail_open` | `reason` | The proxy forwarded the job unoptimized because something failed: `optimizer_error`, `optimizer_auth`, `unexpected_body_change`, `body_too_large`, `body_read_error` or `body_not_json` |
| `reroute` | `outcome` | The optimizer placed the job in an on-demand pool project: `routed`, or the reason the job stayed in its own project (`disabled` when `enable_pool_reroute` is off) |

A job submission that fails open is logged as `fail_open` only (a rejected API key is logged as both). Total job submissions are therefore `optimize` plus `fail_open`, minus `optimize` with `outcome="auth_error"`.


Set `create_log_metrics = true` and the module creates three counters in Cloud Monitoring from these lines:

| Metric type | Labels |
|---|---|
| `logging.googleapis.com/user/<service_name>/optimize_total` | `project`, `outcome` |
| `logging.googleapis.com/user/<service_name>/fail_open_total` | `reason` |
| `logging.googleapis.com/user/<service_name>/reroute_total` | `outcome` |

They count across all instances, and access to them is controlled by IAM on your project like any other Cloud Monitoring data. The `log_metric_types` output lists the three types for use in dashboards and alert policies. A rising `fail_open_total` is the one worth an alert: jobs still run, but unoptimized.

Things to know:

- Whoever runs Terraform needs `roles/logging.configWriter` on the project.
- The events are logged at `info`. With `log_level` set to `warn` or `error` the metrics stay empty.
- A log-based metric counts only log lines written after it was created.
- User-defined log-based metrics are billed as Cloud Monitoring custom metrics.

To look at the events without creating metrics:

```bash
gcloud logging read 'resource.type="cloud_run_revision" AND resource.labels.service_name="bq-reverse-proxy" AND jsonPayload.event="optimize"' \
  --project YOUR_PROJECT --limit 20 --format 'table(timestamp, jsonPayload.project, jsonPayload.outcome)'
```

### Prometheus endpoint

The proxy can serve the same counters in Prometheus format on `/metrics`. From image `v0.4.0` this is **off by default**, and the `METRICS_PORT` environment variable turns it on:

| `METRICS_PORT` | `/metrics` is served | Use it for |
|---|---|---|
| unset (default) | Nowhere. The proxy URL answers `404` | Cloud Run |
| A port of its own, e.g. `9090` | Only on that port | Kubernetes, or a collector sidecar that scrapes `localhost` |
| `8080` (the proxy's own port) | On the proxy URL | Deployments whose URL is not public |

Images before `v0.4.0` always serve `/metrics` on the proxy URL. With `allow_unauthenticated = true`, anyone who knows the URL can read it, and the counters carry your project IDs and job counts per project. Upgrading to `v0.4.0` closes this with no other change.

To set the variable through the module, use `extra_env = { METRICS_PORT = "8080" }`. Do this only when the proxy URL is not open to the internet. Even then, an endpoint on the URL of a Cloud Run service is of limited use: each request reaches one instance, and an instance's counters are gone when it scales down. Use log-based metrics instead.

If you want these Prometheus metrics in Cloud Monitoring, Google's [Managed Service for Prometheus sidecar](https://cloud.google.com/run/docs/monitoring-managed-prometheus-sidecar) can scrape `METRICS_PORT` inside each instance. The module does not add that sidecar: you need your own service definition for it.

## Configuration Reference

### Terraform Variables


| Variable | Required | Default | Description |
|---|---|---|---|
| `project_id` | **Yes** | — | GCP project ID for deployment |
| `region` | **Yes** | — | GCP region for the Cloud Run service |
| `bq_job_optimizer_url` | No | `https://api.followrabbit.ai/bq-job-optimizer` | Rabbit BQ Job Optimizer URL. The default is the global public endpoint — right for everyone. `""` = pass-through mode |
| `api_keys` | No | `{}` | Alias → Rabbit API key map as a plain env var; the reserved alias `default` is the fallback key (see [Using Multiple API Keys](#using-multiple-api-keys-with-one-deployment)). Prefer the Secret Manager variants below (see [Storing the API Keys in Secret Manager](#storing-the-api-keys-in-secret-manager)) |
| `create_api_keys_secret` | No | `false` | Create a Secret Manager secret for the whole key map; you add the keys (`default=key0,alias1=key1`) as a secret version out-of-band. Needs image ≥ v0.2.0 |
| `api_keys_secret` | No | `null` | Existing Secret Manager secret holding the key map (short id, or `projects/*/secrets/*` for cross-project). Needs image ≥ v0.2.0 |
| `api_keys_secret_version` | No | `latest` | Secret version to pin when the keys come from Secret Manager |
| `secret_locations` | No | `[]` (automatic/global) | Regions every module-created secret is replicated to (see [Pinning secrets to a region](#pinning-secrets-to-a-region)). Changing it recreates the secret |
| `optimizer_configs` | No | `{}` | Per-workload optimizer config keyed by `api_keys` alias (see [Per-Workload Optimizer Configuration](#per-workload-optimizer-configuration)) |
| `default_api_key` | No | `null` | **Deprecated** — use `api_keys = { default = "..." }`. Still works |
| `api_key_routes` | No | `{}` | **Deprecated** — use `api_keys` with non-`default` aliases. Still works |
| `image_registry` | No | `europe-docker.pkg.dev/.../bq-reverse-proxy` | Registry path without tag (see [Container Images](#container-images)) |
| `image_tag` | No | `latest` | Image version to deploy. Set a release tag (e.g. `v0.1.0`) to pin |
| `allow_unauthenticated` | No | `false` | Grant `run.invoker` to `allUsers` (see [Choosing an Access Model](#choosing-an-access-model)) |
| `ingress` | No | `INGRESS_TRAFFIC_ALL` | `..._ALL`, `..._INTERNAL_ONLY`, or `..._INTERNAL_LOAD_BALANCER` |
| `default_uri_disabled` | No | `false` | Disable public resolution of the default `*.run.app` URI (see [Choosing an Access Model](#choosing-an-access-model)). Needs google provider ≥ 7.7.0 |
| `invoker_members` | No | `[]` | IAM principals granted `run.invoker` (only when `allow_unauthenticated = false`) |
| `service_name` | No | `bq-reverse-proxy` | Cloud Run service name |
| `service_account_email` | No | `null` (created) | Bring your own runtime service account |
| `min_instances` | No | `1` | Minimum instances (1+ avoids cold starts) |
| `max_instances` | No | `50` | Maximum instances |
| `cpu` | No | `1` | vCPUs per instance |
| `memory` | No | `512Mi` | Memory per instance |
| `log_level` | No | `info` | `debug`, `info`, `warn`, `error` |
| `bq_api_target_url` | No | `https://bigquery.googleapis.com` | Upstream BigQuery API URL |
| `request_timeout` | No | `10m` | Upstream request timeout (Go duration) |
| `bq_job_optimizer_timeout` | No | `2s` | Optimizer call timeout (Go duration); fail-open on expiry |
| `max_body_bytes` | No | `1048576` | Max body size buffered for optimization; larger bodies pass through untouched |
| `enable_pool_reroute` | No | `false` | Move jobs the optimizer places in an on-demand pool project, and resolve the client's job-scoped calls to wherever the job ran. Requires `bq_job_optimizer_url` + a **configured** API key (see below), and proxy image >= `v0.3.0` |
| `vpc_connector` | No | `null` | VPC access connector ID. Mutually exclusive with `vpc_network` |
| `vpc_network` | No | `null` | Direct VPC egress network, `projects/<host>/global/networks/<name>`. No connector instances needed |
| `vpc_subnetwork` | No | `null` | Direct VPC egress subnetwork, `projects/<host>/regions/<region>/subnetworks/<name>`. Region must match the service. Required with `vpc_network` |
| `vpc_egress` | No | `PRIVATE_RANGES_ONLY` | VPC egress mode. Use `ALL_TRAFFIC` to route googleapis calls through the VPC |
| `labels` | No | `{}` | Labels for created resources |
| `create_log_metrics` | No | `false` | Create Cloud Logging log-based metrics for the optimizer outcomes (see [Monitoring](#monitoring)). Needs proxy image >= `v0.4.0` and `roles/logging.configWriter` for whoever runs Terraform |
| `extra_env` | No | `{}` | Extra container environment variables |

Note that pricing mode and reservation configuration are no longer proxy settings — Rabbit manages optimization behavior server-side, keyed by your API key. Contact your Rabbit representative to change them.

### Environment Variables (Advanced)

These are the environment variables the proxy container reads. The Terraform configuration sets all of them from the variables above. If you deploy without Terraform (e.g. `gcloud run deploy`), set these directly on the container.

| Variable | Default | Terraform Variable | Description |
|---|---|---|---|
| `PORT` | `8080` | — (managed by Cloud Run) | HTTP listen port |
| `BQ_API_TARGET_URL` | `https://bigquery.googleapis.com` | `bq_api_target_url` | Upstream BigQuery API URL |
| `BQ_JOB_OPTIMIZER_URL` | _(empty = pass-through)_ | `bq_job_optimizer_url` | Rabbit optimizer base URL. The Terraform default is `https://api.followrabbit.ai/bq-job-optimizer` |
| `BQ_JOB_OPTIMIZER_TIMEOUT` | `2s` | `bq_job_optimizer_timeout` | Optimizer call timeout |
| `DEFAULT_API_KEY` | _(unset)_ | `api_keys` entry `default` | Fallback Rabbit API key |
| `API_KEY_ROUTES` | _(unset)_ | `api_keys` (non-`default` aliases) | Path alias → key map, `alias1=key1,alias2=key2` |
| `REQUEST_TIMEOUT` | `10m` | `request_timeout` | Upstream request timeout |
| `MAX_BODY_BYTES` | `1048576` | `max_body_bytes` | Max buffered body size |
| `LOG_LEVEL` | `info` | `log_level` | Log verbosity |
| `ENABLE_POOL_REROUTE` | _(unset = off)_ | `enable_pool_reroute` | On-demand pool rerouting. Pool projects are read from the optimizer, not configured here |
| `METRICS_PORT` | _(unset = not served)_ | `extra_env` | Port the Prometheus `/metrics` endpoint is served on (see [Monitoring](#monitoring)). Needs image >= `v0.4.0`; older images always serve it on `PORT` |

### Pool rerouting needs a key of its own

Turning on `enable_pool_reroute` requires an API key the proxy can use **on its
own behalf**, because it reads the pool project list from the optimizer on a
background refresh — not on the back of a client request.

This catches out a deployment where every client sends its own `rabbit-api-key`
header. That works fine for per-request optimization, so it can look like the
proxy "has" a key. The background refresh has no incoming request to take one
from, so with the flag on and nothing configured the proxy refuses to start:

```
failed to load config: ENABLE_POOL_REROUTE=true requires an API key (DEFAULT_API_KEY or API_KEY_ROUTES)
```

Supply one through `api_keys` (a `default` alias, or any route alias) or the
Secret Manager options.

> **A secret that exists but is empty passes the plan.** The module's
> precondition checks that a key mechanism is *configured*; Terraform cannot
> read the secret's value. An empty secret therefore plans cleanly and fails
> when the container starts — the revision never becomes ready, and traffic
> stays on the previous one.

The pool list is **per-tenant**: use a key belonging to the tenant whose pool
the jobs should land in, since the proxy allowlists only that tenant's pool
projects.


## Updating the Proxy

> **Note (empty API keys).** An API key given as an empty string is now treated
> as *no key*, the same as omitting it — previously it rendered `DEFAULT_API_KEY`
> as an empty environment variable, which looked configured but could not be
> used. Blank-valued entries in `api_keys` / `api_key_routes` are dropped for the
> same reason. If you were passing an empty value (easy to do when wiring a key
> from a CI secret that is not set — GitHub Actions substitutes `""`), your next
> `terraform apply` will create a new revision that simply omits the variable.
> Behaviour is unchanged; the proxy treated both as no key. What does change:
> `enable_pool_reroute = true` with only blank keys now fails at plan time with
> a clear message instead of producing a revision that cannot start.


By default this package deploys the `latest` release tag. Because the tag itself doesn't change between releases, a plain `terraform apply` sees no diff — force a new revision to pull the newest image:

```bash
terraform apply -replace="google_cloud_run_v2_service.proxy"
```

> **Public deployments:** replacing the service destroys and recreates it, which wipes its IAM policy — including the `allUsers` invoker binding from `allow_unauthenticated = true`. The service will return `403` until the binding is re-applied. Replace the invoker binding in the **same** apply so it's recreated alongside the service:
>
> ```bash
> terraform apply \
>   -replace="google_cloud_run_v2_service.proxy" \
>   -replace='google_cloud_run_v2_service_iam_member.public_invoker[0]'
> ```
>
> Pinning `image_tag` (below) avoids this entirely — it updates the service in place without recreation.

**Pinning versions instead (recommended for production change management):** set the `image_tag` variable to a release tag and bump it deliberately — each change is a normal, reviewable Terraform diff:

```hcl
image_tag = "v0.1.0"
```

Running deployments are never changed automatically either way — Cloud Run resolves the image when a revision is created, so a new release only reaches you when you apply.

Before you bump the tag, read the [release notes](CHANGELOG.md): they list what changed in each release and the digest of its image.

## Removing the Proxy

```bash
terraform destroy
```

This removes the Cloud Run service, service account, and IAM bindings. Your BigQuery data and configurations are unaffected. Remember to point your clients back to `https://bigquery.googleapis.com`.

## Performance Testing

The [perftest/](perftest/) directory contains a standalone Go CLI tool for benchmarking the proxy against direct BigQuery API calls. Use it to verify that the proxy adds negligible overhead in your environment.

```bash
cd perftest
go build -o perftest main.go
./perftest --project-id=YOUR_PROJECT --proxy-url=https://bq-reverse-proxy-xxxxxxxxxx-ey.a.run.app
```

The tool runs four scenario categories — small queries (latency overhead), medium queries (throughput), large queries (streaming & memory), and concurrent load (scale). See the [perftest README](perftest/README.md) for full documentation, flags, and usage examples. In Rabbit's own testing the proxy adds ~10–50ms at p50 for small queries and streams multi-MB result sets with kilobyte-range memory overhead.

## Migrating from the old BQ Proxy

If you deployed the previous `bq-proxy` package from this repository:

1. Deploy the new proxy alongside the old one (this package uses the service name `bq-reverse-proxy`, so no conflicts).
2. Note the config changes: `rabbit_api_key` → `api_keys` entry `default`, `rabbit_api_base_url` → `bq_job_optimizer_url` (defaults to the global public endpoint — normally nothing to set), and `default_pricing_mode` / `reservation_ids` are gone (managed server-side by Rabbit).
3. Switch your clients' endpoint to the new proxy URL.
4. `terraform destroy` the old deployment.

## Troubleshooting


| Symptom                              | Likely Cause               | Fix                                                                                                                                       |
| ------------------------------------ | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Image pull fails on deploy           | Artifact Registry access   | The registry allows all authenticated GCP identities to pull. Make sure the Cloud Run service agent exists (deploy once) and the region prefix in `image_registry` is valid |
| HTML `401` on every request          | Cloud Run IAM gate         | You set `allow_unauthenticated = false` with SDK clients. Use `allow_unauthenticated = true` + network-level protection (see [Choosing an Access Model](#choosing-an-access-model)) |
| `404` / connection refused           | Ingress setting            | `INGRESS_TRAFFIC_INTERNAL_ONLY` blocks traffic from outside your VPC — SaaS clients (Looker, dbt Cloud) need `INGRESS_TRAFFIC_ALL`             |
| Health check passes but queries fail | BigQuery API not enabled   | Enable `bigquery.googleapis.com` on your project                                                                                          |
| Queries succeed but no optimization  | Missing or invalid API key | Verify the `default` API key is set correctly and `bq_job_optimizer_url` was not overridden. Check logs: `gcloud run services logs read bq-reverse-proxy --region=REGION` |
| Jobs fail with `Override to 'none' is not enabled` | `reservation_override_mode` not set | The optimizer routed the job to on-demand, but the job's project does not allow that override. Set `ALLOW_ANY_OVERRIDE` — see [Allowing on-demand reservation overrides](#allowing-on-demand-reservation-overrides) |
| High latency on first request        | Cold start                 | Increase `min_instances` to 1 or higher                                                                                                   |


## Support

Create your API key yourself in the Rabbit UI at [app.followrabbit.ai/api-keys](https://app.followrabbit.ai/api-keys). For any other issues with the proxy, contact your Rabbit representative or reach out to [support@followrabbit.ai](mailto:support@followrabbit.ai).
