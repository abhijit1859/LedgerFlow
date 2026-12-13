# Preliminary architecture

## Context
```mermaid
flowchart TD
    C[Customer] -->|Transfers| L[LedgerFlow]
    M[Merchant] -->|Capture and refund| L
    A[Administrator] -->|Review| L
    U[Auditor] -->|Read history| L
    L -->|Signed events| W[Merchant endpoint]
    L -->|Receipts| E[Email service]
```

## Deployment boundaries
```mermaid
flowchart TD
    Client -->|HTTPS| Proxy[Nginx]
    Proxy --> API[Go modular monolith]
    API -->|Atomic writes| DB[(PostgreSQL)]
    API -.->|Optional cache| R[(Redis)]
    P[Outbox publisher] -->|Read committed events| DB
    P --> Q[NATS JetStream]
    Q --> W[Go workers]
    W -->|Delivery records| DB
    W --> E[Email and webhooks]
    W --> O[Statement storage]
    S[Scheduler] -->|Claim due work| DB
```

## Transfer inside the Go application
```mermaid
sequenceDiagram
    actor C as Customer
    participant H as HTTP handler
    participant S as Transfer service
    participant L as Ledger
    participant D as PostgreSQL
    C->>H: Transfer with retry key
    H->>S: Authenticated and validated command
    S->>D: Begin and claim scoped key
    alt Existing key
        D-->>S: Fingerprint and stored response
        S->>D: End transaction
        S-->>H: Replay matching result or reject conflict
    else New key
        S->>D: Lock accounts in stable ID order
        S->>S: Check ownership, status and available funds
        alt Invalid transfer
            S->>D: Roll back
            S-->>H: Reject
        else Valid transfer
            S->>L: Build balanced journal
            L-->>S: Validated entries
            S->>D: Save journal, balances, result and event
            S->>D: Commit
            D-->>S: Commit confirmed
            S-->>H: Transfer ID
        end
    end
    H-->>C: HTTP response
```

If the response is lost, retry with the original key. Consumers deduplicate event IDs because publication may repeat after a crash.

## Payment lifecycle
```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Authorized
    Created --> Failed
    Authorized --> Cancelled
    Authorized --> Expired
    Authorized --> Captured
    Captured --> PartiallyRefunded
    PartiallyRefunded --> PartiallyRefunded
    PartiallyRefunded --> Refunded
    Captured --> Refunded
```

Serialize capture and expiry against the same hold. Cumulative refunds cannot exceed the captured amount.
