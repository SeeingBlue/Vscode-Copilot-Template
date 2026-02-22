---
name: mcp-rollout
description: Plan and stage an MCP integration with governance, validation, and rollback
---
Create a staged MCP rollout plan for this repository.

Inputs to gather first:
1. Workflow we want to improve
2. Candidate MCP server(s)
3. Required tools/actions
4. Security/compliance constraints
5. Environments (IDE, GitHub, CLI)

Output must include:
- Scope and success criteria
- Minimal server/tool configuration strategy
- Secrets and identity plan (least privilege)
- Validation plan (happy path + failure path)
- Rollback plan
- Documentation updates required
- Decision log entry draft for `DECISIONS.md`

Rules:
- Start with smallest viable integration.
- Prefer read-only or low-risk tools first.
- Escalate tool permissions only after validation.
