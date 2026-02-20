---
categories:
  - "[[Concept Clusters]]"
cluster: "Replication Strategies"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Replication improves reliability by representing one logical object with multiple physical replicas. It involves replication lag and tradeoffs between synchronous (foreground) and asynchronous (background) updates.

## Cross-Reference Notes

### Agreements

- Replication increases availability and read capacity but introduces lag and divergence risk.
- Consistency, latency, and write availability must be traded explicitly.
- Log-centric replication is a common foundation.

### Tensions and Disagreements

- [[Think Distributed System]] presents structural replication models; [[DDIA]] focuses more on operational conflict and topology tradeoffs.
- [[Database Internals]] shows physical vs logical replication constraints that can limit architectural intent.

### Synthesis

- Select replication topology per workload and recovery objective, and verify that engine replication mode supports that contract.

## Thoughts and Contemplation

- 


