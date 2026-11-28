# In-Memory Banking Ledger

**Programme:** 12-week Engineering Learning Programme  
**Phase:** 1 — Independent Coding Fluency  
**Language:** Go  
**Scope:** In-memory core banking logic; no persistence or concurrency

## 1. Problem statement

Build an in-memory banking ledger that manages multiple bank accounts and records transactions performed against them.

The system must support creating accounts, depositing and withdrawing funds, transferring money between accounts, retrieving account balances, and viewing transaction history.

The implementation must maintain consistent account balances and transaction records, including when operations fail.

This exercise covers core banking logic only. It does not require a database, HTTP API, authentication, or concurrency.

## 2. Functional requirements

### Level 1 — Account management

Implement account creation and retrieval.

**Create account**
- Each account must have a unique account ID.
- Each account starts with an initial balance of zero.
- Creating an account with an ID that already exists must fail.
- An empty or whitespace-only account ID must be rejected.

**Retrieve account**
- Retrieve an account's current balance using its account ID.
- Retrieving a nonexistent account must return an appropriate error.

### Level 2 — Deposits and withdrawals

**Deposit**
- Accept an account ID and an amount.
- The amount must be greater than zero.
- The account must exist.
- A successful deposit increases the account balance by the deposited amount.
- A successful deposit must be recorded in the transaction history.

**Withdraw**
- Accept an account ID and an amount.
- The amount must be greater than zero.
- The account must exist.
- The account must have sufficient funds.
- A successful withdrawal decreases the account balance.
- A successful withdrawal must be recorded in the transaction history.

Failed operations must not modify the account balance or transaction history.

### Level 3 — Money transfers

Implement transfers between two accounts.

A transfer accepts:
- Source account ID.
- Destination account ID.
- Transfer amount.

Requirements:
- Both accounts must exist.
- The amount must be greater than zero.
- The source account must have sufficient funds.
- Source and destination accounts must be different.
- The source account must be debited.
- The destination account must be credited.
- Both account histories must reflect the transfer.

**Atomicity requirement:** Either both balance changes and both transaction records happen, or none of them do.

### Level 4 — Transaction history

Implement transaction-history retrieval for an account.

Each transaction should contain:
- A unique transaction ID.
- Transaction type.
- Amount.
- Account involved.
- A reference to the other account, when applicable.
- A timestamp.

Transaction types:
- `DEPOSIT`
- `WITHDRAWAL`
- `TRANSFER_IN`
- `TRANSFER_OUT`

Requirements:
- Transactions must be returned in chronological order.
- A transfer must appear in both accounts' histories with the appropriate transaction type.
- Retrieving history for a nonexistent account must return an error.
- An account with no transactions should return an empty history.
- Returning transaction history must not allow callers to modify the ledger's internal records.

## 3. Business rules and edge cases

| Scenario | Expected behaviour |
|---|---|
| Deposit zero | Reject |
| Deposit negative amount | Reject |
| Withdraw zero | Reject |
| Withdraw negative amount | Reject |
| Withdraw more than balance | Reject |
| Transfer to same account | Reject |
| Transfer from nonexistent account | Reject |
| Transfer to nonexistent account | Reject |
| Duplicate account creation | Reject |
| Empty account ID | Reject |
| Retrieve nonexistent account | Return error |
| Transfer with insufficient funds | Reject without partial changes |
| Amount causes integer overflow | Reject without modifying state |

Also consider invalid transaction-history requests and transaction ID generation.

## 4. Technical constraints

- Use Go and the standard library only.
- Store all data in memory.
- Do not use a database or external persistence.
- Do not use goroutines or introduce concurrency in this exercise.
- Use appropriate Go types and error handling.
- Keep account management and transaction logic reasonably separated.
- Do not expose internal maps or mutable slices directly.

**Money representation:** Use integer minor units (for example, paise rather than rupees). Avoid floating-point arithmetic for financial values.

## 5. Required operations

The following operations must be available through your public API. You are responsible for choosing the final API shape and any additional types or methods.

```go
CreateAccount(accountID string) error

GetBalance(accountID string) (int64, error)

Deposit(accountID string, amount int64) error

Withdraw(accountID string, amount int64) error

Transfer(fromAccountID string, toAccountID string, amount int64) error

GetTransactionHistory(accountID string) ([]Transaction, error)
```

## 6. Design decisions to make

These are conceptual entities, not prescribed Go structs:

- **Account:** account ID and current balance.
- **Transaction:** transaction ID, type, amount, timestamp, and account references.
- **Ledger:** collection of accounts and transaction records.

Decide and be prepared to explain:
- Whether transactions are stored globally, per account, or both.
- How account IDs and transaction IDs are generated.
- Whether transaction types are strings or custom types.
- How invariants are enforced.
- How callers are prevented from mutating internal state.
- How a transfer is made atomic within this single-process, non-concurrent implementation.

Do not assume the suggested API or data model is the only valid design.

## 7. Testing requirements

Write tests covering:

1. Account creation and duplicate creation.
2. Deposits and withdrawals.
3. Insufficient funds.
4. Transfers between accounts.
5. Failed transfers leaving both accounts unchanged.
6. Transaction-history correctness and ordering.
7. Empty transaction history.
8. Invalid account IDs and amounts.
9. Integer overflow.
10. Defensive copying of returned transaction history.

Run the test suite with:

```bash
go test ./...
```

## 8. Definition of done

The exercise is complete when:
- All four levels work.
- All business rules are enforced.
- Failed operations leave state unchanged.
- Transfers preserve the total balance across the two accounts.
- Transaction histories are accurate.
- Tests pass.
- The public API is understandable and idiomatic Go.

## 9. Suggested working sequence

Do not start implementation immediately.

1. Define the data model.
2. Decide how the ledger stores accounts and transactions.
3. Define the public API and error-handling strategy.
4. Identify the invariants that must always hold.
5. Write down the edge cases you intend to test.
6. Review the design before implementation.

Optimise for correctness, clarity, and maintainability—not cleverness.

## 10. Review checklist

- [ ] Data model proposed
- [ ] Account and transaction storage strategy explained
- [ ] Public API proposed
- [ ] Error-handling strategy explained
- [ ] Core invariants identified
- [ ] Edge cases listed
- [ ] Design reviewed
- [ ] Core operations implemented
- [ ] Tests written and passing
- [ ] Final code review completed
