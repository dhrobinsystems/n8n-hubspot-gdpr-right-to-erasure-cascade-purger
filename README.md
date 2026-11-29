# n8n-hubspot-gdpr-right-to-erasure-cascade-purger

Executes verifiable GDPR/CCPA deletion requests across HubSpot, PostgreSQL logs, Smartlead suppression tables, and Slack archives while generating a timestamped compliance certificate without retaining PII.

```text
[24h Schedule / Webhook] ──► [Load & Validate Erasure Config] ──► [Locate Subject Across HubSpot & Targets]
                                                                                       │
                                                                                       ▼
[Finalize Certificate Report] ◄── [Should Post Digest?] ◄── [Execute Cascade Purge & Issue Certificate]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Handling GDPR Article 17 (Right to Erasure) and CCPA/CPRA deletion requests across CRM contacts, outbound suppression lists, relational event/log tables, and chat archives is error-prone when done manually. Worse, compliance logs themselves often accidentally copy the deleted user's email or name into tickets, spreadsheets, or Slack alerts—defeating data minimization.

| Design Area | Problem in Ad-Hoc Erasure Workflows | How This Workflow Solves It |
| :--- | :--- | :--- |
| **Reliability** | Transient API errors, rate limits (`429`), or network blips can interrupt a multi-system erasure cascade mid-flight. | Retries HTTP `429`, `5xx`, and status `0` responses up to `RETRY_MAX_ATTEMPTS` with exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`). |
| **Idempotency** | Re-running or re-verifying erasure requests should not leak PII or corrupt downstream blocklist/purge state. | Uses deterministic `request_id` correlation and non-PII `subject_fingerprint` identifiers while keeping compliance certificates free of personal data (`pii_retained_in_certificate: false`). |
| **Safety Gates** | Accidental webhook calls or unverified requests could trigger irreversible deletion on live records. | Enforces `SANDBOX_MODE=true` by default (webhook payloads can only force sandbox ON, never OFF) and `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION=true` unless `confirm_erasure: true` is provided. |
| **Observability** | Teams lack a single auditable record showing which stages ran, failed, or were skipped without storing raw PII. | Emits per-stage statuses (`hubspot_gdpr_delete`, `postgresql_logs_purge`, `smartlead_suppression_and_purge`, `slack_archive_redaction`), certificate metadata, and error lists. |
| **Schema & Data Integrity** | Deletion logs and Slack alerts often accidentally echo raw subject emails or names into secondary stores. | Strips raw PII from compliance certificates and Slack digests, retaining only `certificate_id`, `request_id`, `regulation`, `subject_fingerprint`, timestamps, and stage statuses. |
| **Failure Modes** | One unreachable purge bridge or missing integration token can stall or obscure partial erasure outcomes. | Isolates per-stage errors in `errors` and marks failed/unconfigured stages explicitly (`FAILED` or `SKIPPED_*`) rather than crashing the entire run silently. |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### ASCII Execution Flow

```text
Daily 24h Erasure Queue Sweep ─────┐
                                    ├─► Load & Validate Erasure Request Config
On-Demand Erasure Request Webhook ──┘            │
                                                ▼
                         Locate Subject Across HubSpot & Targets
                                                │
                                                ▼
                         Execute Cascade Purge & Issue PII-Free Certificate
                                                │
                                                ▼
                                Should Post Erasure Audit Digest?
                                  ├─► true  ─► Post PII-Free Slack Audit Digest ───────────────┐
                                  └─► false ─► Skip Slack Audit Digest (Sandbox or Disabled) ─┴─► Finalize Erasure Certificate Report
```

### Mermaid Diagram

```mermaid
flowchart LR
  sch["Daily 24h Sweep"] --> cfg["Load and Validate Erasure Config"]
  wh["On-Demand Erasure Webhook"] --> cfg
  cfg --> loc["Locate Subject Across HubSpot and Targets"]
  loc --> purge["Execute Cascade Purge and Issue Certificate"]
  purge --> gate{"Should Post Erasure Audit Digest?"}
  gate -- "true" --> slk["Post PII-Free Slack Audit Digest"]
  gate -- "false" --> skip["Skip Slack Audit Digest"]
  slk --> fin["Finalize Erasure Certificate Report"]
  skip --> fin
```

### Stage-by-Stage Breakdown

1. **Triggers & Policy Gate (`Daily 24h Erasure Queue Sweep`, `On-Demand Erasure Request Webhook`, `Load & Validate Erasure Request Config`):**
   - Runs every 24 hours via `n8n-nodes-base.scheduleTrigger` (`typeVersion: 1.2`) or on demand via `POST /webhook/hubspot-gdpr-erasure` protected by `headerAuth`.
   - Normalizes single or queued erasure requests (`subject_email` / `contact_id` / `erasure_requests`), enforces `SANDBOX_MODE=true` by default, checks `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION`, and validates HubSpot, PostgreSQL bridge, Smartlead, and Slack settings.
2. **Subject Discovery (`Locate Subject Across HubSpot & Targets`):**
   - In live mode when HubSpot is enabled, searches or batch-reads the target contact by `contact_id` or `email` to record match counts without copying personal attributes into downstream report objects.
   - In `SANDBOX_MODE=true`, prepares dry-run target records without querying live customer data.
3. **Cascade Purge & PII-Free Certificate Issuance (`Execute Cascade Purge & Issue PII-Free Certificate`):**
   - Blocks unconfirmed requests (`EXPLICIT_CONFIRMATION_REQUIRED`) when `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION=true` and `confirm_erasure` is false.
   - In `SANDBOX_MODE=true`, sets each cascade stage (`hubspot_gdpr_delete`, `postgresql_logs_purge`, `smartlead_suppression_and_purge`, `slack_archive_redaction`) to `DRY_RUN_PLANNED`.
   - In live mode (`SANDBOX_MODE=false`), calls configured endpoints/APIs with exponential backoff retries and issues a timestamped certificate with `pii_retained_in_certificate: false`.
4. **PII-Free Digest & Finalization (`Should Post Erasure Audit Digest?`, `Post PII-Free Slack Audit Digest`, `Skip Slack Audit Digest (Sandbox or Disabled)`, `Finalize Erasure Certificate Report`):**
   - Posts only aggregate counts and run/certificate status metadata to Slack when `SANDBOX_MODE=false` and `SLACK_AUDIT_LOG_ENABLED=true`, then finalizes the certificate report.

## Prerequisites & Required Scopes / Credentials

- **n8n Instance:** Self-hosted or cloud n8n with `executionOrder: "v1"` and `$env` access enabled in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must allow `$env`).
- **Webhook Credential:** If using `On-Demand Erasure Request Webhook`, configure a `Header Auth` credential in n8n to replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`.
- **HubSpot Private App:** Read access to CRM Contacts (`crm.objects.contacts.read`) and GDPR/privacy erasure permission (`gdpr` / privacy erasure scope on your HubSpot Private App) when `HUBSPOT_ERASURE_ENABLED=true`.
- **PostgreSQL Purge Bridge (Optional):** Internal `https://` endpoint (`PG_ERASURE_BRIDGE_URL`, with optional `PG_ERASURE_BRIDGE_TOKEN`) that executes parameterized SQL deletion/redaction of PII rows or logs in PostgreSQL.
- **Smartlead API Key (Optional):** `SMARTLEAD_API_KEY` with global blocklist/lead suppression permissions.
- **Slack Bot Token & Audit Webhook (Optional):** `SLACK_BOT_TOKEN` (`users:read.email`) for subject lookup and `SLACK_AUDIT_LOG_WEBHOOK_URL` pointing to `YOUR_SLACK_CHANNEL_NAME`.

### Pre-Run Checklist

- [ ] Confirm `SANDBOX_MODE=true` and `SLACK_AUDIT_LOG_ENABLED=false` for initial testing.
- [ ] Verify `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION=true` aligns with your privacy and legal review process.
- [ ] Replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` before calling the webhook endpoint.
- [ ] Test with a synthetic `zzz_TEST_` identifier or `example.invalid` email address first—never test live erasure on real customer data until verified.

## Quick Start & Staged Go-Live Steps

### Step 1: Import and Keep Inactive

Save `workflow.json` and import it into n8n via **Import from File**. Keep the workflow **Inactive** (`active: false`) while configuring credentials and testing.

### Step 2: Configure Sandbox Environment

Copy `.env.example` into your environment configuration with `SANDBOX_MODE=true`:

```dotenv
HUBSPOT_ACCESS_TOKEN=YOUR_HUBSPOT_TOKEN
SANDBOX_MODE=true
ERASURE_REGULATION=GDPR_CCPA
REQUIRE_EXPLICIT_ERASURE_CONFIRMATION=true
HUBSPOT_ERASURE_ENABLED=true
SLACK_AUDIT_LOG_ENABLED=false
```

### Step 3: Run a Sandbox Dry-Run Test

Send a synthetic erasure request with `sandbox_mode: true` and `confirm_erasure: true`:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-gdpr-erasure" \
  -H "Content-Type: application/json" \
  -H "X-Custom-Auth: YOUR_WEBHOOK_HEADER_AUTH_TOKEN" \
  -d '{
    "run_id": "zzz_TEST_erasure_dry_run_01",
    "request_id": "zzz_TEST_req_001",
    "regulation": "GDPR",
    "subject_email": "zzz_test_subject@example.invalid",
    "confirm_erasure": true,
    "sandbox_mode": true
  }'
```

Inspect `compliance_certificates` and confirm `pii_retained_in_certificate: false` and no raw email address in the certificate payload.

### Step 4: Go Live on Schedule

1. Validate dry-run outputs and confirm each downstream connector (HubSpot GDPR API, PostgreSQL bridge, Smartlead blocklist, Slack) is tested in staging.
2. Set `SANDBOX_MODE=false` (and optionally `SLACK_AUDIT_LOG_ENABLED=true` with `SLACK_AUDIT_LOG_WEBHOOK_URL`).
3. Activate the workflow in n8n.

## Configuration / Environment Variables & Parameters

### Guardrails, Confirmation & Connector Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `SANDBOX_MODE` | boolean | `true` | Prevents live erasure API calls and Slack digests when `true`. |
| `ERASURE_REGULATION` | string | `GDPR_CCPA` | Default regulatory label (`GDPR`, `CCPA`, `GDPR_CCPA`) recorded on compliance certificates. |
| `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION` | boolean | `true` | Blocks erasure execution for targets unless `confirm_erasure` is true. |
| `HUBSPOT_ERASURE_ENABLED` | boolean | `true` | Enables HubSpot contact lookup and GDPR erasure API in live mode. |
| `HUBSPOT_ACCESS_TOKEN` | string | required in live HS mode | HubSpot Private App bearer token with contact read and GDPR erasure permissions. |
| `PG_ERASURE_BRIDGE_URL` | string | optional | HTTPS endpoint of your internal PostgreSQL log/PII purge service. |
| `PG_ERASURE_BRIDGE_TOKEN` | string | optional | Bearer token sent in `Authorization` header to `PG_ERASURE_BRIDGE_URL`. |
| `SMARTLEAD_API_KEY` | string | optional | Smartlead API key used to blocklist/suppress erased addresses. |
| `SMARTLEAD_API_BASE_URL` | string | `https://server.smartlead.ai/api/v1` | Smartlead API base URL. |
| `SLACK_BOT_TOKEN` | string | optional | Slack bot token (`users:read.email`) for workspace user lookup. |
| `SLACK_API_BASE_URL` | string | `https://slack.com/api` | Slack Web API base URL. |

### Retries & Audit Digest Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `RETRY_MAX_ATTEMPTS` | number (`1-8`) | `3` | Retry attempts for HTTP `429`, `5xx`, or status `0` responses. |
| `RETRY_BASE_DELAY_MS` | number (`250-15000`) | `1500` | Base delay in milliseconds for exponential backoff retries (`base * 2^(attempt - 1)`). |
| `SLACK_AUDIT_LOG_ENABLED` | boolean | `false` | Enables posting a PII-free summary digest to Slack when `SANDBOX_MODE=false`. |
| `SLACK_AUDIT_LOG_WEBHOOK_URL` | string | optional | Slack incoming webhook URL for compliance run digests. |

## Data / Payload / Field / Assertion Reference

### Compliance Certificate Schema (`compliance_certificates[]`)

```json
{
  "certificate_id": "cert_zzz_TEST_req_001_a1b2c3d4",
  "request_id": "zzz_TEST_req_001",
  "regulation": "GDPR",
  "subject_fingerprint": "fp_a1b2c3d4e5f60718",
  "pii_retained_in_certificate": false,
  "issued_at": "2026-11-29T09:30:01.200Z",
  "mode": "SANDBOX_DRY_RUN",
  "verification_status": "DRY_RUN_VERIFIED",
  "cascade_stages": {
    "hubspot_gdpr_delete": { "status": "DRY_RUN_PLANNED" },
    "postgresql_logs_purge": { "status": "DRY_RUN_PLANNED" },
    "smartlead_suppression_and_purge": { "status": "DRY_RUN_PLANNED" },
    "slack_archive_redaction": { "status": "DRY_RUN_PLANNED" }
  }
}
```

### Final Run Report Schema (`Finalize Erasure Certificate Report`)

```json
{
  "run_id": "erasure_2026-11-29T09-30-00-000Z",
  "generated_at": "2026-11-29T09:30:01.200Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "counts": {
    "targeted_requests": 1,
    "certificates_issued": 1,
    "blocked_unconfirmed": 0,
    "total_errors": 0
  },
  "blocked_requests": [],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}
```

## Error Handling, Rate Limits & Edge Cases

- **Retry & Backoff:** Outbound HubSpot, PostgreSQL bridge, Smartlead, and Slack requests retry up to `RETRY_MAX_ATTEMPTS` on HTTP `429`, HTTP `5xx`, or status `0` using exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`).
- **Per-Target & Per-Stage Error Isolation:** Errors on an individual stage or target are recorded in `errors` and reflected in `cascade_stages` (`FAILED`) while allowing remaining targets to complete.
- **Irreversibility & Rollback:** Right-to-erasure deletions are designed to be permanent and non-reversible. Always test in `SANDBOX_MODE=true` against synthetic `zzz_TEST_` records before running live erasures.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Request appears in `blocked_requests` with `EXPLICIT_CONFIRMATION_REQUIRED` | `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION` is `true` and `confirm_erasure` was omitted or false. | Pass `"confirm_erasure": true` on verified requests or set `REQUIRE_EXPLICIT_ERASURE_CONFIRMATION=false` if pre-approved. |
| `PG_ERASURE_BRIDGE_URL` rejected in config | URL does not begin with `https://` in live mode. | Expose your PostgreSQL purge bridge over `https://` or leave `PG_ERASURE_BRIDGE_URL` empty. |
| Stage shows `SKIPPED_UNCONFIGURED` | Optional connector env var (`PG_ERASURE_BRIDGE_URL`, `SMARTLEAD_API_KEY`, `SLACK_BOT_TOKEN`) is not set. | Configure the corresponding environment variables if that system is in your erasure scope. |
| HubSpot GDPR call returns HTTP 403 | Private App lacks GDPR erasure permission. | Enable GDPR/privacy deletion scope on your HubSpot Private App and refresh `HUBSPOT_ACCESS_TOKEN`. |
| `compliance_certificates` is empty | No `subject_email`, `contact_id`, or `erasure_requests` were provided in the trigger payload. | Provide `subject_email` or `contact_id` in the webhook body or `erasure_requests` array. |

## Repository Layout

```text
n8n-hubspot-gdpr-right-to-erasure-cascade-purger/
├── workflow.json          # Importable n8n workflow with 24h/webhook triggers, subject lookup, cascade purge, and PII-free certificate issuer
├── README.md              # Architecture, setup, erasure stages, environment variables, troubleshooting, and operational guide
├── DISCLAIMER.md          # Standalone liability limitation and automation risk disclaimer
├── LICENSE                # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md           # Version history in Keep a Changelog format starting at v1.0.0
├── .env.example           # Environment variable template with safe placeholders
├── .gitignore             # Git ignore patterns for secrets, credentials, test outputs, and OS/IDE artifacts
└── examples/
    └── sample-output.md   # Sanitized example JSON output from a SANDBOX_MODE=true dry-run test
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-gdpr-right-to-erasure-cascade-purger`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
