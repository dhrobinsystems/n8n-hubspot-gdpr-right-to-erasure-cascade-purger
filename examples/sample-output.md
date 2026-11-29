# Sample Output (`SANDBOX_MODE=true`)

Sanitized output emitted at `Finalize Erasure Certificate Report` during a sandbox dry-run test:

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
  "compliance_certificates": [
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
  ],
  "blocked_requests": [],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}