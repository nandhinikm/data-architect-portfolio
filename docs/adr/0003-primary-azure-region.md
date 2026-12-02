
- Status: Accepted
- Date: 2026-11-22
- Deciders: Nandhini

## Context
Northbridge Retail Bank (fictional, see docs/client/CLIENT-BRIEF.md) needs a governed analytics platform on Azure. The decision is driven by these requirements:

- NFR-05: data residency, UK only.
- NFR-04: tier 1 RPO of 15 minutes and RTO of 4 hours.
- NFR-03: 99.9% availability for serving layers.
- NFR-08: run cost under 120k GBP per year (stretch).
- Regulation: FCA and PRA operational resilience and outsourcing expectations, UK GDPR.

## Options considered
| Option | Pros | Cons | Cost | Risk |
|---|---|---|---|---|
| A. UK South only (zone-redundant) | Cheapest, simplest, survives a datacentre failure via availability zones | No protection against a full regional outage, weak fit for tier 1 RTO and for regulator resilience expectations | Lowest | High for tier 1 workloads |
| B. UK South primary + UK West DR | Meets UK residency, Azure paired region (geo-replication such as GRS/GZRS is available), fits the 4-hour RTO | DR capacity and replication cost, UK West has a smaller service footprint and no availability zones, async replication lag | Medium | Medium: service and SKU gaps in UK West |
| C. UK South + non-UK region (for example North Europe) | Broadest service availability, mature DR capacity | Breaks NFR-05 (UK-only residency), needs transfer assessment under UK GDPR and extra regulator justification | Medium | High: compliance |

## Decision
Option B: UK South as primary, UK West as the DR region.

Deciding factors, in order:
1. NFR-05 rules out option C, so it is not a trade-off.
2. NFR-04 and NFR-03 rule out option A for tier 1 workloads.
3. Cost: DR is tiered. Tier 1 gets warm standby, lower tiers get backup and rebuild from infrastructure as code, so the full DR cost is not paid for every workload.

## Consequences
Positive:
- Meets UK residency and gives a credible regional DR story for regulators.
- Tiered DR keeps the cost proportional to business criticality.

Negative and risks:
- DR capacity and duplicate storage add run cost against NFR-08. The cost model (Day 51) must show it explicitly.
- Storage geo-replication is asynchronous and its lag is not guaranteed. A 15-minute RPO for tier 1 sits right at that edge, so storage replication alone is not enough. Tier 1 needs an extra mechanism, for example replayable source CDC and Event Hubs retention, so data can be reconstructed after failover.
- UK West has fewer services and SKUs and no availability zones, so some workloads may not be deployable there as-is.
- Failover is not automatic for every service. A tested runbook and a DR exercise are required (planned for Day 49).

## Revisit triggers
- A required service or SKU (for example Fabric capacity, Databricks, Purview or Event Hubs tier) is not available in UK West, or its DR behaviour does not meet the tier 1 RPO.
- The measured replication lag in a DR test exceeds the RPO target.
- Annual DR cost exceeds an agreed share of the run budget.
- Microsoft changes the regional pairing or service footprint.

## Validation to do before treating this as final
- Check current service availability in UK West for every platform component, since this changes over time.
- Check each service's documented DR and failover behaviour (storage, Fabric/OneLake, Event Hubs, Key Vault, Purview).
- Measure real replication lag in the Day 49 DR exercise.

## Azure vs GCP note
GCP has a single UK region (London, europe-west2), so a UK-only DR design with two regions is harder there. Options are single-region with zonal resilience, or a multi-region or dual-region setup that may place data outside the UK and needs a residency decision. This is a point where Azure's paired UK regions make the residency requirement easier to meet. Verify GCP's current UK region options before relying on this.
EOF
