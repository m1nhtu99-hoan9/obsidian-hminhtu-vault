---
categories:
  - "[[Concept Clusters]]"
cluster: "Message Delivery and Processing"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

While exactly-once delivery is impossible during failures, systems aim for exactly-once semantics. This is achieved through at-least-once delivery combined with idempotent processing steps.

## Cross-Reference Notes

### Agreements

- Exactly-once delivery is not realistic under arbitrary failures.
- Exactly-once semantics requires idempotent processing and deduplication.
- Durable logs and replayable offsets are fundamental.

### Tensions and Disagreements

- [[Think Distributed System]] provides a clean semantic formula; [[DDIA]] adds more end-to-end pipeline caveats.
- [[Database Internals]] helps with durability, but message semantics still depend on application boundaries.

### Synthesis

- Assume at-least-once transport and enforce business correctness with idempotent handlers and durable dedupe keys.

## Thoughts and Contemplation

- 


