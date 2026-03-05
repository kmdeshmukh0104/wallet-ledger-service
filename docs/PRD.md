# Product Requirements Document: Wallet & Ledger Service

**Version:** 1.0
**Date:** March 2, 2026
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

The Wallet & Ledger Service is a simplified fintech-style ledger system that provides core wallet management capabilities including wallet creation, credit/debit operations, balance enforcement, transaction history, and idempotent processing. The system is designed as a backend learning project that emphasizes correctness, concurrency safety, and financial data integrity.

### 1.2 Background

Financial systems demand the highest standards of data correctness. A single bug in balance calculation or a missed race condition can result in real monetary loss. This project serves as a hands-on exploration of these challenges using Java/Spring Boot, with a strong emphasis on testing — particularly concurrency and idempotency testing.

### 1.3 Target Audience

- Backend engineers learning fintech fundamentals
- QA/test engineers transitioning into backend development
- Developers seeking to understand transactional integrity and database locking strategies

---

## 2. Goals & Learning Objectives

### 2.1 Product Goals

| Goal | Success Criteria |
|------|-----------------|
| Reliable wallet operations | No negative balances, no lost credits/debits under concurrent load |
| Idempotent API | Duplicate requests produce the same result without double-processing |
| Complete audit trail | Every balance change is traceable via transaction history |
| Production-grade correctness | All edge cases covered by automated tests |

### 2.2 Learning Goals

- **Transactions as invariants** — Understand that a wallet balance is a derived value that must always equal the sum of its transactions. The balance is never updated independently; it is a consequence of recorded transactions.
- **Think like a backend engineer handling money** — Never use `float` or `double`. Always use `BigDecimal`. Treat every write as potentially concurrent. Assume failure at every step.
- **Why ORMs are dangerous if misunderstood** — Learn how JPA/Hibernate dirty checking, lazy loading, and flush timing can silently break transactional guarantees if not understood deeply.

---

## 3. Functional Requirements

### 3.1 Wallet Management

#### FR-1: Create Wallet

| Field | Detail |
|-------|--------|
| **Description** | A user can create a new wallet with an initial balance of zero. |
| **Endpoint** | `POST /api/wallets` |
| **Request Body** | `{ "ownerName": "string", "currency": "string" }` |
| **Response** | `201 Created` with wallet ID, owner name, currency, balance (0.00), and creation timestamp. |
| **Rules** | - `ownerName` is required, non-blank. |
|  | - `currency` must be a valid ISO 4217 code (e.g., USD, EUR, INR). |
|  | - Each wallet gets a system-generated UUID. |
| **Error Cases** | `400 Bad Request` — missing or invalid fields. |

#### FR-2: Get Wallet

| Field | Detail |
|-------|--------|
| **Description** | Retrieve current wallet details including balance. |
| **Endpoint** | `GET /api/wallets/{walletId}` |
| **Response** | `200 OK` with wallet ID, owner name, currency, current balance, creation timestamp, last updated timestamp. |
| **Error Cases** | `404 Not Found` — wallet does not exist. |

---

### 3.2 Wallet Transactions

#### FR-3: Credit Wallet

| Field | Detail |
|-------|--------|
| **Description** | Add funds to a wallet. |
| **Endpoint** | `POST /api/wallets/{walletId}/credit` |
| **Request Body** | `{ "amount": "decimal", "idempotencyKey": "string", "description": "string" }` |
| **Response** | `200 OK` with transaction ID, wallet ID, type (CREDIT), amount, balance after transaction, timestamp. |
| **Rules** | - `amount` must be positive and greater than zero. |
|  | - `amount` must have at most 2 decimal places. |
|  | - `idempotencyKey` is required (UUID format recommended). |
|  | - If a request with the same `idempotencyKey` is received again, return the original response without re-processing. |
| **Error Cases** | `400 Bad Request` — invalid amount or missing fields. |
|  | `404 Not Found` — wallet does not exist. |
|  | `409 Conflict` — idempotency key reused with different parameters. |

#### FR-4: Debit Wallet

| Field | Detail |
|-------|--------|
| **Description** | Withdraw funds from a wallet. |
| **Endpoint** | `POST /api/wallets/{walletId}/debit` |
| **Request Body** | `{ "amount": "decimal", "idempotencyKey": "string", "description": "string" }` |
| **Response** | `200 OK` with transaction ID, wallet ID, type (DEBIT), amount, balance after transaction, timestamp. |
| **Rules** | - `amount` must be positive and greater than zero. |
|  | - `amount` must have at most 2 decimal places. |
|  | - Wallet balance after debit must be >= 0. If not, reject the transaction. |
|  | - `idempotencyKey` is required. Same idempotency rules as credit. |
| **Error Cases** | `400 Bad Request` — invalid amount or missing fields. |
|  | `404 Not Found` — wallet does not exist. |
|  | `409 Conflict` — idempotency key reused with different parameters. |
|  | `422 Unprocessable Entity` — insufficient balance. |

#### FR-5: Prevent Negative Balance

| Field | Detail |
|-------|--------|
| **Description** | The system must never allow a wallet balance to go below zero. |
| **Implementation** | Enforced at **both** layers: |
|  | 1. **Application layer** — Check balance before debit within a transaction boundary. |
|  | 2. **Database layer** — `CHECK` constraint on the balance column: `balance >= 0`. |
| **Rationale** | Application checks alone are insufficient under concurrent load. The database constraint is the final safety net. If the application check passes but a concurrent transaction has already reduced the balance, the database constraint will cause the transaction to fail and roll back. |

---

### 3.3 Transaction History

#### FR-6: Get Transaction History

| Field | Detail |
|-------|--------|
| **Description** | Retrieve paginated transaction history for a wallet. |
| **Endpoint** | `GET /api/wallets/{walletId}/transactions` |
| **Query Params** | `page` (default: 0), `size` (default: 20), `sort` (default: `createdAt,desc`) |
| **Response** | `200 OK` with paginated list of transactions. Each transaction includes: transaction ID, type (CREDIT/DEBIT), amount, balance after transaction, description, idempotency key, timestamp. |
| **Error Cases** | `404 Not Found` — wallet does not exist. |

#### FR-7: Get Single Transaction

| Field | Detail |
|-------|--------|
| **Description** | Retrieve details of a specific transaction. |
| **Endpoint** | `GET /api/wallets/{walletId}/transactions/{transactionId}` |
| **Response** | `200 OK` with full transaction details. |
| **Error Cases** | `404 Not Found` — wallet or transaction does not exist. |

---

### 3.4 Idempotency

#### FR-8: Idempotent Operations

| Field | Detail |
|-------|--------|
| **Description** | All mutating wallet operations (credit, debit) must be idempotent. |
| **Mechanism** | Client provides an `idempotencyKey` with each request. The server stores a mapping of `idempotencyKey -> response`. |
| **Behavior** | - First request: process normally, store result keyed by idempotency key. |
|  | - Duplicate request (same key, same params): return stored result, do **not** re-process. |
|  | - Conflicting request (same key, different params): return `409 Conflict`. |
| **Storage** | Idempotency keys stored in a dedicated `idempotency_keys` table with a TTL (e.g., 24 hours). |
| **Concurrency** | If two identical requests arrive simultaneously, only one should process. Use a unique database constraint on `idempotency_key` to prevent race conditions. |

---

## 4. Non-Functional Requirements

### NFR-1: Data Integrity

- All monetary values stored as `BigDecimal` in Java and `DECIMAL(19,2)` in the database.
- **Never** use `float` or `double` for monetary calculations.
- All balance mutations occur within ACID transactions.

### NFR-2: Concurrency Safety

- Debit operations must acquire a pessimistic lock (`SELECT ... FOR UPDATE`) on the wallet row before checking/updating the balance.
- The system must handle concurrent credit and debit operations without data corruption.

### NFR-3: Performance

- Wallet lookup: < 50ms (p95).
- Credit/debit operation: < 200ms (p95) under normal load.
- Transaction history query: < 100ms (p95) for default page size.

### NFR-4: Observability

- Log every transaction with wallet ID, type, amount, and result (success/failure/reason).
- Include correlation IDs in logs for request tracing.

---

## 5. Technical Design

### 5.1 Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Java 17+ |
| Framework | Spring Boot 3.x |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Build Tool | Maven or Gradle |
| Testing | JUnit 5, Mockito, Testcontainers |
| API Docs | SpringDoc OpenAPI (Swagger) |

### 5.2 Data Model

#### `wallets` Table

```sql
CREATE TABLE wallets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_name      VARCHAR(255) NOT NULL,
    currency        VARCHAR(3) NOT NULL,
    balance         DECIMAL(19, 2) NOT NULL DEFAULT 0.00,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    version         BIGINT NOT NULL DEFAULT 0,
    CONSTRAINT chk_balance_non_negative CHECK (balance >= 0)
);
```

#### `transactions` Table

```sql
CREATE TABLE transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id       UUID NOT NULL REFERENCES wallets(id),
    type            VARCHAR(10) NOT NULL CHECK (type IN ('CREDIT', 'DEBIT')),
    amount          DECIMAL(19, 2) NOT NULL CHECK (amount > 0),
    balance_after   DECIMAL(19, 2) NOT NULL,
    description     VARCHAR(500),
    idempotency_key VARCHAR(255) NOT NULL,
    created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_idempotency_key UNIQUE (idempotency_key)
);

CREATE INDEX idx_transactions_wallet_id ON transactions(wallet_id);
CREATE INDEX idx_transactions_created_at ON transactions(wallet_id, created_at DESC);
```

### 5.3 Key Technical Decisions

#### 5.3.1 Pessimistic vs Optimistic Locking

| Strategy | When to Use | Trade-off |
|----------|-------------|-----------|
| **Pessimistic locking** (`SELECT FOR UPDATE`) | Debit operations where balance check is critical | Higher contention, guaranteed correctness |
| **Optimistic locking** (`@Version` column) | Low-contention updates, read-heavy workloads | Lower contention, requires retry logic on conflict |

**Decision:** Use **pessimistic locking** for debit operations (correctness is non-negotiable for money). Use **optimistic locking** (`@Version`) as an additional safety net on the wallet entity.

#### 5.3.2 @Transactional Boundaries

```
Controller (no @Transactional)
    -> Service (@Transactional with appropriate isolation)
        -> Repository (JPA queries)
```

- `@Transactional` lives at the **service layer**, never at the controller or repository layer.
- Isolation level: `READ_COMMITTED` (PostgreSQL default) for most operations.
- For debit operations: pessimistic lock within `READ_COMMITTED` is sufficient because `SELECT FOR UPDATE` serializes access to the locked row.

#### 5.3.3 ORM Pitfalls to Address

| Pitfall | Risk | Mitigation |
|---------|------|------------|
| Dirty checking with stale entity | Silent overwrite of concurrent changes | Use `@Version` for optimistic locking |
| Lazy loading outside transaction | `LazyInitializationException` | Use DTOs at service boundary, fetch eagerly when needed |
| Auto-flush before queries | Unexpected writes mid-transaction | Understand Hibernate flush modes; use `COMMIT` flush mode where appropriate |
| N+1 queries on transaction history | Performance degradation | Use `@EntityGraph` or explicit `JOIN FETCH` |

---

## 6. API Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/wallets` | Create a new wallet |
| `GET` | `/api/wallets/{walletId}` | Get wallet details |
| `POST` | `/api/wallets/{walletId}/credit` | Credit funds to wallet |
| `POST` | `/api/wallets/{walletId}/debit` | Debit funds from wallet |
| `GET` | `/api/wallets/{walletId}/transactions` | Get transaction history (paginated) |
| `GET` | `/api/wallets/{walletId}/transactions/{txnId}` | Get single transaction |

---

## 7. Error Response Format

All errors follow a consistent structure:

```json
{
  "timestamp": "2026-03-02T10:30:00Z",
  "status": 422,
  "error": "Unprocessable Entity",
  "code": "INSUFFICIENT_BALANCE",
  "message": "Wallet does not have sufficient balance for this debit.",
  "walletId": "a1b2c3d4-...",
  "requestedAmount": "150.00",
  "currentBalance": "100.00"
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `WALLET_NOT_FOUND` | 404 | Wallet ID does not exist |
| `INVALID_AMOUNT` | 400 | Amount is zero, negative, or has more than 2 decimal places |
| `INSUFFICIENT_BALANCE` | 422 | Debit would result in negative balance |
| `DUPLICATE_IDEMPOTENCY_KEY` | 409 | Idempotency key reused with different parameters |
| `INVALID_CURRENCY` | 400 | Currency code is not a valid ISO 4217 code |
| `MISSING_IDEMPOTENCY_KEY` | 400 | Idempotency key not provided |

---

## 8. Testing Strategy

### 8.1 Unit Tests

| Area | What to Test |
|------|-------------|
| Service layer | Balance calculation logic, validation rules, error handling |
| Domain model | `BigDecimal` arithmetic correctness, entity invariants |
| Idempotency logic | Key matching, conflict detection |

### 8.2 Integration Tests (with Testcontainers + PostgreSQL)

| Area | What to Test |
|------|-------------|
| Repository layer | Queries return correct data, constraints enforced |
| Full API flow | Create wallet -> credit -> debit -> check history |
| Database constraints | `CHECK (balance >= 0)` rejects invalid states |
| Transaction rollback | Failed debit does not partially commit |

### 8.3 Concurrency Tests

These are the most critical tests for a financial system.

#### Test: Two Simultaneous Debits (Race Condition)

```
Setup:   Wallet has balance of $100
Action:  Thread A debits $80, Thread B debits $80 (simultaneously)
Expected: Exactly ONE debit succeeds, the other fails with INSUFFICIENT_BALANCE
Verify:  Final balance is $20 (not -$60)
```

#### Test: Concurrent Credit and Debit

```
Setup:   Wallet has balance of $50
Action:  Thread A credits $100, Thread B debits $50 (simultaneously)
Expected: Both succeed (in any order), final balance is $100
Verify:  Two transactions recorded, balance is consistent
```

#### Test: High-Volume Concurrent Credits

```
Setup:   Wallet has balance of $0
Action:  100 threads each credit $1 simultaneously
Expected: Final balance is exactly $100.00
Verify:  Exactly 100 transactions recorded
```

### 8.4 Idempotency Tests

#### Test: Duplicate Credit Request

```
Action:  Send credit request with idempotencyKey "abc-123" twice
Expected: Both responses are identical, balance increases only once
Verify:  Only one transaction recorded in history
```

#### Test: Conflicting Idempotency Key

```
Action:  Send credit of $50 with key "abc-123", then credit of $100 with same key
Expected: First succeeds, second returns 409 Conflict
Verify:  Balance reflects only the first credit
```

#### Test: Concurrent Duplicate Requests

```
Action:  Send the same credit request (same idempotencyKey) from two threads simultaneously
Expected: Exactly one processes, the other returns the cached result
Verify:  Only one transaction recorded
```

### 8.5 Rollback Verification Tests

#### Test: Debit Fails Mid-Transaction

```
Setup:   Wallet with $100 balance
Action:  Debit $80 but simulate a failure after balance check but before commit
Expected: Balance remains $100, no transaction recorded
Verify:  Full rollback — no partial state
```

#### Test: Database Constraint as Safety Net

```
Setup:   Bypass application-level balance check (test the DB constraint directly)
Action:  Attempt to set balance to -$10 via raw SQL within a transaction
Expected: Database rejects the update, transaction rolls back
Verify:  Balance unchanged
```

---

## 9. Implementation Phases

### Phase 1: Foundation

- [ ] Project setup (Spring Boot, PostgreSQL, Testcontainers)
- [ ] Database schema creation with Flyway migrations
- [ ] Wallet entity and repository
- [ ] Create wallet API endpoint
- [ ] Get wallet API endpoint
- [ ] Unit and integration tests for wallet creation

### Phase 2: Core Transactions

- [ ] Transaction entity and repository
- [ ] Credit wallet operation with `@Transactional`
- [ ] Debit wallet operation with pessimistic locking
- [ ] Negative balance prevention (application + DB constraint)
- [ ] Integration tests for credit/debit
- [ ] Concurrency tests (two simultaneous debits)

### Phase 3: Idempotency

- [ ] Idempotency key storage and lookup
- [ ] Idempotent credit and debit operations
- [ ] Conflict detection for reused keys
- [ ] Idempotency tests (duplicate, conflicting, concurrent)

### Phase 4: Transaction History & Polish

- [ ] Paginated transaction history endpoint
- [ ] Single transaction lookup endpoint
- [ ] Global error handling (`@ControllerAdvice`)
- [ ] API documentation (Swagger/OpenAPI)
- [ ] Rollback verification tests
- [ ] High-volume concurrency tests

---

## 10. Glossary

| Term | Definition |
|------|-----------|
| **ACID** | Atomicity, Consistency, Isolation, Durability — properties of database transactions |
| **Idempotency** | The property that performing an operation multiple times produces the same result as performing it once |
| **Pessimistic Locking** | Acquiring an exclusive lock on a database row to prevent concurrent modifications |
| **Optimistic Locking** | Using a version counter to detect concurrent modifications at commit time |
| **BigDecimal** | Java class for arbitrary-precision decimal numbers; the only safe type for monetary values |
| **Invariant** | A condition that must always be true (e.g., balance = sum of all transactions) |

---

## Appendix A: Why Not Float/Double?

```java
// This is why:
System.out.println(0.1 + 0.2);  // Output: 0.30000000000000004

// With BigDecimal:
BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal("0.2");
System.out.println(a.add(b));    // Output: 0.3
```

Floating-point arithmetic introduces rounding errors that accumulate over thousands of transactions. In a financial system, even a fraction of a cent error is unacceptable.

## Appendix B: The Double-Debit Race Condition

```
Timeline without locking:

Thread A: SELECT balance FROM wallets WHERE id = 1  -> balance = $100
Thread B: SELECT balance FROM wallets WHERE id = 1  -> balance = $100
Thread A: UPDATE wallets SET balance = 100 - 80 = $20 WHERE id = 1
Thread B: UPDATE wallets SET balance = 100 - 80 = $20 WHERE id = 1
                                                        ^ WRONG! Should be -$60 (rejected) or $20 (only one succeeds)

Timeline with SELECT FOR UPDATE:

Thread A: SELECT balance FROM wallets WHERE id = 1 FOR UPDATE  -> balance = $100 (row locked)
Thread B: SELECT balance FROM wallets WHERE id = 1 FOR UPDATE  -> BLOCKED (waiting for lock)
Thread A: UPDATE wallets SET balance = $20 WHERE id = 1 -> COMMIT -> lock released
Thread B: SELECT balance FROM wallets WHERE id = 1 FOR UPDATE  -> balance = $20 (now sees updated value)
Thread B: $20 - $80 = -$60 -> REJECTED (insufficient balance)
```
