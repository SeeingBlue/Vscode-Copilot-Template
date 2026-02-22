# Decisions Log

Use this file to capture major project decisions so future contributors and AI agents can follow context without guesswork.

## How to use

- Add a new entry whenever you make a significant product, architecture, tooling, or process decision.
- Keep entries short and specific.
- If a decision changes later, add a new entry and mark the old one as superseded.

## Decision template

## [DEC-000] Title
- Date: YYYY-MM-DD
- Status: proposed | accepted | superseded
- Owner: @name
- Context:
  - What problem are we solving?
  - What constraints matter?
- Decision:
  - What did we choose?
- Rationale:
  - Why this option over alternatives?
- Consequences:
  - Benefits
  - Tradeoffs / risks
- Alternatives considered:
  - Option A
  - Option B
- Validation:
  - How will we know this was a good decision?
- Supersedes: DEC-xxx (optional)

---

## [DEC-001] Initial project kickoff flow
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - This repository is intended as a stack-neutral starter template.
  - New users need a repeatable first-session workflow.
- Decision:
  - Use a decision-first flow: goals and constraints first, then stack choice, then minimal MVP scaffolding.
- Rationale:
  - Avoids premature scaffolding and keeps the template adaptable.
- Consequences:
  - Benefits: lower rework and clearer handoff for humans and agents.
  - Tradeoffs / risks: slightly more upfront planning before code generation.
- Alternatives considered:
  - Immediate scaffolding from a guessed stack.
  - Leaving kickoff unstructured.
- Validation:
  - First sessions produce explicit scope, stack choice, and a clear initial task plan.

---

## [DEC-002] MCP rollout starts with read-only toolsets
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - This template supports MCP adoption but must remain safe and portable across unknown future projects.
  - Early MCP rollouts carry risk if write-capable tools are enabled too broadly.
- Decision:
  - Start MCP integrations with read-only toolsets by default.
  - Expand to write-capable tools only after scoped validation and explicit decision logging.
- Rationale:
  - Read-only-first reduces blast radius while still proving workflow value.
  - It aligns with least-privilege and staged rollout practices.
- Consequences:
  - Benefits: safer adoption path, easier review, lower accidental-change risk.
  - Tradeoffs / risks: some workflows require later permission expansion.
- Alternatives considered:
  - Enable full read/write tools from day one.
  - Avoid MCP entirely until stack selection.
- Validation:
  - At least one successful read-only workflow is executed and documented before expanding permissions.

---

## [DEC-003] MCP write access is phase-2 and scoped
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - Some MCP workflows eventually require write operations.
  - Unscoped write access increases operational and security risk.
- Decision:
  - Provide a phase-2 write-enabled template that is used only after read-only validation.
  - Keep write-capable tools scoped to orchestrated flows and explicitly approved specialist tasks.
- Rationale:
  - Enables practical automation while preserving least-privilege guardrails.
  - Keeps rollout incremental and auditable.
- Consequences:
  - Benefits: safer expansion path for higher-value automations.
  - Tradeoffs / risks: extra governance and review steps before full capability use.
- Alternatives considered:
  - Permanently read-only MCP usage.
  - Immediate broad write access.
- Validation:
  - Phase-2 rollout demonstrates successful write workflow with documented rollback and risk review.

---

## [DEC-004] Agent-first, low-interaction project development
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - New users should be able to start projects quickly using AI agents and Copilot, not manual scaffolding.
  - Minimal user interaction is preferred, but explicit checkpoints are required for stack choice, security decisions, and scope changes.
- Decision:
  - Optimize all workflows to be agent-driven via the `project-orchestrator` and delegated specialists.
  - Use prompts, skills, and instructions to guide agents through repeatable patterns.
  - Surface checkpoints only at critical gates (stack confirmation, scope lock, security review).
- Rationale:
  - Reduces friction for new projects while maintaining governance and safety.
  - Leverages Copilot's strengths (context reasoning, pattern matching) instead of fighting them.
- Consequences:
  - Benefits: faster project startup, less repetitive manual work, consistent AI-assisted workflows.
  - Tradeoffs / risks: user must trust agent judgment at decision gates; requires excellent onboarding and rollback docs.
- Alternatives considered:
  - User-driven (manual) scaffolding with optional AI help.
  - Full automation with no user checkpoints (too risky).
- Validation:
  - New users can start a project and reach first working build with fewer than 5 explicit user decisions.
  - All critical decisions are logged and reversible.
  - Agents delegate appropriately and surface conflicts for human review.

---

## [DEC-005] Orchestrator can autonomously create new specialist agents
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - Project workflows evolve; recurring patterns emerge that existing agents don't efficiently cover.
  - Manual agent creation requires user intervention and delays automation.
  - The orchestrator has broad tool access and can programmatically create new agent definitions.
- Decision:
  - Enable the orchestrator to autonomously detect recurring workflows and create new `.agent.md` files in `.github/agents/`.
  - After creation, stage a git commit for user review (do not auto-push).
  - Require explicit user approval before merging new agents into main workflow.
- Rationale:
  - Keeps the agent ecosystem responsive to project needs without manual scaffolding.
  - Staged commits preserve governance; users can review and validate before adoption.
  - Reduces friction when genuinely new specialist domains emerge.
- Consequences:
  - Benefits: dynamic agent ecosystem, responsive workflow optimization, lower manual bottlenecks.
  - Tradeoffs / risks: new agents may not be initially tuned; requires clear validation and rollback policy.
- Alternatives considered:
  - Manual agent creation only (slower, higher user load).
  - No agent creation (static ecosystem, reduced adaptability).
- Validation:
  - Orchestrator can detect a recurring workflow pattern (min. 2-3 similar tasks).
  - New agent is created with a draft `.agent.md` in `.github/agents/`.
  - Commit is staged with clear description and agent rationale.
  - User reviews and approves before merge.
  - New agent is tested on the workflow it was created for before broader use.
- Requirements:
  - Orchestrator must have file-write and git-commit tools enabled (phase-2 MCP or equivalent).
  - Clear detection heuristic for "recurring pattern" (documented in orchestrator instructions).
  - Rollback workflow documented (how to remove/disable an agent safely).
  - New agents inherit security scoping: `disable-model-invocation: true` by default unless explicitly enabled.

---

## [DEC-006] Default to GitHub repositories for enhanced agent capabilities
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - Git support alone enables commits and branches; GitHub adds API-driven workflow automation.
  - Agents can leverage GitHub issues, pull requests, workflows, and actions for higher-value automation.
  - GitHub is the de facto standard for open-source and collaborative development.
- Decision:
  - Encourage all projects initialized with this template to use GitHub repositories by default.
  - Provide GitHub MCP server configuration and example workflows for agents.
  - Enable orchestrator and specialists to create issues, PRs, manage deployments, and trigger actions.
- Rationale:
  - Unlocks agent abilities: auto-create issues from detected problems, open PR review workflows, trigger CI/CD, track project progress.
  - GitHub integration is orthogonal to stack choice; works with any tech stack.
  - Reduces manual administrative work; agents can manage project lifecycle.
- Consequences:
  - Benefits: richer automation, better collab workflows, unified project tracking, native webhook support.
  - Tradeoffs / risks: requires GitHub account and repository setup; adds external dependency; rate-limit considerations.
- Alternatives considered:
  - Support multiple Git platforms (GitLab, Gitea) from start (complexity).
  - Git-only (no GitHub integration).
- Validation:
  - Orchestrator can create and manage GitHub issues and PRs within same session.
  - At least one automated workflow (e.g., auto-create issue on validation failure) is executed.
  - Agents can read GitHub actions logs and react to deployment status.
- Implementation:
  - Phase-1: Provide GitHub MCP server config in `.github/mcp/`.
  - Phase-2: Enable orchestrator API calls for issue creation, PR management.
  - Phase-3 (future): Add GitHub Actions workflow templates for CI/CD automation.

---

## [DEC-007] Kickoff supports both new and existing projects
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - The template may be used to launch greenfield projects or adopted into existing codebases.
  - Existing projects require context discovery before planning/scaffolding to avoid risky or redundant changes.
- Decision:
  - Require kickoff mode selection at session start: `new project` vs `existing project adoption`.
  - For existing projects, run a context discovery phase first (stack, commands, architecture, quality baseline, risk hotspots).
  - Do not scaffold or broad-refactor existing projects before a reviewed context brief.
- Rationale:
  - Prevents context-blind changes in mature codebases.
  - Preserves low-interaction UX while improving precision and safety for existing repos.
- Consequences:
  - Benefits: better planning quality, lower regression risk, improved adoption in real-world repos.
  - Tradeoffs / risks: adds a short discovery step before implementation.
- Alternatives considered:
  - Keep kickoff greenfield-only.
  - Treat existing projects the same as blank templates.
- Validation:
  - Existing project kickoff outputs an "Existing Project Context Brief" before implementation tasks.
  - Initial plan references discovered commands, architecture boundaries, and risks.

---

## [DEC-008] Kickoff discovery must terminate with deliverables
- Date: 2026-02-22
- Status: accepted
- Owner: @flank
- Context:
  - Existing-project kickoff can drift into repeated "planning/tooling" narration without producing output.
  - Users need a predictable context brief and action plan quickly.
- Decision:
  - Enforce a single-pass discovery model for kickoff context gathering.
  - Require mandatory deliverable output immediately after discovery.
  - If evidence is incomplete, continue with explicit assumptions and an "Unknowns" section rather than extending discovery loops.
- Rationale:
  - Prevents analysis paralysis and improves user trust in agent progress.
  - Preserves low-interaction behavior while maintaining safe, context-aware recommendations.
- Consequences:
  - Benefits: faster time-to-plan, clearer handoff, reduced chat noise.
  - Tradeoffs / risks: some deep edge cases may be deferred to follow-up discovery tasks.
- Alternatives considered:
  - Allow unrestricted iterative discovery.
  - Require complete certainty before producing kickoff output.
- Validation:
  - Kickoff produces required sections after one discovery pass:
    - mode confirmation
    - existing project context brief (when applicable)
    - MVP scope
    - first 5 tasks
    - unknowns and assumptions
    - next approval required
