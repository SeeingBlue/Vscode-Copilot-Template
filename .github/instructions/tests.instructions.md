---
description: Guidance for creating or updating tests
applyTo: "**/*{test,spec}.*"
---
When working in test files:

- Prefer deterministic tests that avoid timing and network flakiness.
- Cover happy path, edge cases, and at least one failure path.
- Keep fixtures small and local to each test module unless shared setup is clearly beneficial.
- Name test cases in behavior-focused language.
- Avoid over-mocking; prefer realistic boundaries and lightweight fakes.
- Keep each test focused on one behavior.
