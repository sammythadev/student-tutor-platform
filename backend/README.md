# Tutorly backend

NestJS 11 API and framework-independent student–tutor matching engine. The API uses PostgreSQL through Drizzle ORM. Install dependencies at the repository root with `pnpm install`.

## Local setup

Requirements: Node.js 20 or newer, pnpm, and a PostgreSQL database.

```bash
cp .env.example .env
# Set DATABASE_URL. Generate and apply the local RSA JWT keys.
pnpm run jwt:generate
pnpm run jwt:apply
pnpm run db:generate
pnpm run db:migrate
pnpm run db:seed                 # optional Nigerian school fixtures
pnpm run db:seed:courses         # optional course outlines
pnpm run start:dev
```

The API defaults to port 4000. Swagger UI is served at `/api-docs`. Review [environment variables](docs/environment.md) before deployment; migrations can also be run explicitly with `pnpm run db:migrate`.

## Layout

- `src/core/` — framework-free entities, eligibility, scorers, ranking, assignment, feedback, adaptation, and evaluation.
- `src/modules/` — NestJS features: auth, users, matchmaking, courses, scheduling, sessions, messages, notifications, feed, dashboard, and diagnostic matchmaking routes.
- `src/database/` — Drizzle schema and seed/setup code.
- `drizzle/` — generated SQL migrations and metadata.
- `docs/` — API, database, environment, structure, roadmap, and dated research/evaluation records.
- `agent-docs/` — backend-specific exception conventions and durable engineering notes for maintainers and coding agents.

Within feature modules, controllers handle HTTP, services own orchestration and rules, and repositories own database queries. Keep matching rules in `src/core/`; see [project structure](docs/project-structure.md).

## Common commands

| Command | Purpose |
|---|---|
| `pnpm run start:dev` | Start the API in watch mode |
| `pnpm run build` / `pnpm run start:prod` | Build and run `dist/main` |
| `pnpm run lint` | Run ESLint |
| `pnpm run typecheck` | Type-check the API and evaluation TUI projects |
| `pnpm run test` | Run Jest unit and integration specs |
| `pnpm run test:core` | Run the core matchmaking unit specs |
| `pnpm run test:e2e` | Run the HTTP end-to-end suite |
| `pnpm run db:generate` / `db:migrate` / `db:studio` | Generate, apply, or inspect migrations/data |
| `pnpm run eval` / `eval:all` | Run the matching evaluation suites |
| `pnpm run tui` | Open the interactive evaluation terminal UI |

Run `pnpm run` to see every package script. Evaluation runs write CSVs under `docs/benchmarks/`; use a distinct output name for exploratory runs so curated evidence is preserved. The exact-scale suite is separate because it can take minutes: `pnpm run eval:scale`.

## Matching engine and research

`src/core/` first filters ineligible subject/capacity pairs, then scores eligible pairs and assigns them. The batch API uses the priority-queue engine and bounded repair by default. Stability is opt-in; the exact fairness-floor solver is an evaluation/offline tool. See the [algorithm specification](../Algorithm.md), [roadmap](docs/core-roadmap-api-plan.md), and the dated [evaluation reports](docs/benchmarks/).

Evaluation artifacts report synthetic workloads and their tested assumptions; they are not production guarantees. The historic `1/2` approximation statement applies only to the static, untruncated greedy variant under its stated assumptions, not to every deployed configuration. See [evaluation findings](docs/benchmarks/EVALUATION_FINDINGS.md) and the [held-out confirmation](docs/benchmarks/HELD_OUT_CONFIRMATION.md).

## Testing notes

The course HTTP integration suite migrates the database named by `COURSES_TEST_DATABASE_URL`. Point it only at a disposable database. Without that variable the suite skips those integration cases. See the scripts and suite configuration for current test coverage instead of relying on fixed counts in this guide.

## Reference docs

- [API routes and contracts](docs/api.md)
- [Schema, indexes, and migration workflow](docs/database.md)
- [Environment variables and startup behavior](docs/environment.md)
- [Backend layout and placement rules](docs/project-structure.md)
- [Core/API roadmap](docs/core-roadmap-api-plan.md)
- [Exception handling](agent-docs/exceptions.md)
- [Durable implementation findings](agent-docs/findings.md)
- [Shared engineering guide](../docs/engineering/contributor-guide.md)
- [Agent and development tooling](../docs/engineering/tooling.md)
