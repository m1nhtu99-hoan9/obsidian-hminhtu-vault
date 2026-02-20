---
categories:
  - "[[Concept Clusters]]"
cluster: "Distributed Systems Thinking"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: read
created: 2026-02-20
---

## Context

A distributed system is a set of concurrent components communicating over a network. The core challenge is thinking globally while acting locally. Guarantees are measured in terms of correctness (safety and liveness) and fitness (scalability and reliability).

## Cross-Reference Notes

### Agreements

- All three treat partial failure and uncertainty as the default, not an edge case.
- Each source depends on clear boundaries and abstractions to keep systems understandable.
- Correctness depends on explicit invariants and durable state, not only clean APIs.

### Tensions and Disagreements

- [[Think Distributed System]] prioritises formal reasoning (safety/liveness), while [[DDIA]] is more operational and product-facing.
- [[Database Internals]] is mostly single-engine focused, so distributed coordination concerns are less central than in the other two.

### Synthesis

- Use the mental-model rigor from [[Think Distributed System]], the system-level tradeoff lens from [[DDIA]], and the storage realism from [[Database Internals]] to evaluate design choices end to end.

## Thoughts and Contemplation

- 


