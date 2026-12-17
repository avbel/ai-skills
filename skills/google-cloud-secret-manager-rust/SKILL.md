---
name: google-cloud-secret-manager-rust
description: Google Cloud Secret Manager conventions for Rust - google-cloud-secretmanager-v1 crate selection, ADC/IAM setup, access/create/rotate/list/delete secrets, version pinning, and get_secret(key) helpers returning None when unconfigured.
---

# Google Cloud Secret Manager for Rust

Use this skill when adding, reviewing, or debugging Google Cloud Secret Manager usage in Rust projects.

Primary sources to refresh when behavior matters:

- `googleapis/google-cloud-rust`, crate `google-cloud-secretmanager-v1`
- Crates.io metadata for `google-cloud-secretmanager-v1`, `google-secretmanager1`, and `gcloud-sdk`
- Docs.rs for `google-cloud-secretmanager-v1` and `google-cloud-gax`
- Google Cloud Secret Manager docs: client libraries, access secret version, best practices, API enablement

As of the 2026-12-17 source check, prefer `google-cloud-secretmanager-v1 = "2.1"` (`2.1.0`, published 2026-12-15 from the official `googleapis/google-cloud-rust` repository, Apache-2.0 licensed, MSRV `1.93.0`), alongside `google-cloud-gax = "1.16"` and `google-cloud-auth = "1.20"` when needed directly. The generated client shape remains `SecretManagerService::builder().build().await?`, request builders such as `access_secret_version().set_name(...).send().await?`, and payload bytes at `response.payload.unwrap().data`. Note two Dec 2026 (`2.1.0`) behaviors: `builder().build().await` fails earlier when credentials are missing (pass `google_cloud_auth::credentials::anonymous::Builder::new().build()` in credential-free tests), and HTTP clients no longer follow `3xx` redirects automatically.

## Crate Choice

Use `google-cloud-secretmanager-v1` for new Rust code:

```toml
[dependencies]
google-cloud-secretmanager-v1 = "2.1"
tokio = { version = "1", features = ["sync"] }
```

TLS crypto provider note: `default-rustls-provider` (`aws-lc-rs`) is enabled by default. If your app standardizes on `ring` or a custom rustls provider, set `default-features = false` and call `rustls::crypto::CryptoProvider::install_default()` at startup. For regional secret backup operations, the crate also exposes `SecretOperationsService` (regional endpoint `secretmanager.{location}.rep.googleapis.com`).

Why this crate:

- It is the focused Secret Manager client from the official Google Cloud Rust repo.
- It uses Application Default Credentials (ADC) by default through the Google Cloud Rust stack.
- It exposes typed models, builders, Secret Manager IAM helpers, and `google_cloud_gax::error::Error`.
- It has frequent 2026 releases and substantially more Secret-Manager-specific recent downloads than `google-secretmanager1`.

Alternatives:

- Use `google-secretmanager1` only when a project already standardizes on `google-apis-rs`, REST-style clients, and `yup-oauth2`.
- Use `gcloud-sdk` only when a project already depends on its broad generated Google API surface. It is popular, but much larger than needed for a narrow Secret Manager integration.
- Do not hand-roll raw REST calls unless the project has an established HTTP/auth abstraction that already handles Google auth, retry, timeout, and error mapping correctly.

## Current Defaults

- Enable the API once per project:
  ```bash
  gcloud services enable secretmanager.googleapis.com
  ```
- Use ADC. For local development:
  ```bash
  gcloud auth application-default login
  ```
- In production, prefer the runtime service account on Cloud Run, GKE Workload Identity, Compute Engine metadata credentials, or Workload Identity Federation. Avoid long-lived service account JSON keys unless the project has no better option.
- Grant runtime readers `roles/secretmanager.secretAccessor` on only the needed secrets. Use admin roles only for provisioning, rotation, or maintenance tooling.
- Reuse `SecretManagerService`; it holds a connection pool internally and is cheap to clone.
- Never log secret values, full payloads, or environment dumps.
- Do not fallback to environment variables for secret values. If Secret Manager is not configured, return `Ok(None)` and make the caller decide whether the secret is required.

## Configuring GCP Settings

Use one of these configuration paths. These settings identify Google Cloud resources and credentials; they must not contain secret payload values.

1. Full resource names at the call site:
   ```rust
   let db = get_secret("projects/my-project/secrets/DATABASE_URL/versions/42").await?;
   let key = get_secret("projects/my-project/locations/us-central1/secrets/API_KEY/versions/latest").await?;
   ```
   Use this for cross-project reads, regional secrets, or per-secret version pinning.

2. App-specific env settings for resource names only:
   ```bash
   SECRET_MANAGER_PROJECT_ID=my-project
   SECRET_MANAGER_LOCATION=us-central1
   SECRET_MANAGER_VERSION=42
   ```
   `SECRET_MANAGER_LOCATION` is optional for global secrets. `SECRET_MANAGER_VERSION` defaults to `latest`.

3. Standard Google Cloud project env settings:
   ```bash
   GOOGLE_CLOUD_PROJECT=my-project
   GCP_PROJECT=my-project
   GCLOUD_PROJECT=my-project
   GOOGLE_CLOUD_LOCATION=us-central1
   GOOGLE_CLOUD_SECRET_VERSION=42
   ```
   Prefer one project variable, not all three. The extra names exist because different Google runtimes and older apps expose different project env vars.

4. Local ADC user credentials:
   ```bash
   gcloud auth application-default login
   gcloud auth application-default set-quota-project my-project
   gcloud config set project my-project
   ```
   Still set `SECRET_MANAGER_PROJECT_ID` or `GOOGLE_CLOUD_PROJECT` when the app builds resource names from short secret IDs.

5. Google Cloud runtime ADC:
   - Cloud Run, Cloud Functions, GKE Workload Identity, and Compute Engine can use the attached service account through metadata credentials.
   - Configure the runtime service account, grant it `roles/secretmanager.secretAccessor` on the needed secrets, and set project/location/version through the platform's normal config mechanism.

6. Off-GCP or CI without keys:
   - Prefer Workload Identity Federation.
   - Point `GOOGLE_APPLICATION_CREDENTIALS` at the generated external-account credentials file.
   - Keep project/location/version settings separate from the credentials file.

7. Service account key file, only when unavoidable:
   ```bash
   GOOGLE_APPLICATION_CREDENTIALS=/secure/path/service-account.json
   SECRET_MANAGER_PROJECT_ID=my-project
   ```
   Never commit the JSON key, never put it in the skill, and prefer replacing it with runtime ADC or Workload Identity Federation.

8. Explicit client options when the project already has a config module:
   ```rust
   let client = SecretManagerService::builder()
       .with_endpoint("https://secretmanager.googleapis.com")
       .build()
       .await?;
   ```
   Secret Manager access requests still need full resource names such as `projects/<project>/secrets/<secret>/versions/<version>`.

## Simplest App Integration

For an existing Tokio-based app, add one `secret.rs` module and import `get_secret()` wherever config is loaded. Prefer reading secrets during startup and passing ordinary config values into the rest of the app.

Do not write the module by hand: `scripts/create-secret-module.sh` generates it (see the Scaffold Script section below). The full listing is in [references/secret-module.md](references/secret-module.md); the script is authoritative if they ever disagree.

The generated module's public API surface:

```rust
// src/secret.rs
pub enum SecretError {
    ClientInit(Box<dyn std::error::Error + Send + Sync>),
    SecretManager(GcpError),  // google_cloud_secretmanager_v1::Error
    EmptyPayload(String),
    Utf8(FromUtf8Error),
}

/// Lazily initializes a shared SecretManagerService (tokio OnceCell) and
/// reads one secret. Returns Ok(None) when Secret Manager is unconfigured:
/// no project env var, missing ADC, or a 400/401/403/404-style error.
pub async fn get_secret(key: &str) -> Result<Option<String>, SecretError>;

/// Same as get_secret() but uses a caller-supplied client (e.g. a mock
/// built via from_stub in tests).
pub async fn get_secret_with_client(
    client: &SecretManagerService,
    key: &str,
) -> Result<Option<String>, SecretError>;
```

The two most instructive internals:

```rust
// `key` may be a short secret ID or a full resource name; the version
// defaults to `latest` and can be pinned via env.
fn secret_version_name(key: &str) -> Option<String> {
    let version = secret_manager_version_id();

    if key.starts_with("projects/") {
        return Some(if key.contains("/versions/") {
            key.to_owned()
        } else {
            format!("{key}/versions/{version}")
        });
    }

    let project_id = secret_manager_project_id()?;
    let parent = match secret_manager_location() {
        Some(location) => format!("projects/{project_id}/locations/{location}"),
        None => format!("projects/{project_id}"),
    };

    Some(format!("{parent}/secrets/{key}/versions/{version}"))
}

// "Unconfigured" (-> Ok(None)) means HTTP 400/401/403/404 or an error
// message about missing ADC, permission denied, not found, or the
// Secret Manager API not being enabled; anything else is a hard error.
fn is_secret_manager_unconfigured(error: &GcpError) -> bool { /* ... */ }
```

Use it like this:

```rust
let database_url = get_secret("DATABASE_URL").await?;
let stripe_key = get_secret("STRIPE_API_KEY").await?;
```

For required secrets, fail explicitly at the configuration boundary:

```rust
let database_url = get_secret("DATABASE_URL")
    .await?
    .ok_or_else(|| anyhow::anyhow!("DATABASE_URL is not configured in Secret Manager"))?;
```

Use full resource names when a project needs regional secrets or cross-project access:

```rust
let key = get_secret(
    "projects/shared-secrets/locations/us-central1/secrets/STRIPE_API_KEY/versions/42",
)
.await?;
```

## Scaffold Script

To add the integration module quickly:

```bash
bash /mnt/skills/user/google-cloud-secret-manager-rust/scripts/create-secret-module.sh --out src/secret.rs
```

Options:

- `--out <path>`: output file, default `src/secret.rs`.
- `--force`: overwrite an existing file.

The script prints JSON to stdout and status to stderr.

## Common Operations

Create a reusable client:

```rust
use google_cloud_secretmanager_v1::client::SecretManagerService;

let client = SecretManagerService::builder().build().await?;
```

Access a secret version:

```rust
let name = format!("projects/{project_id}/secrets/{secret_id}/versions/{version_id}");
let response = client.access_secret_version().set_name(name).send().await?;
let payload = response.payload.expect("Secret Manager returned no payload");
let value = String::from_utf8(payload.data.to_vec())?;
```

Create a secret with automatic replication:

```rust
use google_cloud_secretmanager_v1::model::replication::Automatic;
use google_cloud_secretmanager_v1::model::{Replication, Secret};

let secret = Secret::new().set_replication(Replication::new().set_automatic(Automatic::new()));

let created = client
    .create_secret()
    .set_parent(format!("projects/{project_id}"))
    .set_secret_id("DATABASE_URL")
    .set_secret(secret)
    .send()
    .await?;
```

Add a new version:

```rust
use google_cloud_secretmanager_v1::model::SecretPayload;

let parent = format!("projects/{project_id}/secrets/DATABASE_URL");
let version = client
    .add_secret_version()
    .set_parent(parent)
    .set_payload(SecretPayload::new().set_data(database_url.as_bytes().to_vec()))
    .send()
    .await?;
```

List secrets and versions:

```rust
use google_cloud_gax::paginator::ItemPaginator as _;

let mut secrets = client
    .list_secrets()
    .set_parent(format!("projects/{project_id}"))
    .by_item();

while let Some(secret) = secrets.next().await.transpose()? {
    println!("{:?}", secret);
}

let mut versions = client
    .list_secret_versions()
    .set_parent(format!("projects/{project_id}/secrets/DATABASE_URL"))
    .by_item();
```

If you use paginator helpers directly, add a matching `google-cloud-gax` dependency:

```toml
google-cloud-gax = "1.16"
```

Disable, re-enable, or destroy a version:

```rust
let name = format!("projects/{project_id}/secrets/DATABASE_URL/versions/42");
client.disable_secret_version().set_name(name.clone()).send().await?;
client.enable_secret_version().set_name(name.clone()).send().await?;
client.destroy_secret_version().set_name(name).send().await?;
```

Delete a secret only when every consumer has migrated away:

```rust
client
    .delete_secret()
    .set_name(format!("projects/{project_id}/secrets/OLD_SECRET"))
    .send()
    .await?;
```

Read or check IAM:

```rust
let resource = format!("projects/{project_id}/secrets/DATABASE_URL");
let policy = client.get_iam_policy().set_resource(resource.clone()).send().await?;
let permissions = client
    .test_iam_permissions()
    .set_resource(resource)
    .set_permissions(["secretmanager.versions.access"])
    .send()
    .await?;
```

`test_iam_permissions` is for diagnostics and user interfaces. Do not use it as the sole authorization check for a privileged action because Google documents this style of method as permission-aware tooling, not authorization enforcement.

## Rotation and Versioning

- For production, pin `GOOGLE_CLOUD_SECRET_VERSION` to a numeric version and roll it forward through normal deploys. Use `latest` only when the blast radius is acceptable.
- A safe rotation is: create/add version, deploy consumers pinned to the new version, monitor, disable the old version, wait, then destroy the old version.
- Adding a version and accessing that version by number is strongly consistent. Other operations and IAM propagation are eventually consistent, so do not assume a newly granted role works immediately.
- Prefer automatic replication unless the workload has explicit data residency requirements. For regional secrets, include `/locations/<location>` in the resource name or set `GOOGLE_CLOUD_LOCATION`.

## Local Dev and Tests

- Do not read secret values from env vars. For local dev, either configure ADC and a development project or let `get_secret()` return `Ok(None)` and use non-secret local defaults outside the secret helper.
- In unit tests, leave `GOOGLE_CLOUD_PROJECT` unset to exercise the `Ok(None)` path, call `get_secret_with_client()` with a mocked `SecretManagerService::from_stub(...)`, or pass `.with_credentials(google_cloud_auth::credentials::anonymous::Builder::new().build())` when testing builder wiring without ADC (`2.1.0+` fails `build().await` early if credentials are missing).
- For integration tests, use a dedicated project or secret prefix, create a temporary secret, add a version, access it, then disable/destroy/delete during cleanup.
- If the app reads secrets on every request, cache the promise/future or load once at startup. Secret Manager calls have quota and latency; a deploy or autoscaling event can create a burst.

## Binary Secrets

For binary values, expose a separate helper that returns bytes; do not decode as UTF-8:

```rust
pub async fn get_secret_bytes(client: &SecretManagerService, name: &str) -> Result<Vec<u8>, SecretError> {
    let response = client
        .access_secret_version()
        .set_name(name.to_owned())
        .send()
        .await
        .map_err(SecretError::SecretManager)?;

    let payload = response
        .payload
        .ok_or_else(|| SecretError::EmptyPayload(name.to_owned()))?;

    Ok(payload.data.to_vec())
}
```

## Installation

Manual install for Claude Code:

```bash
cp -r skills/google-cloud-secret-manager-rust ~/.claude/skills/
```

For claude.ai Projects, add the skill to project knowledge or paste this `SKILL.md` into the conversation. If web access is required, allow `cloud.google.com`, `docs.rs`, `crates.io`, and `github.com`.

## Review Checklist

- The code uses `google-cloud-secretmanager-v1` for new integrations unless the project already standardizes on `google-apis-rs` or `gcloud-sdk`.
- ADC setup is documented; service account keys are not committed or encouraged as the default.
- Runtime service accounts have `roles/secretmanager.secretAccessor` only on needed secrets.
- The app does not log secret payloads or dump environment variables.
- Production consumers pin numeric versions or consciously accept `latest`.
- Missing Secret Manager configuration returns `Ok(None)`; required secrets are checked explicitly by the caller.
- The code does not fallback to env vars for secret values.
- Secret Manager clients are reused, and secret values are cached where repeated reads would add latency or quota pressure.
