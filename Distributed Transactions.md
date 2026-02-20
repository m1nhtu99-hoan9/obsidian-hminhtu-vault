---
categories:
  - "[[Concept Clusters]]"
cluster: "Distributed Transactions and Coordination"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Distributed transactions span multiple resource managers (RMs). The two-phase commit (2PC) protocol ensures atomic commitment but is blocking if the transaction coordinator fails.

## Cross-Reference Notes

### Agreements

- Atomic multi-node or multi-service commit is intrinsically complex.
- Coordinator failure and blocking behavior are central risks.
- Compensation is often needed in real workflows.

### Tensions and Disagreements

- [[Think Distributed System]] introduces 2PC as core coordination machinery.
- [[DDIA]] is more skeptical of broad 2PC usage and favors explicit workflow alternatives more often.
- [[Database Internals]] supports commit primitives but exposes their operational cost.

### Synthesis

- Use 2PC selectively for tightly coupled domains; default to saga-style workflows with explicit compensations.

## Thoughts and Contemplation

- 


