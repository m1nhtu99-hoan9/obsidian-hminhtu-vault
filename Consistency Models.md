---
categories:
  - "[[Concept Clusters]]"
cluster: "Consistency Models"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Consistency models act as predicates on system history, classifying them as valid or invalid. Linearizability provides a strong recency guarantee, while eventual consistency guarantees convergence over time.

## Cross-Reference Notes

### Agreements

- Consistency is a contract that must be stated explicitly.
- Stronger guarantees usually cost latency or availability.
- Client-observed behavior is what matters, not labels alone.

### Tensions and Disagreements

- [[Think Distributed System]] defines models formally as predicates over histories.
- [[DDIA]] expands user-facing models and practical implications.
- [[Database Internals]] maps behavior to isolation/visibility semantics that may not match distributed expectations directly.

### Synthesis

- Define guarantees in product language first, then map to protocol and engine settings that actually enforce them.

## Thoughts and Contemplation

- 


