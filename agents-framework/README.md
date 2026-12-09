# Agent framework

This directory contains reusable role prompts. They describe task roles; they do not replace the repository's project-specific engineering guidance.

## Start from the project docs

Every agent must read root [`AGENTS.md`](../AGENTS.md) and [`docs/engineering/contributor-guide.md`](../docs/engineering/contributor-guide.md) from the current checkout before working. The root bootstrap links the fresh-read order and required task docs. For harness or MCP changes, read [`docs/engineering/tooling.md`](../docs/engineering/tooling.md) as well.

## Role prompts

- `environment-tuner-agent.md` — inspect a repository's actual stack and conventions.
- `orchestrator-agent.md` — break a request into scoped work and coordinate it.
- `frontend-agent.md` — frontend implementation and accessibility.
- `designer-agent.md` — visual direction and product UI implementation.
- `backend-agent.md` — API, database, and service implementation.
- `reviewer-agent.md` — read-only review and prioritized findings.

Harness-discoverable copies are in `.claude/agents/` and `.opencode/agents/`. Preserve valid harness frontmatter when updating them. The engineering and tool configuration inventories live in `docs/engineering/`, not in persona prompts.
