# Start Here: First Session Guide

Use this agent-guided flow to start a new project with minimal manual work. Focus on critical decisions; let agents handle repetition and boilerplate.

## Prerequisites

**GitHub repository (strongly recommended):**
- Create a new GitHub repo (public or private) and clone it locally.
- This unlocks agent abilities: issue tracking, PR workflows, automated deployments, project management.
- Push this template into your GitHub repo as the initial commit.
- Agents will use GitHub for tracking progress, creating issues, opening PRs, and triggering workflows.

**Existing project adoption (supported):**
- If you are introducing this template into an existing repo, do not scaffold first.
- Start with a context discovery pass to map current stack, commands, architecture, and quality baseline.
- Ask orchestrator for an "Existing Project Context Brief" before planning implementation.

## Phase 1: Decide direction (no coding yet)

**User focus:** Decide the project goal and constraints.  
**Agent role:** `project-orchestrator` guides discovery and proposes options based on your answers.

First confirm project mode:
- New project
- Existing project adoption

Define:

- Primary goal of the project
- Target users
- Preferred stack (if any)
- Constraints (time, hosting, budget, compliance)
- MVP scope (what must exist in v1)

If stack is unknown, ask Copilot to propose 2-3 options with tradeoffs.

## Phase 2: Lock MVP boundaries

**User focus:** Confirm stack choice and priority scope.  
**Agent role:** Orchestrator validates and stages the implementation plan.

Write a short scope statement:

- In scope: features to build now
- Out of scope: features deferred
- Success criteria: what "done" means

Record the outcome in `DECISIONS.md` before moving forward. Orchestrator will use this to guide specialists.

## Phase 3: Scaffold minimal project

**User focus:** Review and approve initial scaffold; flag any conflicts or surprises.  
**Agent role:** Implementation specialist generates only files needed for MVP per approved scope.

Orchestrator will ensure:

- No extra pages/features/components beyond scope.
- Standard tooling and libraries preferred.
- Dependencies added only when necessary and documented.

## Phase 4: Validate and document

**User focus:** Spot-check first build; approve testing and documentation.  
**Agent role:** Testing and docs specialists fill gaps and run validation.

At minimum, ensure the project has:

- Setup instructions
- Run/build/test commands
- Basic quality checks
- Updated docs for new behavior

## Helpful files in this repo

- `README.md`
- `DECISIONS.md`
- `MCP_TEMPLATE.md`
- `.github/copilot-instructions.md`
- `.github/prompts/project-kickoff.prompt.md`
- `.github/prompts/log-decision.prompt.md`
- `.github/prompts/security-review.prompt.md`
- `.github/prompts/mcp-rollout.prompt.md`
- `.github/agents/project-orchestrator.agent.md`
- `.github/agents/implementation-planner.agent.md`
- `.github/agents/testing-specialist.agent.md`
- `.github/agents/docs-specialist.agent.md`
- `.github/agents/security-specialist.agent.md`
- `.github/skills/project-bootstrap/SKILL.md`
- `.github/mcp/mcp.template.json`
