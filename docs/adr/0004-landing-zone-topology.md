# ADR-0004: Landing zone and network topology

- Status: Accepted
- Date: 2026-12-02
- Deciders: Nandhini

## Context
The platform must keep all data in the UK (NFR-05), have no public endpoints on data stores (NFR-11), log all access (NFR-10) and recover from a regional failure (NFR-04). The bank is regulated, so governance and network control must be central and auditable. See ADR-0003 for the region decision.

## Options considered
| Option | Pros | Cons | Cost | Risk |
|---|---|---|---|---|
| A. Single subscription, flat VNet | Simple, quick to start | No isolation between environments, weak policy scoping, does not scale, poor audit story | Lowest | High: governance and blast radius |
| B. Hub-and-spoke VNets with Azure Firewall, management group hierarchy (Azure landing zone pattern) | Central egress and inspection, clear environment isolation, policy at management group level, well-understood by regulators and auditors | More components to run, firewall cost, DNS design effort | Medium | Medium: operational complexity |
| C. Virtual WAN managed hub | Less hub plumbing, built-in routing, good for many branches or regions | Less control over some patterns, extra cost, fewer teams have experience, our footprint is two regions with few branches | Medium to high | Medium: fit and cost |

## Decision
Option B: management group hierarchy following the Azure landing zone pattern, with a hub VNet per region (UK South primary, UK West DR) and one spoke subscription per environment (dev, test, prod) for the data platform.

- Policies are assigned at management group level: allowed locations (UK South and UK West only), deny public network access on storage and key vault, require diagnostic settings to central Log Analytics, require tags.
- Private endpoints are used for data services. Private DNS zones live in the connectivity subscription and are linked to the spokes.
- Egress goes through the hub firewall.

## Consequences
Positive: central policy and audit, clean environment separation, and a topology regulators recognise.
Negative: firewall and DNS add cost and operational effort, and private endpoints for every service increase build time (R-03).
Fabric note: Fabric is a SaaS service, so isolation is handled with tenant and workspace-level private link and capacity settings, not VNet injection. The network design must be checked against Fabric's current private link and outbound access features before build.

## Revisit triggers
- More than two regions or many branch connections, where Virtual WAN becomes more attractive.
- Firewall cost becomes a material share of the run budget.
- A required service does not support private endpoints in the target region.

## Azure vs GCP note
GCP uses an organisation, folders and projects for the equivalent hierarchy, VPC networks with Shared VPC or hub-style designs, and VPC Service Controls for an API-level exfiltration perimeter. Organisation policy constraints (for example resource location restriction) play the role of Azure Policy.
