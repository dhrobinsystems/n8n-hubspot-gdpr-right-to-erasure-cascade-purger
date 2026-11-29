# Changelog

All notable changes to `n8n-hubspot-gdpr-right-to-erasure-cascade-purger` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-29

### Added
- Twenty-four-hour schedule trigger and authenticated `POST` webhook (`/webhook/hubspot-gdpr-erasure`) supporting single or queued erasure requests.
- Configuration validator (`Load & Validate Erasure Request Config`) enforcing `SANDBOX_MODE=true` by default and explicit erasure confirmation gates.
- Subject lookup node (`Locate Subject Across HubSpot & Targets`) with retry and backoff.
- Multi-system cascade erasure executor (`Execute Cascade Purge & Issue PII-Free Certificate`) coordinating HubSpot GDPR deletion, PostgreSQL bridge purge, Smartlead blocklist suppression, and Slack lookup while issuing PII-free certificates.
- Sandbox-gated PII-free Slack digest (`Post PII-Free Slack Audit Digest`) and final certificate report (`Finalize Erasure Certificate Report`).
- Complete repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).