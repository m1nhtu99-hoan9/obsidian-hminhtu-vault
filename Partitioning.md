---
categories:
  - "[[Concept Clusters]]"
cluster: "Partitioning and Sharding"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Partitioning overcomes the scalability limits of a single node by dividing logical objects into disjoint physical partitions. Consistent hashing is used to minimize data relocation when the number of nodes changes.

## Cross-Reference Notes

### Agreements

- Partitioning is required to scale beyond single-node limits.
- Hotspots and rebalancing are inevitable and must be planned for.
- Partition-key choice dominates system behavior.

### Tensions and Disagreements

- [[Think Distributed System]] highlights consistent hashing simplicity; [[DDIA]] more explicitly compares hash vs range tradeoffs.
- [[Database Internals]] emphasizes physical costs (index fanout, compaction, split/merge), often under-modeled at architecture level.

### Synthesis

- Pick partition strategy from access patterns first, then validate against engine-level movement and maintenance cost.

## Thoughts and Contemplation

- 


