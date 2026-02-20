---
categories:
  - "[[Concept Clusters]]"
cluster: "Failure Tolerance and Resilience"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Failure handling involves detection (to ensure safety) and mitigation (to ensure liveness). Failures are classified spatially (application vs. platform) and temporally (transient, intermittent, permanent).

## Cross-Reference Notes

### Agreements

- Failures are guaranteed in production and must be first-class in design.
- Recovery behavior must be explicit and testable, not implicit.
- Idempotency, retries, and timeouts are core resilience tools.

### Tensions and Disagreements

- [[Think Distributed System]] gives a clear taxonomy; [[DDIA]] focuses more on service-level failure behavior.
- [[Database Internals]] emphasizes crash recovery guarantees at the engine layer, which do not automatically solve application-level failures.

### Synthesis

- Build layered resilience: storage recovery semantics plus application retry/backoff/compensation policies.

## Thoughts and Contemplation

- 


