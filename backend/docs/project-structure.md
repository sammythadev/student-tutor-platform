# Backend project structure

The backend is a NestJS API around a framework-independent matching domain. Keep the core algorithm free of NestJS decorators and persistence details; feature modules call it through application services.

## Layout

```text
backend/
├── src/
│   ├── main.ts                  bootstrap and HTTP server
│   ├── swagger.ts               Swagger setup
│   ├── app/                      root module and health/status endpoint
│   ├── core/                     entities, matching algorithms, evaluation and tests
│   ├── modules/                  NestJS feature modules
│   ├── database/                 Drizzle schema, wiring and seeds
│   ├── common/                   guards, filters, interceptors and logger
│   ├── configs/                  environment and application configuration
│   └── types/                    shared TypeScript types
├── drizzle/                      generated SQL migrations and metadata
├── scripts/                      JWT key helpers and TUI loader
├── test/                         end-to-end Jest configuration and specs
└── docs/                         contributor references and research records
```

`src/core/` includes eligibility filters, academic/preference/schedule/fairness scorers, assignment and lifecycle logic, ranking, feedback/adaptation, and evaluation harnesses. `src/modules/` currently includes auth, users, matchmaking, matchmaking diagnostics, courses, scheduling, sessions, messages, notifications, feed, and dashboard.

## Feature module shape

Modules use a flat layout; layer names are carried by filenames:

```text
modules/<feature>/
├── dtos/                       request/response validation types
├── <feature>.controller.ts     HTTP and Swagger; delegates to service
├── <feature>.service.ts        business rules and orchestration
├── <feature>.repository.ts     database queries
├── <feature>.module.ts         Nest dependency wiring
├── <feature>.types.ts          feature-local types, when needed
└── index.ts                    public module surface, when needed
```

Not every feature has every optional file. Follow its nearest existing module rather than adding empty layers or nested controller/service folders.

## Placement and boundaries

- Put matching rules and algorithm changes in `src/core/`; expose API behavior through `src/modules/matchmaking/`.
- Keep controllers focused on HTTP and Swagger, services on orchestration and rules, and repositories on Drizzle access.
- Keep database row types at repository boundaries; map them to DTOs or core entities before returning them through controllers.
- `src/database/schema.ts` is the schema source of truth. Generate migrations with Drizzle Kit, inspect generated SQL, then apply it with `pnpm run db:migrate`.
- Register new feature modules in `src/app/module/app.module.ts`. Reuse the shared guards and exception/filter conventions where applicable.
- Update `docs/api.md` alongside endpoint changes, `docs/database.md` alongside schema changes, and `docs/environment.md` alongside runtime variable changes.

Path aliases are configured in `tsconfig.json` and mirrored in Jest mapping. Common aliases include `@core/*`, `@modules/*`, `@database/*`, `@common/*`, `@configs/*`, `@types/*`, and `@app/*`.

`pnpm run build` emits `dist/` (ignored by git); `pnpm run start:prod` runs `dist/main`. `pnpm run build:minified` is an optional SWC-minified build.
