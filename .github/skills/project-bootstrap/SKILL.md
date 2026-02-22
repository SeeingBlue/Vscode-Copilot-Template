---
name: project-bootstrap
description: Helps initialize a new project from an empty repository with practical MVP defaults
license: MIT
---
Use this skill when the repository is empty or lacks baseline project structure.

Goals:
- Propose a minimal project layout appropriate for the requested stack.
- Generate initial scripts/tasks for run, test, lint, and build when applicable.
- Create concise setup and usage documentation.
- Keep choices conservative and easy to replace.

Workflow:
1. Confirm target language/framework from prompt context.
2. If unspecified, propose 2-3 simple options with tradeoffs.
3. Scaffold only required files for MVP.
4. Add validation instructions and next steps.

Quality rules:
- Prefer standard tooling over custom scripts.
- Include error handling and input validation in starter code.
- Avoid dead code and speculative architecture.
- Keep files readable and easy for future AI agents to extend.

Example prompts:
- "Use /project-bootstrap to create a minimal Python CLI template."
- "Use /project-bootstrap to set up a lightweight Node API MVP."
- "Use /project-bootstrap to initialize a frontend app with tests and linting."