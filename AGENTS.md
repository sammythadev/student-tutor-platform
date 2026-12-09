# Agent bootstrap

Start every task from the current checkout. Do not rely on prior conversation, cached summaries, or historical notes as a substitute for reading the repository state.

## Required fresh read

1. Read this file and [`docs/engineering/contributor-guide.md`](docs/engineering/contributor-guide.md).
2. Inspect `git status --short --branch`, the relevant package manifests, and the code nearest the requested change.
3. Read the package README and task-specific docs listed in the contributor guide.
4. For agent, MCP, skill, or harness configuration changes, read [`docs/engineering/tooling.md`](docs/engineering/tooling.md) and the live config files before editing.

## Working rules

- Verify project conventions against source, package scripts, and current configuration; do not assume a framework pattern from another repository.
- Plan non-trivial work briefly, keep changes scoped, and revise the plan when repository evidence or errors change the approach.
- Keep API docs and Swagger, schema docs and migrations, environment docs and examples, and structure docs aligned with code changes.
- Never put secrets in committed files. Use local ignored environment files and update the example file for new variables.
- Before handing off, inspect the diff and run `git diff --check`. Run relevant build, lint, typecheck, or test commands when the task calls for verification; check destructive database effects before running database-backed suites.
