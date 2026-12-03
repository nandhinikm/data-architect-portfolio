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
We will use the Azure landing zone pattern. Management groups hold the policy, and each environment (dev, test, prod) gets its own spoke subscription for the data platform. Each region has one hub: UK South is primary and UK West is DR.

How it works:
- Governance is set once, at management group level, and inherited by every subscription. That covers allowed regions (UK South and UK West), blocking public network access on storage and Key Vault, central logging, and required tags.
- Data services are reached through private endpoints. Private DNS zones sit in the connectivity subscription and are linked to each spoke, so name resolution is managed in one place.
- Outbound traffic from the spokes goes through the hub firewall, so there is one place to inspect and log it.

We chose this over a flat network because the bank needs central control and a clear audit trail. We chose it over Virtual WAN because we have two regions and few branch sites, so the extra routing automation would not pay for its cost.

## Consequences
Good:
- Policy and audit evidence live in one place, which makes regulator and internal audit conversations simpler.
- A mistake in dev cannot reach prod, because environments are separate subscriptions.
- The topology is a recognised pattern, so new engineers and auditors can follow it quickly.

Costs and risks:
- The firewall and private DNS add run cost and need an owner (risks R-03 and R-05).
- Every data service needs a private endpoint and DNS link, which slows the first build and is the most likely source of "it can't connect" incidents.
- Strict deny policies can block legitimate deployments, so we need an exception process with an expiry date (risk R-08).
- Fabric is SaaS and is not placed inside our VNets. Its isolation depends on tenant and workspace-level private link and capacity settings. Confirm in the current Microsoft documentation that these meet NFR-11 before we commit.

## Revisit triggers
- More than two regions or many branch connections, where Virtual WAN becomes more attractive.
- Firewall cost becomes a material share of the run budget.
- A required service does not support private endpoints in the target region.

## Azure vs GCP note
GCP uses an organisation, folders and projects for the equivalent hierarchy, VPC networks with Shared VPC or hub-style designs, and VPC Service Controls for an API-level exfiltration perimeter. Organisation policy constraints (for example resource location restriction) play the role of Azure Policy.
