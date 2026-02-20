---
categories:
  - "[[Concept Clusters]]"
cluster: "System Models, Order, and Time"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

System models are sets of assumptions about component and network timing. The happened-before relationship (Lamport) is crucial for capturing causality. Logical clocks are used to establish order across components, while physical clocks suffer from skew and drift.

## Cross-Reference Notes

### Agreements

- Wall-clock time is not a safe source of truth for distributed correctness.
- Ordering must be modeled explicitly through logical or versioned mechanisms.
- Practical systems live in partial synchrony, so time assumptions must be conservative.

### Tensions and Disagreements

- [[Think Distributed System]] presents timing models more formally; [[DDIA]] spends more time on practical clock pathologies.
- [[Database Internals]] often relies on local commit order, so distributed causality is less explicit than in the other two.

### Synthesis

- Treat wall clock as metadata and enforce correctness with log order, versions, and causal context.

## Thoughts and Contemplation

- 


