# MarketingSkills integration map — Customer 360 Intelligence

Upstream: https://github.com/coreyhaines31/marketingskills (MIT; retain licence and attribution when redistributing).

This repository remains a synthetic-data learning lab for AEP/XDM, identity resolution, consent, RTCDP audiences, Query Service, and activation contracts.

## Candidate mappings
- customer-research → VOC and persona hypotheses
- analytics-tracking → event taxonomy and measurement design
- churn-prevention → illustrative retention use cases
- email-sequence → journey content planning
- ab-test-setup → audience/experience experiment design
- revops → lifecycle and lead handoff design

## Mandatory privacy boundary
Use synthetic data only. Do not ingest real customer records, identifiers, emails, consent records, or credentials into upstream skills. Preserve explicit identity ownership, consent eligibility, and data minimisation. MarketingSkills cannot resolve identities, change consent, publish audiences, or activate destinations. Activation remains a documented simulation unless separately authorised and reviewed.

Pin upstream commit, inspect all files and licence, isolate imports under a separate namespace, and run deterministic contract tests. Existing lab contracts and tests remain authoritative.
