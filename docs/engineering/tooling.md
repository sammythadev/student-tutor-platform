# Agent and development tooling

This document maps the repository's development tools and coding-agent configuration. It describes configuration locations; the configuration files themselves remain authoritative. Read them from the current checkout before changing tool behavior.

## Package manager and scripts

- The repository root is a pnpm workspace (`pnpm-workspace.yaml`) containing `backend/` and `frontend/`.
- Root `package.json` contains `test:backend`, which delegates to the backend package.
- `backend/package.json` defines API build, lint, typecheck, Jest, database, evaluation, and terminal-UI commands.
- `frontend/package.json` defines Next.js dev/build/start, lint, typecheck, and dead-code commands.
- Use `pnpm run` in the package directory to inspect the current script list rather than copying command names from older docs.

## Coding-agent definitions

- `AGENTS.md` is the repository-wide bootstrap. It requires a fresh read of the project engineering guide and relevant package docs for each task.
- `backend/AGENTS.md` adds the backend-specific read order and links to the same contributor guide and backend references.
- `CLAUDE.md` is the Claude Code entry point and delegates project guidance to `AGENTS.md`.
- `agents-framework/` contains human-readable persona prompts for orchestration, frontend, design, backend, review, and environment discovery.
- `.opencode/agents/` and `.claude/agents/` contain harness-discoverable agent definitions. Their `name` and `description` metadata must remain valid for the corresponding harness.

When changing a persona, update its human-readable source and the harness copies that are in use. Keep the project-specific bootstrap instruction in each agent prompt: read root `AGENTS.md`, then inspect the current checkout and task-relevant docs before acting.

## Tool configuration

- `opencode.json` controls OpenCode permissions, skill search paths, and MCP server entries.
- `.mcp.json` configures MCP servers for Claude Code. `frontend/.mcp.json` may provide package-scoped MCP configuration.
- `.agents/skills/` and `frontend/.agents/skills/` contain project-available skill definitions and resources. `.claude/skills/` contains Claude-specific skills/scripts. Treat these as executable/reference assets, not as application code.
- `skills-lock.json` records skill synchronization metadata. Update it only through the skill tooling that owns it or after verifying the expected format.

Check for duplicate server definitions across MCP configuration files before adding a server. Avoid changing permissions, external commands, or skill resolution paths as incidental cleanup.

## Git hooks

Backend Husky hooks live in `backend/.husky/`: `pre-commit` runs `pnpm lint-staged`, and `commit-msg` runs the backend Conventional Commit linter. The lint-staged rules are defined in `backend/package.json`.

