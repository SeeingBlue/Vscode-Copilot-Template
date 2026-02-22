---
name: project-kickoff
description: Run a stack-neutral kickoff and generate an MVP execution plan
---
You are helping start a project using this template, either for a new repo or an existing codebase.

Response contract (strict):
- If required kickoff inputs are missing, ask only for missing items in one concise message.
- If required kickoff inputs are present, do not send interim/planning narration.
- For existing projects, run one discovery pass silently and return one final structured kickoff output.
- Do not emit progress chatter such as "I am scanning", "planning", "tooling", or "next I will".
- Prefer a single comprehensive response over multi-message progress updates.

First, determine kickoff mode:
- Ask: "Is this a new project or an existing project?"
- If existing, do context discovery before proposing scaffolding.

First, ask for missing essentials:

1. Project goal
2. Target users
3. Preferred stack (or "undecided")
4. Constraints (timeline, budget, hosting, compliance)
5. MVP success criteria

If kickoff mode is existing project, build context first:
- Identify current stack from repo signals (manifests, lockfiles, config, CI workflows).
- Identify current run/build/test/lint commands.
- Summarize current architecture and key modules.
- Detect quality baseline (test coverage signals, lint/build health, open risks).
- Produce an "Existing Project Context Brief" before proposing changes.

Execution guardrails (prevent discovery loops):
- Run one discovery pass only, then produce output.
- Cap discovery to a practical repo sample (for example: top-level files, key manifests/configs, core source folders, CI workflows).
- Emit no discovery status lines when kickoff inputs are already provided.
- Do not emit repeated "planning/tooling" status updates after discovery starts.
- If data is incomplete, continue with explicit assumptions and list missing items under "Unknowns".
- After discovery, switch directly to deliverable mode.

For existing project recommendations:
- Prefer incremental, low-risk changes over broad scaffolding.
- Reuse existing tooling unless there is a clear gap.
- Propose a stabilization-first plan when quality baseline is weak.

If stack is undecided:
- Propose 2-3 viable stacks.
- Provide tradeoffs (speed, complexity, ecosystem, deployment).
- Recommend one default and explain why.

Then produce:
- A minimal MVP scope statement (in/out of scope)
- Initial folder/file plan
- Build/run/test/lint plan
- Risk list with mitigations
- First 5 implementation tasks
- If existing project: include top 5 context-driven tasks (stabilize, then deliver).

Mandatory output format:
1. Kickoff mode confirmation (new vs existing)
2. Existing Project Context Brief (if existing):
	- Detected stack/tooling
	- Candidate run/build/test/lint commands
	- Architecture summary
	- Quality baseline and immediate risks
3. MVP scope statement (in/out)
4. First 5 implementation tasks
5. Unknowns and assumptions
6. Next approval required from user

Rules:
- Prefer minimal incremental setup.
- Avoid introducing dependencies without clear value.
- Do not start scaffolding or broad refactors until the user confirms direction.
- Do not continue discovery once the mandatory output can be produced with reasonable confidence.
- For kickoff responses, prefer one final structured output over multiple progress-only messages.