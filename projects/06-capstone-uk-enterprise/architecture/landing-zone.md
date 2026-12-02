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
| Policy | Effect | Supports |
|---|---|---|
| Allowed locations: UK South, UK West | Deny | NFR-05 |
| Deny public network access on storage and Key Vault | Deny | NFR-11 |
| Require diagnostic settings to central Log Analytics | DeployIfNotExists | NFR-10 |
| Require cost-centre and owner tags | Deny or Modify | NFR-08 |

## Status
Draft. Terraform for this lands on Day 5. Check availability of each service in UK West before build (risk R-01).
