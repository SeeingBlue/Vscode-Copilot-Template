# Copilot Starter Template: Agent-First, Low-Interaction Project Launcher

This repository is intentionally stack-agnostic and optimized for AI-assisted development.

Use it as a launchpad for new projects: AI agents (via Copilot) handle planning, implementation, testing, and documentation through guided, low-interaction workflows. You make critical decisions (stack, scope, security); the agents do the repetitive work.

## What is already set up

- Repository-wide instructions: `.github/copilot-instructions.md`
- Path-specific instructions example: `.github/instructions/tests.instructions.md`
- Reusable prompt files: `.github/prompts/*.prompt.md`
- Custom agent profiles: `.github/agents/*.agent.md`
  - Includes a central coordinator: `.github/agents/project-orchestrator.agent.md`
  - Includes specialists: `implementation-planner`, `testing-specialist`, `docs-specialist`, `security-specialist`
- Skills: `.github/skills/*/SKILL.md`
- Agent guardrails:
  - `.github/workflows/copilot-setup-steps.yml`
  - `.github/hooks/hooks.json`
  - `AGENTS.md`

## Quick start for the next user

**Step 0: Set up GitHub (recommended)**
- Create a new GitHub repository and clone this template into it.
- This enables agent automation: issues, PRs, workflow tracking, and deployments.
- Agents will use GitHub for project management and progress tracking.

**Steps 1-5: Agent-guided development**

1. Open Copilot Chat in your repo.
2. Select the `project-orchestrator` custom agent (the central coordinator).
3. Run `/project-kickoff` and confirm mode: new project or existing project adoption.
4. If existing project, review the generated context brief first; if new project, review stack/scope proposal.
5. Approve key decisions (mode, stack/direction, scope, security review); orchestrator executes the rest.

All specialist work (implementation, testing, docs, security) is handled via orchestrator delegation. Minimal user interaction required.

**GitHub integration:**
- Agents automatically create issues for blockers and decisions.
- Agents can open PRs for proposed changes (requires your approval).
- Agents monitor CI/CD workflows and react to status changes.

## Suggested first prompts

- `/project-kickoff`
- `/onboarding-plan`
- `/review-code`
- `/generate-tests`
- `/log-decision`
- `/agent-gap-analysis`
- `/security-review`
- `/mcp-rollout`

## Project memory

- Capture major choices in `DECISIONS.md` to keep future sessions consistent.
- Add one entry per significant decision and mark superseded choices when direction changes.

## MCP starter kit

- Adoption guide: `MCP_TEMPLATE.md`
- Config templates: `.github/mcp/`
- Rollout prompt: `/mcp-rollout`

## Customization checklist

- Replace template files:
  - `.github/agents/template.agent.md`
  - `.github/instructions/template.instructions.md`
  - `.github/prompts/template.prompt.md`
  - `.github/skills/template/SKILL.md`
- Add stack-specific setup steps to `.github/workflows/copilot-setup-steps.yml`.
- Expand `.github/hooks/hooks.json` with real checks once your stack is chosen.

## Goal

Keep this template minimal, portable, and easy to adapt.
