---
name: skill-name-in-kebab-case
description: One-line summary of what this skill does and when to invoke it.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Files, directories, or snippets to operate on.
    required: true
---

# <Skill Title>

## Goal
1–2 sentences defining the exact outcome and success criteria. No fluff.

## Rules
### Preserve
- Explicit invariants that must not change (behavior, contracts, schemas).

### Do
- Actionable, verifiable requirements grouped by concern.

### Do Not
- Hard boundaries and common failure modes to avoid.

## Workflow
1. **Inspect:** What to read, measure, or verify before making changes.
2. **Plan:** How to map rules to changes and flag conflicts.
3. **Execute:** Ordered steps to perform the work.
4. **Verify:** Checks, tests, or linters to run before finishing.

## Output
- Exact artifact structure expected (e.g., modified files/diffs, changelog, pass/fail verification, unresolved `TODO:` items).
- Stop condition or escalation rule when inputs are ambiguous or a check fails.