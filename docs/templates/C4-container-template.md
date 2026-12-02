# C4 Level 2: Container diagram

```mermaid
flowchart LR
  subgraph Sources
    s1["Source system"]
  end
  subgraph Platform
    ing["Ingestion"]
    bronze["Bronze"]
    silver["Silver"]
    gold["Gold"]
    gov["Governance"]
  end
  subgraph Consumers
    bi["BI"]
    ds["Data science"]
  end
  s1 --> ing --> bronze --> silver --> gold
  gold --> bi
  gold --> ds
  gov -. lineage and policy .-> Platform
```

## Notes
- Technology choice per container and the ADR that justifies it.
- Trust boundaries and network paths.
