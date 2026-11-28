# Progress Log

This file records durable progress. Add dated entries after meaningful sessions; do not rewrite history to make progress look smoother than it was.

## Starting point — 2026-11-25

### Programme choices
- Primary objective: balanced development across coding, testing/debugging, systems, and engineering ownership.
- Weekly commitment: moderate; target around 5–6 hours, flexible.
- Preferred working style: practical exercises, hints before full solutions, independent implementation, direct and calibrated feedback.
- Language: Go.

### Recent assessment reflection
- Completed a progressive banking-system coding assessment.
- The problem itself felt manageable and code was written.
- Main difficulty: time management and debugging tunnel vision. Too much time went into debugging obvious issues, leaving roughly 10 minutes for the `topUsers` requirement in Level 2.
- Training implication: explicitly practise time allocation, hypothesis-driven debugging, and protecting time for later requirements.
- Do not infer an assessment score or outcome from this reflection.

### Existing Go practice
Previous practice included a parcel-tracking component using nested maps, CRUD-style operations, and tests. Useful concepts reviewed:
- Missing map keys return zero values; use the two-value lookup to distinguish absence from a legitimate zero.
- Reading and ranging over nil maps is safe; assigning to a nil map panics.
- Nested maps need their inner map initialised and stored in the outer map.
- Deleting the last inner entry may justify deleting the outer key.
- `maps.Equal` is useful for map comparisons; `maps.Clone` is shallow.
- Table-driven tests, subtests, `t.Errorf`, `t.Fatalf`, `go test ./...`, and `go test -race`.

### Current phase
Phase 1 — Independent coding fluency.

### Next exercise
Build an in-memory banking ledger in Go:
- Create and manage accounts.
- Deposit and withdraw funds.
- Transfer funds between accounts.
- Retrieve balances and transaction history.
- Reject invalid operations without corrupting state.

Constraints:
- In-memory only.
- No database, external libraries, or concurrency initially.
- Write tests independently.
- Ask for hints before requesting a full solution.

### Baseline not yet measured
Record evidence as it emerges; do not invent scores:
- Implementation:
- Correctness and test quality:
- Debugging:
- Systems reasoning:
- Architecture:
- Ownership and communication:
