# Tutorly — student–tutor matchmaking

Tutorly is a research project and web platform for connecting Nigerian secondary-school students with tutors. It combines a NestJS API and PostgreSQL database with a Next.js web app. The matching domain is implemented independently of NestJS so it can be tested and evaluated separately.

## Repository

```text
backend/       NestJS API, matching engine, database schema and migrations
frontend/      Next.js app and browser API clients
diagrams/      UML source files and rendered diagrams
docs/          project material and defence presentation assets
Algorithm.md   matching model and algorithm specification
```

This is a pnpm workspace. Install dependencies from the repository root:

```bash
pnpm install
```

## Run locally

Requirements: Node.js 20 or newer, pnpm, and PostgreSQL.

In one terminal, configure and start the API:

```bash
cd backend
cp .env.example .env
# Set DATABASE_URL and the required JWT keys in .env.
pnpm run jwt:generate
pnpm run jwt:apply
pnpm run db:generate
pnpm run db:migrate
pnpm run start:dev
```

In another terminal, configure and start the web app:

```bash
cd frontend
cp .env.example .env.local
# The example configures NEXT_PUBLIC_API_URL=/api/backend and
# BACKEND_URL=http://localhost:4000. Change BACKEND_URL if needed.
pnpm run dev
```

The app is available at `http://localhost:3000`; the API defaults to port 4000 and its Swagger UI to `/api-docs`. See [backend setup](backend/README.md) and [frontend setup](frontend/README.md) for variables and package commands.

## Architecture

- `backend/src/core/` contains the framework-independent matching domain, evaluation harnesses, and tests.
- `backend/src/modules/` contains NestJS feature modules, organized controller → service → repository.
- `backend/src/database/` contains the Drizzle schema, setup, and seed data; generated migrations live in `backend/drizzle/`.
- `frontend/app/` contains the App Router pages; `frontend/lib/api/` contains typed API clients.

Subject and capacity eligibility are hard filters. Eligible pairs are scored, then assigned by a priority-queue engine with a bounded repair pass. The production batch path does not enable the optional stability pass or the offline exact fairness-floor solver. The full specification and evaluation caveats are in [Algorithm.md](Algorithm.md) and [the backend evaluation reports](backend/docs/benchmarks/).

## Project documentation

- [Backend guide](backend/README.md) · [API reference](backend/docs/api.md) · [database](backend/docs/database.md) · [environment variables](backend/docs/environment.md)
- [Backend structure](backend/docs/project-structure.md) · [matching roadmap](backend/docs/core-roadmap-api-plan.md) · [frontend guide](frontend/README.md) · [frontend design system](frontend/DESIGN.md)
- [Algorithm specification](Algorithm.md) · [asset credits](frontend/public/CREDITS.md) · [UML diagrams](diagrams/)
- [Engineering guide](docs/engineering/contributor-guide.md) · [agent and development tooling](docs/engineering/tooling.md) · [agent role prompts](agents-framework/README.md)
- [Evaluation findings and reports](backend/docs/benchmarks/): historical research records with dated corrections and their associated CSV/figure artifacts.

## Useful commands

Run package scripts from the corresponding directory:

```bash
(
  cd backend && pnpm run build && pnpm run typecheck && pnpm run test:core
)
(
  cd frontend && pnpm run lint && pnpm run typecheck && pnpm run build
)
```

From the repository root, `pnpm run test:backend` runs the backend Jest suite.

Database-backed course integration tests use `COURSES_TEST_DATABASE_URL` and migrate the database it points to; use a disposable database. The backend evaluation commands and their outputs are described in [backend/README.md](backend/README.md).
