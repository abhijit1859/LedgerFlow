# Implementation and testing plan

For each slice write acceptance examples, review schema changes, implement repositories, service and HTTP boundary, then run domain tests, PostgreSQL integration tests and API tests. Record results before moving on.

| Slice | First acceptance test |
|---|---|
| Users, sessions, roles | Revoked session loses access |
| Accounts and beneficiaries | Another customer cannot read the account |
| Ledger, deposits and withdrawals | An unbalanced journal leaves no writes |
| Transfers and retries | Two concurrent ₹800 and ₹700 debits against ₹1,000 allow exactly one |
| Limits and caching | Stale cached balance cannot authorize spending |
| Statements and analytics | Running totals reconcile across page boundaries |
| Outbox, workers and notifications | Restart after publication tolerates redelivery |
| Scheduled payments | Two schedulers post a due occurrence once |
| Merchants, holds and capture | Expiry and capture cannot both win |
| Refunds, reversals and settlement | Concurrent refunds stay within capture total |
| Webhooks and live updates | Failed delivery retries with the same event ID |
| Reports, storage and search | Exports exclude other customers’ records |
| Risk, audit and reconciliation | A synthetic discrepancy triggers an alert |

Later experiments target 1,000 concurrent requests and one million synthetic entries. Measure throughput, latency percentiles, pool waits, lock contention and reconciliation failures. Simulate crashes before commit and after commit before reply. Record hardware, dataset, load profile and actual results.
