# AGENTS.md - spendwise-api

Rules are kept once, in the workspace repository: `AGENTS.md` (process, money, AI and privacy),
`api/AGENTS.md`, `api/ARCH.md` and `api/CODING_RULES.md`. Read them before changing code.
Folder responsibilities: [ARCHITECTURE.md](ARCHITECTURE.md).

- Do not commit or push unless asked. Never commit to `main`.
- No new dependency or external service without approval.
- `Decimal` for money; every query scoped by user; AI never writes records.
- This repository owns the OpenAPI contract, generated from the API; check changes for breaking changes (ADR 0016).
