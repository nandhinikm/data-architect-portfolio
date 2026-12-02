# Client brief: Northbridge Retail Bank (fictional)

## Who they are
A mid-sized UK retail bank with about 2.5 million customers, regulated by the FCA and PRA, headquartered in Manchester with offices in Leeds and Edinburgh. This is a fictional organisation used only for this portfolio.

## Business problem
Data is spread across a legacy on-premises warehouse, a core banking system, a CRM and several third-party APIs. Reports take days to reconcile, there is no consistent customer view, and the bank cannot answer regulator and data subject requests quickly.

## Goals
1. A single governed analytics platform on Azure.
2. A trusted customer 360 and regulatory reporting layer.
3. Near real-time fraud and transaction monitoring signals.
4. A foundation for ML and generative AI use cases.
5. Lower platform run cost than the current estate.

## Data estate (assumed)
| Source | Type | Volume | Frequency |
|---|---|---|---|
| Core banking (Oracle) | Relational, CDC | 8 TB, 40 GB/day change | Continuous |
| Card transactions | Event stream | 15 million events/day | Real time |
| CRM | SaaS API | 300 GB | Daily |
| Open Banking / third-party APIs | REST | 50 GB | Hourly |
| Legacy warehouse (Teradata) | Relational | 60 TB | Migration |
| Documents (contracts, correspondence) | Unstructured | 5 TB | Daily |

## Non-functional requirements (draft)
| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Card transaction freshness | Under 60 seconds end to end |
| NFR-02 | Reporting data freshness | By 06:00 each day |
| NFR-03 | Platform availability | 99.9% for serving layers |
| NFR-04 | RPO / RTO (tier 1) | 15 minutes / 4 hours |
| NFR-05 | Data residency | UK only (UK South primary, UK West DR) |
| NFR-06 | Access | Least privilege, Entra ID, full audit trail |
| NFR-07 | Erasure request turnaround | Within 30 days |
| NFR-08 | Run cost | Under 120k GBP per year (stretch target) |

## Regulation and compliance
UK GDPR and Data Protection Act 2018, FCA and PRA expectations on operational resilience and outsourcing, and ICO guidance on DPIAs. Card data also brings PCI DSS scope.

## Constraints
Existing team of 12 with strong SQL and Azure skills, limited Kafka experience, a fixed 18-month migration window, and no public network exposure of data stores.

## Out of scope
Core banking replacement and front-end applications.

## How this brief is used
Each project in `projects/` states which parts of this brief it addresses, and every ADR references the NFR IDs above.
