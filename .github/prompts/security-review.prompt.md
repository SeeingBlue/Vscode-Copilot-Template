---
name: security-review
description: Run a focused security assessment with severity-ranked findings and remediations
---
Perform a focused security review for the selected scope.

Required output:
1. Scope reviewed
2. Findings with severity (high/medium/low)
3. Why each issue matters
4. Minimal remediation steps
5. Validation checks for each remediation
6. Residual risks and assumptions

Focus areas:
- Authentication and authorization
- Input validation and output encoding
- Secrets handling and sensitive data exposure
- Dependency and supply-chain risks
- Permissions and configuration hardening

Rules:
- Prioritize concrete, exploitable risks over speculative concerns.
- Keep recommendations incremental and practical.
- Do not fabricate vulnerabilities when evidence is insufficient.
