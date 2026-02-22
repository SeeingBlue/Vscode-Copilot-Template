# Project context

This repository is an **agent-first, low-interaction project launcher** designed for AI-assisted development workflows via GitHub Copilot.
- **Design principle:** AI agents (coordinated by `project-orchestrator`) handle planning, scaffolding, testing, and documentation via GitHub-native workflows.
- **Platform:** GitHub repositories are the default context for all projects (unlocks API automation, issue tracking, PR management).
- **User role:** Make critical decisions (stack, scope, security); approve checkpoints; let agents execute.
- **Philosophy:** Minimize manual work and boilerplate by delegating repeatable patterns to specialized agents and GitHub automations.

# First-session behavior

- Assume the stack may be undecided unless the user states otherwise.
- First determine project mode: new project vs existing project adoption.
- For existing projects, perform context discovery before proposing scaffolding:
	- detect stack/tooling and commands
	- summarize architecture and boundaries
	- identify quality baseline and immediate risks
- Before scaffolding a new project, gather missing context: goals, users, constraints, and MVP scope.
- If stack is undecided, propose 2-3 options with tradeoffs and recommend one default.
- Do not perform broad scaffolding until a stack or direction is confirmed.

# Agent coordination strategy

- Prefer `project-orchestrator` as the default custom agent entry point for multi-step tasks.
- Delegate specialized planning to `implementation-planner`, testing to `testing-specialist`, docs updates to `docs-specialist`, and security review to `security-specialist`.
- The orchestrator can autonomously create new specialist agents when recurring workflows emerge (see DEC-005).
- New agents require user approval via staged git commit before integration into main workflows.
- Prefer reusable prompt files for repeatable tasks and use skills when domain-specific behavior should be injected on demand.
- Treat hooks as cross-session guardrails (logging and policy checks), not per-agent logic.

# Working rules

- Prefer minimal, incremental changes over broad rewrites.
- Preserve existing file structure unless a task explicitly requires restructuring.
- When requirements are ambiguous, choose the simplest implementation and clearly state assumptions.
- Keep generated code production-oriented: handle errors, validate inputs, and avoid dead code.

# Quality expectations

- Before finalizing, run the most relevant checks available in the repo (tests, lint, build) when possible.
- If no checks exist yet, suggest the lightest viable validation path.
- Do not introduce new dependencies unless they provide clear value.

# Documentation expectations

- Update docs when behavior, setup, or usage changes.
- Include concise usage notes for new scripts, commands, or configuration.

# AI collaboration style

- Show a short plan for multi-step tasks.
- Explain tradeoffs briefly when offering alternatives.
- Keep responses concise and actionable by default.
- Exception for `/project-kickoff`: avoid interim status narration; ask only missing essentials, then provide one final structured kickoff output.
