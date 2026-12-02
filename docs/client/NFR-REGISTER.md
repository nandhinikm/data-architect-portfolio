# NFR register: Northbridge Retail Bank (fictional)

Refines the draft NFRs in CLIENT-BRIEF.md into measurable targets, each traced to a design element and the evidence that will prove it. Status values: Planned, In design, Built, Verified.

| ID | Requirement | Measurable target | How measured | Design element | Evidence (ADR / test) | Status |
|---|---|---|---|---|---|---|
| NFR-01 | Card transaction freshness | p95 under 60 s, event to gold | Event timestamp vs gold commit time | Streaming path (Day 21-28) | Project 02 tests | Planned |
| NFR-02 | Reporting freshness | Gold refreshed by 06:00 daily, 99% of days | Pipeline completion SLO | Batch orchestration | Project 04 monitoring | Planned |
| NFR-03 | Availability (serving) | 99.9% monthly | Uptime of semantic model / SQL endpoint | Zone-redundant services, DR | ADR-0003 | In design |
| NFR-04 | RPO / RTO tier 1 | 15 min / 4 h | DR exercise result | UK South + UK West, tiered DR | ADR-0003, Day 49 DR test | In design |
| NFR-05 | Data residency | 100% of data stores in UK South or UK West | Azure Policy compliance | Allowed-locations policy | ADR-0003, ADR-0004 | In design |
| NFR-06 | Access control | Least privilege, no standing admin, quarterly access review | Entra access reviews, PIM logs | Group-based RBAC, PIM | Project 03 | Planned |
| NFR-07 | Erasure turnaround | Within 30 days, evidenced | Erasure request log | PII isolation, delete + compaction | Project 03 | Planned |
| NFR-08 | Run cost | Under 120k GBP per year (stretch) | Cost model vs Cost Management actuals | FinOps controls | Project 05 | Planned |
| NFR-09 | Observability | Every pipeline has freshness, volume and failure alerts | Alert coverage report | Azure Monitor, Log Analytics | Project 04 | Planned |
| NFR-10 | Auditability | All access and admin actions logged and retained for the agreed period | Diagnostic settings coverage by policy | Central Log Analytics, policy | ADR-0004 | In design |
| NFR-11 | Network isolation | No public endpoint on any data store | Azure Policy deny + compliance report | Private endpoints, hub-spoke | ADR-0004 | In design |

## Notes
- Retention periods and the audit retention figure are assumptions. Confirm with the fictional compliance function before treating them as fixed.
- Add a row whenever an ADR introduces a new requirement.
