# Backend environment

The backend loads environment files from its working directory before the app starts. Existing process environment values take precedence over values in files. `NODE_ENV` selects the file set:

| `NODE_ENV` | Files, in load order |
|---|---|
| unset or `development` | `.env`, `.env.development`, `.env.local` |
| `production` | `.env`, `.env.production`, `.env.production.local` |
| `test` | `.env`, `.env.test` |

The loader does not replace values already set by the shell or deployment platform. Copy `backend/.env.example` to `backend/.env` for local development; do not commit secrets.

## Variables

| Variable | Purpose and default |
|---|---|
| `NODE_ENV` | `development`, `production`, or `test`; any other/unset value uses development behavior. |
| `PORT` | HTTP port; defaults to `3000` in code. The checked-in example sets `4000`. |
| `CORS_ORIGIN` | Comma-separated allowed origins; defaults to `http://localhost:3000`. |
| `DATABASE_URL` | Required PostgreSQL connection string. |
| `DB_AUTO_SETUP` | `true` or `1` applies migrations on startup; off by default. |
| `DB_AUTO_SEED` | `true` or `1` also runs demo seeds, but only when `DB_AUTO_SETUP` is enabled. Off by default. |
| `DB_MIGRATIONS_FOLDER` | Migration directory; defaults to `<working directory>/drizzle`. |
| `COURSES_TEST_DATABASE_URL` | Optional disposable database for course HTTP integration specs. The suite skips when unset. It is not an application database setting. |
| `JWT_ACCESS_TOKEN_PRIVATE_KEY` / `JWT_ACCESS_TOKEN_PUBLIC_KEY` | RSA key pair for access tokens. |
| `JWT_REFRESH_TOKEN_PRIVATE_KEY` / `JWT_REFRESH_TOKEN_PUBLIC_KEY` | RSA key pair for refresh tokens. |
| `JWT_ACCESS_TOKEN_TTL_SECONDS` | Access-token lifetime; defaults to `3600`. |
| `JWT_REFRESH_TOKEN_TTL_SECONDS` | Refresh-token lifetime; defaults to `2592000`. |
| `ADMIN_SIGNUP_CODE` | Required bootstrap code for admin registration. |
| `LOG_LEVEL` | One of `error`, `warn`, `log`, `debug`, `verbose`; valid explicit value overrides the environment default. |
| `LOG_ENABLED` | Set to `false` to disable logging; enabled by default. |
| `LOG_DRIVER` | `winston`, `pino`, or `nest`; defaults to `winston` (invalid values also fall back to Winston). |
| `LOG_FILE_PATH` | Optional file log destination. When unset, logs go to the console. |
| `APP_NAME` / `APP_VERSION` | Runtime and Swagger metadata; default to `student-tutor-matchmaking-backend` / `0.0.0`. |
| `SWAGGER_PATH` | Swagger route; defaults to `api-docs`. |

JWT values in env files may encode line breaks as `\n`; the backend expands them before use. Generate local keys with `pnpm run jwt:generate` followed by `pnpm run jwt:apply`.

## Startup and database setup

Development and unset `NODE_ENV` allow all log levels through `verbose`; production defaults to `error` and `warn`. A valid `LOG_LEVEL` takes precedence. The HTTP port defaults to 3000 in source, so use `PORT=4000` (as in `.env.example`) if you want the documented local URL.

Database migrations are an explicit step by default:

```bash
cd backend
pnpm run db:generate   # after changing src/database/schema.ts
pnpm run db:migrate
```

Set `DB_AUTO_SETUP=true` only when startup should apply pending migrations. Set `DB_AUTO_SEED=true` as well only when demo seed data should be inserted at startup. Both flags require exact `true` or `1` values; other values do not enable the operation. The application reads its migration folder relative to the process working directory.

See [`../README.md`](../README.md) for the local startup sequence and [`database.md`](database.md) for the schema workflow.
