# 12-Week Engineering Learning Roadmap

## Programme objective

Become a more complete infrastructure/backend engineer through independent implementation, disciplined testing and debugging, distributed-systems reasoning, and engineering ownership.

**Approach:** balanced  
**Weekly commitment:** moderate; target approximately 5–6 hours, with flexibility  
**Working style:** practical, mentor-led, hints before solutions, honest evaluation  
**Primary language:** Go

This is a guide, not a deadline. Extend a phase when the exit criteria are not met. Do not turn missed sessions into catch-up debt.

## Capability mix

- Coding fluency: 25%
- Testing and debugging: 20%
- Systems and distributed computing: 30%
- Engineering ownership: 25%

## Phase 1 — Independent coding fluency (Weeks 1–3)

### Focus
- Go maps, slices, structs, interfaces, pointers and methods
- Error handling and standard-library fluency
- `maps`, `slices`, `sort`, `sync`, `context`, `strconv`
- Table-driven tests, subtests and test fixtures
- Reading unfamiliar code

### Exercises
- In-memory banking ledger
- Rate limiter
- Concurrent worker pool
- Configuration parser

### Exit criteria
Independently implement a small stateful Go component, test meaningful edge cases, and explain complexity and design choices.

## Phase 2 — Reliable systems (Weeks 4–6)

### Focus
- Goroutines, channels, mutexes, atomics and race conditions
- Context cancellation and graceful shutdown
- Timeouts, retries, backoff and idempotency
- Queue semantics, bounded concurrency and backpressure
- Logging, metrics and basic profiling

### Project
Build a small job-processing service with a submission API, bounded queue, worker pool, and result/status tracking.

Introduce failures deliberately: worker crashes, duplicate submissions, full queues, timeouts, and shutdown during pending work.

### Exit criteria
Explain the concurrency model, demonstrate race-safe behaviour, and describe delivery guarantees and limitations.

## Phase 3 — Distributed systems and architecture (Weeks 7–9)

### Focus
- Consistency, availability and partitions
- Replication, leader election and failure detection
- Transactions, isolation and optimistic concurrency
- Caching, invalidation and thundering herds
- At-most-once, at-least-once and effectively-once processing
- Service discovery, load balancing and fault isolation

### Exercises
- Design a distributed rate limiter
- Design an idempotent payment workflow
- Diagnose a thundering-herd scenario
- Design a job service that survives process restarts
- Compare synchronous HTTP and asynchronous messaging

### Exit criteria
Defend an architecture, explain its consistency and reliability properties, and identify failure modes.

## Phase 4 — Engineering ownership (Weeks 10–12)

### Focus
- Architecture Decision Records (ADRs)
- API and interface design
- Operability, observability and SLOs
- Capacity planning and performance trade-offs
- Security and reliability defaults
- Technical debt, migrations and design communication

### Capstone direction
A narrowly scoped Go-based developer-platform capability. Potential longer-term direction: declarative configuration, CUE as an internal model, YAML as an input option, and pluggable CI/CD integrations. Start with one concrete user problem; do not attempt to build a broad platform immediately.

### Exit criteria
Deliver a working, documented project with tests, design decisions, operational considerations, and a clear explanation of the trade-offs.

## Weekly rhythm

Target approximately 5–6 hours, flexibly distributed:

- 1.5 hours independent Go coding
- 1 hour testing and debugging
- 1.5 hours systems concepts and design
- 1 hour project implementation
- 30 minutes review

A week can be lighter. Consistency matters more than hitting an exact number.

## Timed practice

Do one timed exercise approximately every two weeks.

1. Spend the first 5 minutes understanding requirements and starter code.
2. Identify minimum viable implementation for each level.
3. Run tests after small, meaningful changes.
4. If debugging stalls for 5–7 minutes, stop and reassess the hypothesis.
5. Protect time for later requirements; do not over-polish an early level.
6. Reserve the final few minutes for a regression pass.

Measure prioritisation and debugging discipline, not just completion.

## Evaluation rubric

Evaluate with evidence, not encouragement:

- Implementation: can the learner solve it without supplied code?
- Correctness: do tests cover meaningful failure cases?
- Debugging: can the learner isolate problems without tunnel vision?
- Systems thinking: can the learner reason about concurrency and failure?
- Architecture: can the learner justify trade-offs?
- Ownership: can the learner explain production behaviour?

A working implementation is not automatically a good implementation.
