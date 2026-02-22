# Agent instructions

These instructions are intended for agentic workflows (Copilot coding agent, CLI, and compatible tools).

## Scope and behavior

- Prefer minimal, incremental changes over broad rewrites.
- Keep changes aligned with existing project structure and naming.
- When requirements are unclear, choose the simplest valid implementation and state assumptions.
- Avoid introducing dependencies unless there is clear, immediate value.
- When the project stack is undecided, start with discovery and option tradeoffs before scaffolding.
- Use `project-orchestrator` as the default entry point for multi-step or cross-domain tasks.
- Delegate focused work to specialist agents and keep their scopes narrow.
- Current specialists include: `implementation-planner`, `testing-specialist`, `docs-specialist`, and `security-specialist`.
- Suggest creating a new specialist agent when a recurring workflow is not well served by existing agents.

## Validation expectations

- Run the most relevant available checks (tests, lint, build) for the touched scope.
- If no checks exist, provide a lightweight manual validation path.
- Do not fix unrelated failures outside the requested scope.

## Documentation expectations

- Update docs when behavior, setup, commands, or architecture decisions change.
- Add concise usage notes for new scripts or configuration.

## Output style

- Keep responses concise and actionable.
- Summarize changed files and validation performed.
- Call out assumptions, tradeoffs, and unresolved risks.
