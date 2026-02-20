---
tags:
  - distributed-system
  - saga
  - consistency
categories:
  - "[[References]]"
reference_type: Book
author: []
cover:
genre: []
year:
rating:
topics:
  - distributed systems
  - software architecture
created: 2026-02-19
last: 2026-02-20
status: to-read # reading | read | abandoned | to-read
via:
plan: "[[Reading Plan Tech 2026]]"
---
![[NotebookLM-Think-Distributed-System-Mind-Map.png]]

## Reference Role

This note is one reference record for the book.
Cross-book synthesis belongs in concept-cluster notes.

## Concept Clusters

1. [[Distributed Systems Thinking]]
2. [[System Models, Order, and Time]]
3. [[Failure Tolerance]]
4. [[Message Delivery and Processing]]
5. [[Transactions]]
6. [[Distributed Transactions]]
7. [[Partitioning]]
8. [[Replication]]
9. [[Consistency Models]]
10. [[Raft and Consensus Algorithms]]
11. [[Durable Executions]]
12. [[Cloud Services and System Architecture]]

## Total Summary: The Distributed Systems Mindset

Inspired by the provided handwritten notes, this extensive summary uses a freestyle node-like structure to connect the book's core pillars.

#### **I. THE FOUNDATION: MENTAL MODELS**
*   **Target System vs. Internal Representation:** A good model is **Correct** (no falsehoods) and **Complete** (no relevant omissions).
*   **Systems Thinking:** Distributed systems are "Systems of Systems" (Holons).
*   **The Global Observer:** We must design for components that have only a **Local View** (Self + Network Channel) while aiming for **Global Correctness**.

#### **II. REASONING ABOUT TIME & ORDER (THE "BOARD GAME")**
*   **System Models (Rules):**
    *   **Synchronous:** Strong timing; failures = timeouts.
    *   **Asynchronous:** No timing; cannot distinguish delay from failure.
    *   **Partially Synchronous:** The reality; safe when async, live when sync.
*   **Order Relationship:** 
    *   $a \to b$ (Happened-before).
    *   **Causality** is the "Interesting Behavior".
    *   **Logical Clocks** (Lamport/Kafka Offsets) establish order where physical clocks (NTP/Wall-clock) fail due to skew/drift.

#### **III. FAILURE: THE INEVITABLE TRANSITION**
*   **Classification:**
    *   **Spatial:** Application-level (Sagas) vs. Platform-level (Raft/Durable Execution).
    *   **Temporal:** Transient (Retry) $\to$ Intermittent (Backoff) $\to$ Permanent (Repair).
*   **Tolerance Strategies:**
    *   **Masking:** Failure is transparent (the "Gold Standard").
    *   **Non-masking:** Liveness without safety (making mistakes but moving on).
    *   **Fail-safe:** Safety without liveness (stopping to prevent errors).

#### **IV. THE ABSTRACTION LADDER: TURNING "UGLY" INTO "BEAUTIFUL"**
*   **Transactions:** The "API" that turns failure-agnostic definitions into failure-tolerant executions.
*   **Message Processing:** 
    *   **Exactly-once Semantics** = At-least-once Delivery + **Idempotence** (the UUID/Key strategy).
*   **Durable Executions:** The evolution of transactions for long-running processes.
    *   **Log-based:** Replay the past.
    *   **State-based:** Restore the "Continuation" (State).

#### **V. SCALING & RELIABILITY MECHANICS**
*   **Partitioning (Scalability):** Horizontal (Sharding) or Vertical. **Consistent Hashing** ensures minimal relocation ($n/m$ items) during node changes.
*   **Replication (Reliability):** 
    *   **Mechanics:** Log-based vs. State-based replication.
    *   **Coordination:** Single-leader, Multi-leader, or Leaderless.
*   **Consensus (The Heart):** 
    *   **State Machine Replication:** Advance in lockstep.
    *   **Quorums:** $N = 2f + 1$ to tolerate $f$ failures.
    *   **Raft:** Terms act as **Fencing Tokens** to prevent split-brain.

#### **VI. THE CLOUD PERSPECTIVE**
*   **Elasticity:** Scalability and Reliability as **Emergent Properties** of acquiring resources on demand.
*   **Serverless:** Reactive resource acquisition (Acquire $\to$ Process).
*   **Service:** A **Contract** between the component and "The Rest of the System".

| TDS chapter theme                                                                                       | Read in [[DDIA]]                                                                                                                                                                                                | Read in [[Database Internals]]                                                                                                                                                                                             | Interconnections to hunt + required study output                                                                                                                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1) Correctness (safety/liveness) + “fitness” (scalability/reliability) [[Distributed Systems Thinking]] | Ch 1 “Reliable, Scalable and Maintainable Applications”; Ch 8 “The Trouble with Distributed Systems”                                                                                                            | Ch 1 “Introduction and Overview”; Ch 8 “Introduction and Overview” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                         | Connect “reliability” language to _mechanisms_: retries, timeouts, quorums vs. what storage engines can actually guarantee after crashes. Study output: write a 1-page SLO + invariant sheet for a toy KV-store (3 invariants, 2 liveness goals, 3 scalability knobs).                                |
| 2) Order, time, causality (Lamport, logical clocks, skew/drift) [[System Models, Order, and Time]]      | Ch 8 “The Trouble with Distributed Systems”; Ch 9 “Consistency and Consensus”                                                                                                                                   | Ch 11 “Replication and Consistency”; Ch 14 “Consensus” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                                     | Link happened-before to “what anomalies can happen” and why strong consistency needs coordination. Study output: draw 3 histories (causal, non-causal, linearizable) and annotate what metadata you’d need (logical time, term/index, vector clock).                                                  |
| 3) Failure tolerance: detection vs mitigation [[Failure Tolerance]]                                     | Ch 8 “The Trouble with Distributed Systems”                                                                                                                                                                     | Ch 9 “Failure Detection” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                                                                   | Compare failure detectors used in practice (timeouts, suspicion) to the semantics your system _pretends_ to offer. Study output: write a failure matrix: {crash, partition, slow node, clock jump} × {read, write, leader election, recovery} with expected behavior.                                 |
| 4) Delivery & processing: “exactly-once semantics” via idempotence [[Message Delivery and Processing]]  | Ch 8 “The Trouble with Distributed Systems”; Ch 7 “Transactions” (for retries + isolation interactions)                                                                                                         | Ch 5 “Transaction Processing and Recovery” (redo/undo, crash recovery); Ch 7 “Log-Structured Storage” (append/log mindset) [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​ | Tie “idempotent handler” to _durable dedup_: where does the idempotency key live and how is it recovered after crash? Study output: design an inbox/outbox table (fields + uniqueness) and explain which invariants rely on WAL vs application logic.                                                 |
| 5) Transactions (ACID as an execution abstraction) [[Transactions]]                                     | Ch 7 “Transactions”                                                                                                                                                                                             | Ch 5 “Transaction Processing and Recovery” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                                                 | Map “atomicity/isolation/durability” to internals: locks/MVCC choices, WAL, checkpoints, recovery rules. Study output: choose one isolation level and write: allowed anomalies + what internal mechanism prevents the disallowed ones.                                                                |
| 6) Distributed transactions + 2PC (blocking coordinator) [[Distributed Transactions]]                   | Ch 9 “Consistency and Consensus” (atomic commit / 2PC is discussed as part of consensus-related material) [raymondjones](https://raymondjones.dev/en/system-design-notes/chapter-9-consistency-and-consensus/)​ | Ch 13 “Distributed Transactions”; (and relate to Ch 14 “Consensus”) [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                        | Connect 2PC’s promises to durable logs and to consensus as “replicated coordinator state.” Study output: write pseudocode for participant state transitions (INIT→PREPARED→COMMITTED/ABORTED) and list what must be fsynced at each step.                                                             |
| 7) Partitioning (sharding), consistent hashing [[Partitioning]]                                         | Ch 6 “Partitioning”                                                                                                                                                                                             | Ch 11 “Replication and Consistency” (to reason about per-shard replication); Ch 10 “Leader Election” (per-shard leaders) [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​   | Explore “global vs local”: a partitioned system multiplies coordination points (per shard) and creates cross-shard operations as the hard part. Study output: design a partition key strategy for 3 workloads (time-series, social graph, multi-tenant SaaS) and predict hotspots + rebalancing pain. |
| 8) Replication (sync/async, lag, failover) [[Replication]]                                              | Ch 5 “Replication”                                                                                                                                                                                              | Ch 11 “Replication and Consistency”; Ch 10 “Leader Election” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                               | Tie “replication lag” to internal commit points: what is acknowledged, what is durable, what is applied. Study output: define “commit” in three layers (client-visible, leader durable, follower durable) and show how each affects read-your-writes.                                                 |
| 9) Consistency models (linearisability vs eventual, convergence)  [[Consistency Models]]                | Ch 9 “Consistency and Consensus”                                                                                                                                                                                | Ch 11 “Replication and Consistency”; Ch 12 “Anti-Entropy and Dissemination” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                | Connect eventual consistency to repair mechanisms (anti-entropy) and to conflict resolution. Study output: pick one datatype (counter, set, register) and write a conflict-resolution rule; then state which invariants it cannot preserve.                                                           |
| 10) Consensus (Raft-style SMR, replicated log) [[Raft and Consensus Algorithms]]                        | Ch 9 “Consistency and Consensus”                                                                                                                                                                                | Ch 14 “Consensus”; Ch 10 “Leader Election” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                                                 | Bridge the distributed log to storage internals: the log is both a replication mechanism and a durability mechanism. Study output: explain the mapping between “log index/term” and “WAL LSN + state machine snapshot,” even if the systems name them differently.                                    |
| 11) Durable executions (continuations/logs; failure-agnostic) [[Durable Executions]]                    | DDIA Ch 3 “Storage and Retrieval”; Ch 7 “Transactions”                                                                                                                                                          | Ch 5 “Transaction Processing and Recovery”; Ch 7 “Log-Structured Storage” [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​                                                  | Connect “durable execution” to: WAL, snapshots, and replay determinism (same inputs → same state). Study output: design a minimal workflow engine state model (commands/events, dedup keys, timers) and state its crash-recovery algorithm.                                                           |
| 12) Cloud/services as contracts (elasticity, identities) [[Cloud Services and System Architecture]]     | Ch 4 “Encoding and Evolution” (contracts/data evolution); also revisit Ch 1 (ops/maintainability)                                                                                                               | Ch 8 “Introduction and Overview” (distributed concerns); optionally revisit Ch 11 for consistency at service boundaries [notes.stonecharioteer](https://notes.stonecharioteer.com/books/database-internals/index.html)​    | Make the “contract” concrete: schemas, versioning, idempotency, and SLAs become the real interface. Study output: write a backwards-compatible event schema evolution plan (v1→v2) and list which consumers break under at-least-once delivery.                                                       |
