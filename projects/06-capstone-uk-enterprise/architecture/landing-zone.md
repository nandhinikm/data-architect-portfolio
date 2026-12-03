# Landing zone: management groups and hub-spoke

## Management group and subscription hierarchy

```mermaid
flowchart TB
  root["Tenant root group"] --> nb["Northbridge"]
  nb --> plat["Platform"]
  nb --> lz["Landing zones"]
  nb --> sbx["Sandbox"]
  nb --> dec["Decommissioned"]
  plat --> ident["Identity subscription"]
  plat --> conn["Connectivity subscription<br/>hubs, firewall, private DNS"]
  plat --> mgmt["Management subscription<br/>Log Analytics, monitoring"]
  lz --> corp["Corp"]
  corp --> dpdev["Data platform dev"]
  corp --> dptest["Data platform test"]
  corp --> dpprod["Data platform prod"]
```

## Network topology

```mermaid
flowchart LR
  onprem["On-premises<br/>core banking, Teradata"] -- ExpressRoute or VPN --> hubS
  subgraph UKS["UK South (primary)"]
    hubS["Hub VNet<br/>Azure Firewall, DNS"]
    spokeP["Spoke: data platform prod<br/>private endpoints"]
    hubS --- spokeP
  end
  subgraph UKW["UK West (DR)"]
    hubW["Hub VNet<br/>Azure Firewall, DNS"]
    spokeD["Spoke: data platform DR<br/>private endpoints"]
    hubW --- spokeD
  end
  hubS -. VNet peering or replication paths .- hubW
```

## Policies assigned at management group level

Checked against Microsoft Learn and the Azure Policy GitHub repo on 2026-12-02. Names and effects change, so re-check in the portal (Policy > Definitions) before assigning.

| Intent | Built-in policy (display name) | Effects available | Maps to | Verified |
|---|---|---|---|---|
| Restrict regions | Allowed locations | Deny | NFR-05 | Yes |
| No public access to storage | Configure storage accounts to disable public network access | Modify, Disabled | NFR-11 | Yes |
| Audit or block storage open to public networks | Storage accounts should restrict network access | Audit, Deny, Disabled | NFR-11 | Yes (Audit confirmed; confirm Deny in portal) |
| Storage uses private endpoints | Storage accounts should use private link | Audit, Disabled (check) | NFR-11 | Name seen; confirm effects |
| No anonymous blob access | Configure your Storage account public access to be disallowed | Modify, Disabled | NFR-11 | Yes |
| No public access to Key Vault | Azure Key Vault should disable public network access | Audit (default), Deny, Disabled | NFR-11 | Yes |
| Key Vault deletion protection | Key Vaults should have soft delete enabled / purge protection enabled | Audit, Deny, Disabled | NFR-04 | Yes |
| Key Vault uses RBAC | Azure Key Vault should use RBAC permission model | Audit, Deny, Disabled | NFR-06 | Yes |
| Central logging, storage | Configure diagnostic settings for Storage Accounts to Log Analytics workspace | DeployIfNotExists, Disabled | NFR-10 | Yes |
| Central logging, Key Vault | Deploy - Configure diagnostic settings for Key Vaults to Log Analytics workspace | DeployIfNotExists, Disabled | NFR-10 | Yes |
| Required tags | Require a tag on resources (check exact name and variants) | Deny | NFR-08 | Not verified |

Findings from the check:
- There is no single policy that sends diagnostics for all resource types to Log Analytics. Logging is configured per service, so build a custom initiative that groups the per-service policies you use.
- Policies with Modify or DeployIfNotExists need a managed identity with the right role on the assignment.
- Several policies default to Audit. Start in Audit, review compliance, then switch to Deny to avoid breaking deployments.
- Some relevant policies are marked Preview. Prefer GA policies, and note any preview dependency as a risk.

## Status
Draft. Terraform for this lands on Day 5. Check availability of each service in UK West before build (risk R-01).
