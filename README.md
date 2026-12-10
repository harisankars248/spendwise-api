# SpendWise API

The backend for **SpendWise**, a personal expense and budget tracker. It will own the business rules, financial calculations and user data, and serve the Android and iOS app in [spendwise-mobile](https://github.com/harisankars248/spendwise-mobile).

SpendWise helps people record and understand their money, control spending, plan budgets and reach savings goals. It gives no personalised investment advice.

> **Status: not built yet.** This repository holds this README only. There is no application code, database, migration or configuration.

## Technology

**Approved:** Python, FastAPI and PostgreSQL.

**Proposed, not yet approved:**

| Technology | Intended use |
|---|---|
| Python 3.12 or later | Minimum version |
| Pydantic v2, pydantic-settings | Request and response schemas, configuration |
| SQLAlchemy 2 | Data access |
| Alembic | Database migrations |
| pytest, ruff, mypy | Tests, linting, type checks |
| Argon2id | Password hashing |
| GitHub Actions | CI |

New dependencies and external services need approval first. Hosting, email and AI providers are not chosen.

## Architecture

A **modular monolith** (proposed): one REST API and one PostgreSQL database, divided into modules by domain. The API is not tied to the mobile app, so a web client can be added later.

```
endpoint -> service -> repository -> database
               |
               +-> calculations (pure)
               +-> AI adapters
```

| Layer | Responsibility |
|---|---|
| Endpoints | Routing, validation, authentication; no business rules |
| Services | Business rules and transaction boundaries |
| Repositories | All queries, always scoped to the signed-in user |
| Calculations | Pure `Decimal` and date functions with no I/O |
| AI adapters | Provider access; can produce drafts and explanations, never financial records |

Planned domain modules: identity, accounts, ledger, budgets, bills, goals, planning, insight, privacy and AI.

### Rules the backend must keep

- Money is `Decimal` in Python and `NUMERIC` in the database, never binary floating point.
- Code calculates every financial figure. An AI model may explain a figure but never produces or changes one.
- Every record belongs to a user; another user's record returns 404. Each feature is tested for this.
- No financial or personal data in logs, error messages or URLs.
- Secrets are never committed.

## Planned structure

```
app/
  main.py          application factory, middleware, handlers
  api/             dependencies, v1 router and endpoints
  core/            configuration, security, logging, money types
  db/              session, base
  models/          database models
  schemas/         request and response models
  repositories/    queries
  services/        business rules
  calculations/    money functions
  ai/              provider interfaces, prompts, validators
  jobs/            scheduled catch-up and purge commands
  exceptions/      domain errors and HTTP mapping
alembic/           migrations
tests/             unit and integration tests
```

None of these exists yet.

## Setup and development

### Available now

Only cloning the repository:

```powershell
git clone https://github.com/harisankars248/spendwise-api.git
```

### Planned (these do not work yet)

They need the project to be scaffolded first. Examples use PowerShell.

Create and activate a virtual environment, then install:

```powershell
py -3.13 -m venv .venv
```
```powershell
.venv\Scripts\Activate.ps1
```
```powershell
pip install -r requirements-dev.txt
```

Create local configuration from the example file, and keep `.env` out of Git:

```powershell
Copy-Item .env.example .env
```

Run the API:

```powershell
uvicorn app.main:app --reload
```

Check the code:

```powershell
pytest
```
```powershell
ruff check .
```
```powershell
ruff format --check .
```
```powershell
mypy app
```

The configuration settings will be documented when `.env.example` is added.

## Database and migrations

The approved database is PostgreSQL. The approach below is proposed.

- Schema changes are made only through reviewed Alembic migrations. Merged migrations are never edited.
- There is a single migration head, and CI upgrades an empty database.
- Tests run against a disposable PostgreSQL of the same major version as production, not SQLite.
- Development and tests use synthetic data only.

Planned migration commands (they do not work yet):

```powershell
alembic revision --autogenerate -m "describe change"
```
```powershell
alembic upgrade head
```

## API documentation

There is no running API, so there is no documentation to browse yet.

The contract is agreed at design before code. FastAPI will produce an OpenAPI document, to be committed and used to generate the app's TypeScript types.

Proposed conventions:

- Base path `/api/v1`; changes within it only add.
- Money as `{"amount": "1250.50", "currency": "INR"}`; JSON numbers are rejected for money.
- Dates as `YYYY-MM-DD`; instants in ISO 8601 UTC.
- A short-lived access token with a rotating refresh token.
- Idempotency keys on create requests and record versions on updates.
- Paginated lists with a fixed order.

## Development status

| Item | State |
|---|---|
| Product requirements and financial formulas | Written; formulas approved |
| Specifications for epics 001 to 008 | Approved, except stories waiting on outside decisions |
| Specifications for epics 009 to 024 | Pending approval |
| Architecture decisions for the backend | Proposed |
| Technical design | Not started |
| Application code | Not started |

## Upcoming work

1. **Design** for the project foundation, including approval of the proposed technologies.
2. Project scaffolding, local PostgreSQL, first migration, tests and CI.
3. Registration, sign-in and profile.
4. Accounts, categories, income, expenses and transfers.
5. Budgets, goals, bills and Safe-to-Spend, then reports, export and deletion, and the assistant.

Still to be decided: hosting and region, an email service, AI providers, and the legal points on age and consent.

Product documents, specifications and decision records are kept in the SpendWise workspace repository.
