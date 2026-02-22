---
name: generate-tests
description: Generate targeted tests for selected code
---
Generate tests for the selected code with minimal but meaningful coverage.

Requirements:
- Include happy path, edge cases, and one failure case.
- Follow existing test framework and conventions in this repository.
- Keep tests deterministic and avoid external network calls.
- Add setup helpers only if reused by at least two tests.

If there is no existing test framework, propose the lightest setup first, then stop for confirmation before installing anything.