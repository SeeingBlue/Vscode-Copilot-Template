---
name: project-kickoff
description: Run a stack-neutral kickoff and generate an MVP execution plan
---
You are helping start a project using this template, either for a new repo or an existing codebase.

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

Rules:
- Prefer minimal incremental setup.
- Avoid introducing dependencies without clear value.
- Do not start scaffolding or broad refactors until the user confirms direction.