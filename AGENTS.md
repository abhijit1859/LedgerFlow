# Working on LedgerFlow

Read PROJECT_STATUS.md first, then the relevant linked design notes. Check the working tree and preserve existing edits. The learner is building backend and database engineering skills on Fedora using Go and PostgreSQL.

- Follow the current phase unless the user changes direction. Finish architecture, database, module, API and infrastructure design before scaffolding.
- Teach the underlying concept with a concrete example, compare trade-offs, give an exercise, then review the learner’s attempt before showing a reference solution unless requested directly.
- Keep Mermaid diagrams and decision records consistent with agreed changes. Record completed work, open questions and the next exercise in PROJECT_STATUS.md. Distinguish proposals from measured results.
- During implementation use explicit dependencies, small Go packages, context propagation and parameterized SQL. Keep HTTP concerns out of accounting rules. Test one module at a time against the acceptance criteria in docs/testing.md.
- Use synthetic INR in integer paise. Never log credentials. Check ownership, available funds and idempotency before posting. Keep journals immutable and balanced. Commit balance changes, postings, retry result and outbox event together.
- Report test commands and outcomes accurately. Never mark an unrun test as passed.
