# Engineering guide

This is the project-specific engineering reference for contributors and coding agents. Read it from the current checkout at the start of each task; do not assume conversation history, cached context, or earlier notes describe the current branch.

## Workspace and stack

Tutorly is a pnpm workspace with two packages:

- `backend/`: NestJS 11, TypeScript, Drizzle ORM, PostgreSQL. Swagger is served at `/api-docs`.
- `frontend/`: Next.js 16 App Router, React 19, Tailwind CSS 4, Zustand, and typed Axios API clients.

Use the versions and scripts in the current package manifests and lockfile as the source of truth. Install dependencies from the repository root with `pnpm install`.

## Backend boundaries

- Keep matchmaking rules in `backend/src/core/`. This domain is framework-independent and is exercised by its own evaluation and unit harnesses.
- Keep Nest feature modules in `backend/src/modules/<feature>/`; the normal dependency direction is controller → service → repository.
- Controllers own HTTP and Swagger, services own business rules/orchestration, and repositories own Drizzle queries. Keep database row shapes behind the repository boundary.
- `backend/src/database/schema.ts` is the schema source of truth. Generate migrations, inspect the SQL, and apply migrations deliberately; see [database guidance](../../backend/docs/database.md).
- Use existing TypeScript path aliases and nearby module patterns. Avoid introducing abstractions or module subfolders without a demonstrated need.

## Frontend boundaries

- Pages and layouts live in `frontend/app/`; shared UI lives in `frontend/components/`; typed API clients live in `frontend/lib/api/`.
- Keep backend-owned domain rules and authorization in the API. Client-side visibility is not an authorization boundary.
- Follow the existing component, styling, and design-token patterns. Read [`frontend/README.md`](../../frontend/README.md) and [`frontend/DESIGN.md`](../../frontend/DESIGN.md) for frontend tasks.

## Changes and documentation

- Start substantial work by inspecting the current branch, status, package scripts, and nearest existing implementation. Make a short plan, revise it when evidence changes, and keep the diff scoped to the request.
- Use strict TypeScript and existing typed DTO/error conventions. Keep secrets in local environment files; update the relevant `.env.example` and [environment guide](../../backend/docs/environment.md) when adding a runtime variable.
- When changing an API route, update its Swagger decorators and [`backend/docs/api.md`](../../backend/docs/api.md). For schema changes, update [`backend/docs/database.md`](../../backend/docs/database.md). Update structure and roadmap docs when those facts change.
- Preserve research reports as dated records. If new results supersede a claim, update the current summary and add a dated correction to the relevant report instead of silently rewriting a past result.
- Use `pnpm` package scripts for build, typecheck, lint, tests, migrations, and evaluation. Review the package scripts before running commands; tests that migrate a database must use a disposable database.

## Task-specific reading

- Backend API work: `backend/README.md`, `backend/docs/project-structure.md`, `backend/docs/api.md`, and the nearest module.
- Schema/data work: `backend/docs/database.md` and `backend/docs/environment.md`, plus the nearest repository/schema code.
- Matchmaking work: root [`Algorithm.md`](../../Algorithm.md), `backend/README.md`, and the relevant `backend/docs/benchmarks/` reports.
- Frontend work: `frontend/README.md`, `frontend/DESIGN.md`, and the relevant page/component/API client.
- Harness or agent configuration work: [`tooling.md`](tooling.md), then the specific config and agent definition being changed.

