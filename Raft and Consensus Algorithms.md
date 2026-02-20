---
categories:
  - "[[Concept Clusters]]"
cluster: "Raft and Consensus Algorithms"
references:
  - "[[Think Distributed System]]"
  - "[[DDIA]]"
  - "[[Database Internals]]"
status: to-read
created: 2026-02-20
---

## Context

Consensus allows redundant processes to act as one via state machine replication. The Raft protocol is a popular leader-based algorithm that manages replicated logs through leader election and log replication.

## Cross-Reference Notes

### Agreements

- Majority quorums are the foundation for fault-tolerant agreement.
- Leader epochs/terms are necessary to prevent split-brain writes.
- Replicated logs plus deterministic state machines provide safety.

### Tensions and Disagreements

- [[Think Distributed System]] presents Raft as a clean conceptual anchor.
- [[DDIA]] spends more on operational hazards (membership changes, unstable networks, recovery behavior).
- [[Database Internals]] often applies consensus to metadata/control paths rather than every data write path.

### Synthesis

- Apply consensus where global ordering is truly required, and avoid pushing it into paths that do not need strict agreement.

## Thoughts and Contemplation

- 


