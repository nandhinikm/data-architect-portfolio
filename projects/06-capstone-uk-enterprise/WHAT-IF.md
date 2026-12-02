# What-if scenarios: landing zone and platform

## 1. A developer enables public network access on a storage account
- Detection: Azure Policy deny blocks creation or update; compliance report and Defender alerts flag any exception.
- Response: revert the setting, review who requested it and why, add a private endpoint instead.
- Prevention: deny policy at management group level, no standing owner rights, PIM for elevated access.
- Trade-off: occasional friction for developers, handled by a fast exception process with expiry.
- GCP equivalent: organisation policy constraints and VPC Service Controls.

## 2. UK South is unavailable
- Detection: Azure Service Health, synthetic probes against serving endpoints.
- Response: declare incident, follow the tiered DR runbook, fail over tier 1 to UK West, communicate expected RTO.
- Prevention: DR exercises, infrastructure as code for the DR spoke, validated service availability in UK West.
- Trade-off: DR capacity cost and replication lag against RPO.
- GCP equivalent: regional resilience is harder with one UK region; multi-region options need a residency decision.

## 3. Private DNS resolution breaks after a change
- Detection: pipeline failures with name resolution errors, connectivity checks, alert on DNS query failures.
- Response: roll back the change, check zone links on the affected spoke.
- Prevention: DNS zones managed as code in the connectivity subscription, peer-reviewed changes, a test pipeline that resolves each private endpoint name.
- Trade-off: central ownership slows ad hoc changes in exchange for stability.
- GCP equivalent: Cloud DNS private zones and Private Service Connect endpoints.
