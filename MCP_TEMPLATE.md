# MCP Template (Stack-Neutral)

This document helps you introduce Model Context Protocol (MCP) safely and incrementally.

## Goal

Use MCP to extend Copilot with external tools and context while keeping security and governance tight.

## Recommended rollout

### Phase 1: Define outcomes

Pick 1-2 concrete workflows where MCP will save time, for example:
- Cross-tool issue-to-code execution
- Security or operations context during implementation
- Documentation sync from external systems

Success metrics:
- Fewer manual context switches
- Faster task completion
- Fewer missing-context mistakes

### Phase 2: Start with minimal scope

- Enable only the MCP server(s) needed for chosen workflows.
- Restrict available tools to the minimum set required.
- Route MCP usage through `project-orchestrator` first.

### Phase 3: Add governance

- Apply least-privilege principles to all tokens and identities.
- Use repository/environment secrets for credentials.
- Define allowlists for outbound endpoints and tool access.
- Keep an audit trail in `DECISIONS.md` for each MCP addition.

### Phase 4: Validate and expand

For each MCP integration:
- Verify one happy path workflow
- Verify one failure path workflow
- Document rollback steps
- Record residual risks

If stable, expand to additional workflows.

## Security checklist

- [ ] Secrets are stored securely (never hardcoded).
- [ ] Tokens have least privilege.
- [ ] Tool access is explicitly scoped.
- [ ] High-risk actions require review/approval.
- [ ] Failure behavior is understood and documented.

## Suggested process for adding an MCP server

1. Capture intent in `DECISIONS.md`.
2. Add or update the template config in `.github/mcp/mcp.template.json`.
3. Validate in a sandbox workflow.
4. Update onboarding docs (`README.md`, `START_HERE.md`) if behavior changes.
5. Add a reusable prompt or specialist guidance if the workflow is recurring.

## Template progression

1. Start with `.github/mcp/read-only.example.json`.
2. After successful validation, move to `.github/mcp/write-enabled.example.json` for scoped write operations.
3. Keep high-impact tools routed through `project-orchestrator` and documented in `DECISIONS.md`.

## Notes

- MCP setup details differ by environment (GitHub, IDE, CLI).
- Keep this repository stack-neutral by documenting patterns and constraints, not stack-specific commands.
