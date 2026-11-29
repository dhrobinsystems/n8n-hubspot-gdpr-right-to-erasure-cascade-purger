```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-gdpr-right-to-erasure-cascade-purger`  
**Author / Publisher:** DH Robin Systems

## Educational & Architectural Demonstration Notice

Use at your own risk. The code, workflows, scripts, configuration templates, and documentation provided in this repository (`n8n-hubspot-gdpr-right-to-erasure-cascade-purger`) are provided on an "AS IS" and "AS AVAILABLE" basis for educational and architectural demonstration purposes only, without warranties of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, consequential, or punitive damages resulting from the use, misuse, inability to use, modification, or deployment of these scripts, configurations, and workflows. This includes, without limitation, permanent or irreversible data deletion, incomplete or partial erasure across connected systems, statutory or regulatory compliance shortfalls under GDPR, CCPA/CPRA, or other privacy laws, API rate-limit exhaustion, or unintended or missed notifications.

## Data Erasure, CRM & Alerting Risks

Automating right-to-erasure workflows across HubSpot, PostgreSQL bridges, Smartlead suppression lists, Slack, and compliance certificates carries severe operational risks. Because data erasure can permanently remove records, misconfigured identifiers, missing confirmation gates, stale tokens, incorrect endpoints, or improper testing can delete the wrong records, leave residual data in unconfigured stores, exhaust API rate limits, or expose audit metadata. Always verify behavior in `SANDBOX_MODE=true` and test against synthetic or staging records before running against live data or production systems.

## User Responsibility & Compliance

You are solely responsible for compliance with all applicable laws, regulations, legal holds, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA/CPRA, and CASL), statutory data-retention and legal-hold exceptions, employment and workplace-monitoring rules, API rate limits and quota rules, credential and secret hygiene, and the terms of service of HubSpot, Smartlead, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing and legal/security review in a safe or staging environment before connecting any workflow or script to production environments, live data, or live notification channels.

Licensed under the MIT License. See [LICENSE](LICENSE) for full license terms.