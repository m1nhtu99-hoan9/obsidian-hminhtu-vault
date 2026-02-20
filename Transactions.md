---
categories:
  - "[[Concept Clusters]]"
cluster: "Transactions and ACID Tradeoffs"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Transactions are powerful abstractions that allow developers to write failure-agnostic code while the system ensures a failure-tolerant execution. They are defined by ACID properties, though the focus is on translating design-time programs into runtime transactions.

## Cross-Reference Notes

### Agreements

- Transactions are essential for protecting invariants under concurrency.
- Isolation and throughput are a tradeoff, not a free combination.
- Durability depends on write-ahead logging and recovery discipline.

### Tensions and Disagreements

- [[Think Distributed System]] frames transactions mainly as abstraction quality.
- [[DDIA]] emphasizes anomaly classes and distributed constraints.
- [[Database Internals]] is mechanism-heavy and less focused on product-level semantics.

### Synthesis

- Choose isolation based on invariant criticality, then verify cost against engine internals and workload shape.

## Thoughts and Contemplation

- 


