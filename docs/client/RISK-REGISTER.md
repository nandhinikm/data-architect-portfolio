# Risk register: Northbridge data platform (initial)

| ID | Risk | Likelihood | Impact | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|
| R-01 | A required service or SKU is unavailable or limited in UK West | Medium | High | Validate service availability per component before build; tiered DR; revisit ADR-0003 | Architect | Open |
| R-02 | Geo-replication lag exceeds the 15-minute tier 1 RPO | Medium | High | Replayable CDC and Event Hubs retention; measure lag in DR exercise | Architect | Open |
| R-03 | Private networking complexity (DNS, private endpoints) delays delivery | High | Medium | Central private DNS in connectivity subscription; reusable Terraform modules | Platform lead | Open |
| R-04 | Team has limited Kafka and streaming experience | Medium | Medium | Managed Event Hubs, training plan, pair delivery | Delivery lead | Open |
| R-05 | Cost overruns from always-on capacity | Medium | Medium | Capacity right-sizing, budgets and alerts, scheduled scale-down in non-prod | FinOps owner | Open |
| R-06 | 18-month migration window slips | Medium | High | Wave plan, early parallel run, clear cutover and rollback criteria | Programme manager | Open |
| R-07 | Erasure from immutable storage and backups cannot meet 30 days | Medium | High | PII isolation and tokenisation; documented backup retention behaviour | Data protection lead | Open |
| R-08 | Deny policies block legitimate deployments, including managed resources created by services such as Databricks or Fabric | Medium | Medium | Roll out in Audit first, review compliance, then enforce; policy exemptions with owner and expiry; test policies in the sandbox | Platform lead | Open |
| R-09 | Policy exemptions and exceptions accumulate and weaken the guardrails over time | Medium | Medium | Exemption register with expiry dates, monthly review, alert on new exemptions, report compliance to the architecture board | Architect | Open |
