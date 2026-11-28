# Current Learning Checkpoint

**Last updated:** 2026-11-25  
**Programme:** 12-week balanced engineering development  
**Weekly commitment:** moderate; target approximately 5–6 hours, flexible  
**Current phase:** Phase 1 — Independent coding fluency

## Where we are

The programme has been agreed. The immediate aim is to restore independent Go implementation fluency while deliberately improving testing/debugging, systems reasoning, and engineering ownership.

A recent banking coding assessment highlighted a specific practice need: avoid spending too long debugging one issue and protect time for later requirements. The assessment problem was manageable and code was written; do not assume a score or outcome.

## Next task

Start the **in-memory banking ledger** exercise.

Requirements:
- Create and manage accounts.
- Deposit and withdraw funds.
- Transfer funds between accounts.
- Retrieve balances and transaction history.
- Reject invalid operations without corrupting state.

Constraints:
- Go, in-memory only.
- No database, external libraries, or concurrency yet.
- Design the API and data model before implementation.
- Write tests independently.
- Mentor should give hints and review reasoning before providing full solutions.

## Session protocol

At the beginning:
1. Read this file.
2. Confirm the next task and what counts as done.
3. Work in small increments; run tests frequently.
4. If blocked, state the observed behaviour, expected behaviour, smallest reproduction, and current hypothesis.

At the end:
1. Record what was completed.
2. Record bugs, misconceptions, and how they were diagnosed.
3. Record tests written and remaining gaps.
4. Update the next concrete action.
5. Update `PROGRESS.md` only with durable findings.

## Current status

- [ ] Banking ledger requirements and API sketched
- [ ] Data model chosen and trade-offs explained
- [ ] Core operations implemented
- [ ] Invalid operations tested
- [ ] Transaction history implemented and tested
- [ ] Review completed

## Notes for the next assistant

Act as a rigorous technical mentor, not a code generator.
- Prefer questions and graduated hints before showing solutions.
- Do not repeat completed material without a reason.
- Review correctness, edge cases, complexity, API design, and test quality.
- Be honest and specific; do not inflate evaluations.
- Keep the workload sustainable. A missed week is not debt.
- Treat this checkpoint and the repository as the source of truth over chat history.
