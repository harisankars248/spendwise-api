# SpendWise API: structure

Python, FastAPI and PostgreSQL are **accepted** (ADR 0015). The libraries and this layout are proposed.

```
request -> app/api -> app/services -> app/repositories -> database
                          |
                          +-> app/calculations (pure)
                          +-> app/ai (adapters)
```

| Folder | Holds | Must not |
|---|---|---|
| `app/api/` | Routing, validation, auth requirement, dependency wiring | Hold business rules or queries |
| `app/services/` | Business rules; one transaction per use case | Import FastAPI or build queries |
| `app/repositories/` | Every query, scoped by user | Commit |
| `app/calculations/` | Deterministic `Decimal` money functions | Read the database, clock or network; call AI |
| `app/ai/` | Provider adapters, prompts, validators | Write financial records |
| `app/models/`, `app/schemas/` | Storage and API shapes | Mix the two |
| `app/core/`, `app/db/`, `app/exceptions/` | Configuration, security, logging, sessions, errors | Hold feature rules |
| `app/middleware/` | Version check, request id, rate limits | Hold business rules |
| `app/integrations/` | Adapters for file storage, email and the deletion ledger | Be called except through services |
| `app/public/` | Plain privacy, support and deletion request pages | Use scripts or cookies |
| `app/jobs/` | Scheduled catch-up and purge | Send notifications (the phone schedules them) |
| `alembic/` | Reviewed migrations | Be edited after merge |
| `tests/unit`, `tests/integration`, `tests/api` | Tests | Use real data |

Imports point one way only. Domain modules (identity, accounts, ledger, budgets, bills, goals,
planning, insight, privacy, ai) are files inside these layers, added as stories are built.
Alembic is initialised when the database is set up; only `alembic/versions/` exists now.

Detail is in the workspace repository: `api/ARCH.md`, `api/CODING_RULES.md` and
`docs/architecture/repository-structure.md`.
