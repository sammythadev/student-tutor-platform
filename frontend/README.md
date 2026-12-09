# Tutorly frontend

Next.js 16 App Router web app for the student–tutor matchmaking platform. It provides the public landing page, account registration and onboarding, and role-specific student, tutor, and admin experiences. Domain data and matching decisions come from the NestJS API in `../backend`.

## Local setup

Install dependencies from the repository root with `pnpm install`, then:

```bash
cp .env.example .env.local
# Set BACKEND_URL if the API is not running at http://localhost:4000.
pnpm run dev
```

The development server runs at `http://localhost:3000`. The dev and production start scripts explicitly load `.env.local`; create it first. Browser requests use `/api/backend` and `next.config.mjs` rewrites them to `BACKEND_URL`.

| Variable | Purpose |
|---|---|
| `BACKEND_URL` | Backend origin used by the Next.js rewrite; defaults to `http://localhost:4000` |
| `NEXT_PUBLIC_API_URL` | Browser API base path. The checked-in example sets this to `/api/backend`; the Axios client requires it to be configured. |

Only `.env.example` is committed. Keep local credentials in `.env.local`.

## Commands

| Command | Purpose |
|---|---|
| `pnpm run dev` | Start Next.js with Fast Refresh |
| `pnpm run build` / `pnpm run start` | Build and serve the production app |
| `pnpm run lint` | Run ESLint |
| `pnpm run typecheck` | Run TypeScript without emitting files |
| `pnpm run deadcode` | Report unused exports with `ts-prune` |

## Routes

The `(auth)` route group contains signup, signin, and onboarding pages. The `(app)` group contains the authenticated app shell and these feature pages:

- `/dashboard`, `/tutors`, `/tutor-dashboard`, `/tutor-dashboard/find-students`
- `/courses`, `/courses/new`, `/courses/[courseId]`, `/courses/students`, `/courses/tutors`
- `/schedules`, `/messages`, `/notifications`, `/feed`
- `/profile`, `/settings`, `/admin`

`/` is the public landing page. Authorization and data rules are enforced by the backend; client-side route visibility is not an authorization boundary.

## Code map

```text
app/                 App Router pages, layouts, and global styles
components/          Shared UI, landing, onboarding, catalog, courses, widgets
lib/api/             Typed API modules
lib/axios.ts         Axios setup and API base URL
lib/store/           Zustand auth state
public/              Static assets; see CREDITS.md
```

The app uses React 19, Tailwind CSS 4, Radix-based UI primitives, Zustand, and typed Axios API clients. The landing page also uses GSAP/Lenis and selected animation, carousel, and visualization libraries. See [DESIGN.md](DESIGN.md) for the landing page design tokens and interaction guidance.
