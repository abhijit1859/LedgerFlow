# Architecture decisions

Working proposals for review after requirements and capacity estimation.

| Decision | Reason | Cost or review trigger |
|---|---|---|
| Start with one modular Go API and separate workers | Keep financial writes in a single transaction | Revisit when modules require independent scaling |
| PostgreSQL owns immutable postings and stored balances | Support fast reads and independent reconstruction | Reconcile both representations and test contention |
| Store INR as integer paise | Preserve exact values | Validate upper bounds and arithmetic overflow |
| Keep holds separate | Authorization changes available funds only | Coordinate release, capture and expiry under lock |
| Write events through a transactional outbox | Survive broker outages after commit | Expect duplicate deliveries and monitor backlog |
| Add Redis and search only for measured needs | Limit operational work | Keep spend authorization on authoritative data |
