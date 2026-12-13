# LedgerFlow

A learning project in Go and PostgreSQL that simulates INR accounts, transfers and merchant payments. The first design challenge is a transfer that can survive retries, concurrent withdrawals and process crashes while preserving a balanced financial history.

**Design stage only.** No server, migrations or tests exist yet. Use synthetic data and simulated funds.

## Start here

1. Read [project status](PROJECT_STATUS.md) to resume the current lesson.
2. Follow the [roadmap and playlist guide](docs/roadmap.md).
3. Work through the [accounting model](docs/domain.md) and its exercise.
4. Review the [system diagrams](diagrams/architecture.md), [logical data model](docs/database.md) and [decision records](docs/decisions/README.md).
5. Use the [implementation and testing plan](docs/testing.md) to turn each requirement into a test.

For Codex in VS Code, start in the repository root and ask “Read AGENTS.md and PROJECT_STATUS.md. Resume the current lesson and review my attempt.” Keep progress in Git so future sessions can pick up the project.
