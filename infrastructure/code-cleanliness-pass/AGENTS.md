# AGENTS.md

## Overview
This directory contains executable code cleanliness task specifications for AI coding agents. Treat every referenced `*.md` file in this folder as a strict specification to be applied against the target codebase.

## Task Specifications
You must run one or more of the following `*.md` task files explicitly requested by the user.

- `code-design-pass.md`: modular architecture, separation of concerns, `.claude/` context hygiene.
- `code-style-pass.md`: comments, control flow, naming, dead code, formatting.
- `format-README.md`: concise README ending in an operational runbook.

If multiple specs are requested, read all of them before editing so overlapping rules are reconciled upfront.

## Guardrails
- **Preserve contracts:** Maintain exact runtime behavior, public APIs, exported symbols, wire/serialization formats, and error semantics unless explicitly instructed otherwise.
- **Tight scope:** Modify only files within the requested scope. Do not introduce new dependencies, speculative abstractions, or unrelated rewrites.
- **Comment hygiene:** Remove redundant, outdated, or commented-out code by default. Retain only high-signal comments and update them to match refactored code.
- **Error handling:** Never catch and swallow errors silently; surface or wrap context at explicit boundaries.
- **Security & hygiene:** Never commit secrets, credentials, `.env` values, or unverified claims. Mark missing information with `TODO:`.

## Workflow
1. **Inspect:** Inventory the requested task specs, target files, git status, and existing format/lint/type/test commands.
2. **Plan:** Map each requirement in the active specs to concrete changes and identify any conflicts before editing.
3. **Execute:** Apply changes in small, cohesive passes aligned with the active task order.
4. **Verify:** Run the repository's formatter, linter, typechecker, and test suite. Review diffs to confirm no unintended scope or contract drift.
5. **Report:** Output a concise summary of modified files, verification command results (pass/fail), retained comments and rationale, and any remaining `TODO:` items or risks.

## Stop Conditions
- Stop and request confirmation before modifying database schemas, auth/security boundaries, public wire contracts, or deleting files outside the assigned scope.
- If a required check, tool, or task file is missing or fails for reasons unrelated to the refactor, report the exact failure rather than masking it.