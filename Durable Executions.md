---
categories:
  - "[[Concept Clusters]]"
cluster: "Durable Executions and Workflows"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Durable execution is an abstraction that makes failures transparent. It allows for failure-agnostic definitions (unlike sagas, which are failure-aware) by saving execution state (continuations) or logs to resume after a crash.

## Cross-Reference Notes

### Agreements

- Long-running workflows need durable progress state.
- Replay and checkpointing are core continuation techniques.
- Idempotent step design is mandatory for safe retries.

### Tensions and Disagreements

- [[Think Distributed System]] pushes toward failure-transparent programming semantics.
- [[DDIA]] is more explicit about eventual consistency and explicit workflow compensation.
- [[Database Internals]] provides durable primitives but not workflow-level correctness rules.

### Synthesis

- Build deterministic workflows over durable logs/checkpoints and explicitly encode side-effect boundaries and compensations.

## Thoughts and Contemplation

- 


