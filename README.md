# Bank-to-GL Reconciliation Platform

The reconciliation platform compares bank and GL workbooks, classifies accounting exceptions, and produces an auditor-friendly workbook export with traceable source lineage.

**Start here**

- Analysts and reviewers can follow the [User quick start](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/user-quickstart.md).
- Developers and maintainers can follow [Developer setup](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/developer-setup.md). Open pull requests against `dev` as described in [Contributing](https://github.com/RussRayHome/reconciliation-platform/blob/dev/CONTRIBUTING.md).

## What this repository provides

- A React web workspace for upload, review, and export.
- An Express API that parses workbooks, runs reconciliation, and returns structured results.
- Shared domain, matching, normalization, and persistence packages used by both apps.
- PostgreSQL-backed lifecycle persistence for durable reconciliation runs.
- Local Docker deployment runbooks and preflight gates for safer delivery.

## Audience and starting point

### For analysts and reviewers

Use this repo to run reconciliation and review results:

1. Start the app (`npm run dev` for local, or `npm run docker:deploy` for Docker).
2. Upload `bankFile` and `glFile` in the Upload tab.
3. Set account identifier, reconciliation frequency, and period label.
4. Run reconciliation.
5. Review summary metrics, probable matches, and exceptions.
6. Download the workbook export for handoff and audit trail.

See [Reconciliation rules](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/reconciliation-rules.md) for how the platform classifies exceptions and [Sample configuration](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/sample-config.md) for account settings.

### For developers and maintainers

Start with [Architecture](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/architecture.md) and the [API guide](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/api.md). Consult [Local Docker platform](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/local-docker-platform.md) to run the full stack and [Test strategy](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/test-strategy.md) to select checks for your change.

## Monorepo layout

```text
apps/
  api/     Express API and reconciliation workflow orchestration
  web/     React + Vite analyst workspace
packages/
  config/       Reconciliation defaults and account overrides
  core/         Parse, normalize, match, classify, summarize, export
  domain/       Shared types and domain contracts
  persistence/  PostgreSQL lifecycle and read-model stores
    liquibase/changesets/  PostgreSQL schema migrations
  test-fixtures Shared workbook fixtures used by unit/integration/e2e tests
  ui/           Shared UI models and utilities
scripts/
  ops/          Deploy, health, preflight, cleanup runbooks
docs/           Architecture, API, rules, testing, and operations guides
```

The repository intentionally uses PostgreSQL only; no MSSQL scaffold is maintained.

## End-to-end workflow

1. **Upload and ingest**
   - API accepts multipart `.xlsx` uploads (`bankFile`, `glFile`).
   - Parser preserves source lineage (file, sheet, row, raw values).

2. **Normalize and validate**
   - Text, amounts, dates, and references are normalized.
   - Invalid rows are marked with data-quality issues and excluded from matching.

3. **Match and classify**
   - Candidate pairs are scored using amount/date/text/reference logic.
   - Exact, probable, grouped, timing, and mismatch outcomes are produced.
   - Residual rows are mapped into accountant-facing exception categories.

4. **Summarize and report**
   - Summary metrics and category exposure are generated.
   - Exception report includes severity, rule trace, and suggested next actions.

5. **Persist and export**
   - Reconciliation lifecycle artifacts are persisted in PostgreSQL when enabled.
   - Workbook export is generated for downstream review and archival.

## Quick start

### Prerequisites

- Node.js from [.nvmrc](https://github.com/RussRayHome/reconciliation-platform/blob/dev/.nvmrc) (currently `26.5.1`). npm enforces the version range in [package.json](https://github.com/RussRayHome/reconciliation-platform/blob/dev/package.json).
- npm
- Docker Desktop (for containerized stack and PostgreSQL tests)
- Optional Python + `openpyxl` for workbook diagnostics scripts

### Install dependencies

From the repository root, use nvm to select the pinned Node.js version. If you manage Node.js another way, select the same version before running `npm ci`.

```bash
nvm install
nvm use
npm ci
```

### Start local development (API + web)

```bash
cp .env.example .env
npm run dev
```

Default local endpoints:

- Web: `http://localhost:5173`
- API: `http://localhost:4000`
- Health: `http://localhost:4000/api/health`

### Run production-like Docker stack

```bash
cp .env.docker.dev.fallback .env.docker.dev
npm run docker:validate-env
npm run docker:deploy
npm run docker:health
```

Default containerized endpoints (dev is HTTPS-only, using a locally-trusted mkcert cert):

- Gateway: `https://127.0.0.1:4174`
- Environment docs: `https://127.0.0.1:4174/<environment>/docs` (for example `dev/docs`)
- Environment pgweb: `https://127.0.0.1:4174/<environment>/pgweb` (for example `dev/pgweb`)
- API health via gateway: `https://127.0.0.1:4174/api/health`
- NGINX health: `https://127.0.0.1:4174/healthz`
- pgweb (database viewer): `http://127.0.0.1:8081`

## Daily developer commands

### Build and test

```bash
npm run test
npm run test:postgres
npm run test:e2e:functional
npm run test:e2e:visual:container
npm run lint
npm run typecheck
npm run build
npm run coverage
```

### Security and static quality

```bash
npm run security:scan
npm run analyze:static
```

### Runtime harness utilities

```bash
npm run harness:start
npm run harness:status
npm run harness:stop
npm run runtime:status
```

### Docker safety gates

```bash
npm run docker:preflight
npm run docker:predeploy
npm run docker:db:preflight
```

## Configuration model

Core runtime variables are documented in these templates:

- `.env.example` for local Node/Vite development
- `.env.docker.dev.fallback` for Docker Compose runtime

Important flags:

- `RECON_PERSISTENCE_BACKEND=postgres` enables PostgreSQL-backed persistence.
- `DATABASE_URL` (local) / `API_DATABASE_URL` (compose) controls DB connection.
- Migrations run only through the `migrate` compose service (`npm run docker:migrate`); the API process never migrates.

## Documentation map

### Product and behavior

- [User quick start](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/user-quickstart.md) walks through a reconciliation and export.
- [Reconciliation rules](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/reconciliation-rules.md) explains matching and exception logic.
- [Sample configuration](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/sample-config.md) shows account-level settings.
- [API guide](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/api.md) covers endpoint contracts and payloads.

### Engineering and operations

- [Developer setup](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/developer-setup.md) covers installation, troubleshooting and validation.
- [Architecture](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/architecture.md) describes system flow, module boundaries and the conventions in section 12.
- [Local Docker platform](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/local-docker-platform.md) covers the container layout and preflight checks.
- [PostgreSQL schema and migrations](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/erd.md) points to the current schema baseline and explains how to apply changesets.
- [Test strategy](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/test-strategy.md) describes unit, integration and end-to-end checks.
- [Generated API reference](https://github.com/RussRayHome/reconciliation-platform/blob/dev/generated/api-reference-generated.md) lists classes and methods. The [earlier reference](https://github.com/RussRayHome/reconciliation-platform/blob/dev/docs/class-method-reference.md) is a historical snapshot.
- [Generated OpenAPI specification](https://github.com/RussRayHome/reconciliation-platform/blob/dev/generated/openapi.generated.json) lists routes and is available at `GET /api/openapi.json`.

## Release and change tracking

- [GitHub Issues](https://github.com/RussRayHome/reconciliation-platform/issues) tracks current work. The [historical review index](https://github.com/RussRayHome/reconciliation-platform/blob/dev/issue_tracker/README.md) maps the original notes to their GitHub issues.
- [Contributing](https://github.com/RussRayHome/reconciliation-platform/blob/dev/CONTRIBUTING.md) describes the issue and pull request workflow for `dev`, `stage` and `main`.
- [Changelog](https://github.com/RussRayHome/reconciliation-platform/blob/dev/CHANGELOG.md) records release-level changes.
- [Release guide](https://github.com/RussRayHome/reconciliation-platform/blob/dev/RELEASE.md) describes the release workflow.
