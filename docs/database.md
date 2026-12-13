# Preliminary logical model

The customer-facing account maps to a financial account. Cash and revenue accounts can exist without customer owners. A payment can produce separate capture and refund journals.

```mermaid
erDiagram
    USER o|--o{ ACCOUNT : owns
    ACCOUNT ||--o{ ENTRY : records
    OPERATION ||--o{ JOURNAL : produces
    JOURNAL ||--|{ ENTRY : groups
    ACCOUNT ||--o{ HOLD : reserves
    PAYMENT ||--o{ HOLD : requests
    PAYMENT ||--o{ OPERATION : triggers
    ACCOUNT {
        bigint id PK
        bigint owner_id FK
        string kind
        string currency
    }
    ENTRY {
        bigint id PK
        bigint journal_id FK
        bigint account_id FK
        string direction
        bigint amount_paise
    }
```

Phase 2 must specify how to enforce at least two lines and equal sums across rows at posting time. A row-level amount check alone cannot enforce journal totals. Define immutable posting permissions, reversal links and a unique retry key scoped to caller and operation with a request fingerprint.

Plan statement pagination by account, posting time and deterministic entry ID. Validate indexes against query plans. Compare stored balances with sums from posted entries in one consistent snapshot. Flag discrepancies for review. Define migrations, restore drills and archival rules before scaling.
