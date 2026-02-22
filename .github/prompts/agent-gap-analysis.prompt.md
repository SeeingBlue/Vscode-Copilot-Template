---
name: agent-gap-analysis
description: Analyze current agent coverage and recommend whether to create a new custom agent
---
Assess whether current custom agents are sufficient for the requested workflow.

Input:
- Task description
- Current agent list and responsibilities
- Known constraints (security, compliance, stack, delivery timeline)

Output:
1. Current-fit analysis (which existing agent is best, if any)
2. Coverage gaps
3. Recommendation:
   - Reuse existing agent
   - Extend existing agent
   - Create new agent
4. If creating a new agent is recommended, provide:
   - Proposed filename
   - YAML frontmatter draft
   - Prompt/body draft
   - Tool access recommendation
   - Validation checklist

Decision rule:
Recommend a new agent only when the workflow is recurring and specialized enough that prompts/skills alone are insufficient.
