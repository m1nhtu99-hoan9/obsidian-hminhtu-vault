---
categories:
  - "[[Concept Clusters]]"
cluster: "Cloud Services and System Architecture"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Cloud computing replaces static topologies with elasticity. Services are viewed as contracts between a component and the rest of the system, focusing on logical interactions rather than physical identities.

## Cross-Reference Notes

### Agreements

- Service boundaries are contract boundaries, not just deployment units.
- Elasticity changes capacity management, not correctness requirements.
- Operational feedback (metrics, logs, tracing) is integral to architecture quality.

### Tensions and Disagreements

- [[Think Distributed System]] emphasizes contract-centric system shape.
- [[DDIA]] more strongly warns about coordination and data-consistency cost across service boundaries.
- [[Database Internals]] stresses that managed services still inherit engine-specific limits and behavior.

### Synthesis

- Define ownership and failure semantics first, then choose cloud primitives and service splits that preserve those guarantees.

## Thoughts and Contemplation

- 


