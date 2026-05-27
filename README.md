# BlastPermit
> The last permit you'll ever lose in an email thread.

BlastPermit automates the entire blast permit lifecycle — from initial filing with regulatory bodies to post-blast compliance archiving. It knows the exact forms, deadlines, and notification rules for 47 jurisdictions and will tell you what your county requires before you've finished typing the address. Operations teams stop blowing schedules over paperwork and start blowing things up on time.

## Features
- Full permit lifecycle management: filing, tracking, renewal, and archival in one place
- Neighbor notification letter generation for all 47 supported jurisdictions, with per-county language compliance baked in
- Automated seismograph report scheduling tied directly to your blast calendar
- Native integration with state regulatory portals — no copy-pasting into government web forms
- Pre-blast checklist engine that catches missing documents before they become a shutdown order

## Supported Integrations
Salesforce, DocuSign, Twilio, ArcGIS, BlastMetrics, SeismoTrack, RegPortal API, ComplianceVault, Stripe, NeuroSync, GovForms Direct, FieldOps360

## Architecture
BlastPermit is built as a set of loosely coupled microservices behind a single API gateway, with each jurisdiction's rule engine isolated so a regulatory update in Nevada doesn't touch anything running in West Virginia. Jurisdiction logic and form templates are stored in MongoDB, which handles the document variability across 47 rule sets without forcing a rigid schema. The notification and scheduling pipelines run asynchronously through a Redis-backed job queue that retains completed job history indefinitely for compliance audit trails. Everything is containerized, everything is observable, and the blast calendar service has never once lost an event.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.