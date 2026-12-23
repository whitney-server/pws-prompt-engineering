---
name: code-design-pass
description: Refactor a codebase for modular architecture (separated layers, single-responsibility units, clean dependencies) without changing behavior. Use when code is tangled, duplicated, or hard to test.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Files or directories to refactor. Defaults to the whole repository.
    required: true
---

# Code Design & Architecture Pass

## Goal
Restructure the code so that each module has one job, dependencies point in one direction, and core logic can be tested on its own. Success means the same behavior, a smaller and more modular structure, and all existing tests still passing.

## Rules
### Preserve
- Runtime behavior, public APIs, exported symbols, error semantics, and wire/serialization formats.
- Existing dependencies. Add no new packages.

### Do
#### Separation of Concerns
- Split business logic, data access, network/HTTP handling, and presentation into separate layers.
- Move database queries out of handlers/controllers into repository or service modules.
- Move hardcoded config, env vars, and constants into a central config/constants module.
- Keep side effects (I/O, network, disk, time, randomness) at the edges so core logic stays pure.

#### Modularity
- Break large functions/components into small single-responsibility units (one reason to change).
- Extract duplicated logic into shared helpers only when it reduces total complexity.
- Keep function parameters to 3 or fewer; group related ones into an options object or type.

#### Coupling & Dependencies
- Keep data and the behavior that changes with it in the same module.
- Pass collaborators in as arguments (dependency injection) instead of using hidden globals.
- Remove circular dependencies between modules, layers, and packages.

#### Error Boundaries
- Handle errors explicitly; never swallow them.
- Catch, wrap with context, or translate errors at defined boundaries, not throughout core logic.

#### Testability
- Make extracted modules unit-testable without heavy mocking.
- Keep or add targeted tests for refactored boundaries and critical edge cases.

#### `.claude/` Context Files
- Remove stale prompts, cached outputs, temp files, and redundant docs from `.claude/`.
- Confirm that `.gitignore` excludes secrets, `.env` values, and user data.
- Keep these files current, factual, and free of fluff: `CLAUDE.md` (entry point: overview, stack, layout, commands, guardrails, links), `GOALS.md`, `DESIGN.md`, `IMPLEMENTATION.md`, `GLOSSARY.md`.
- Mark missing details with `TODO:`.

### Do Not
- Add speculative abstractions, unrelated rewrites, or new dependencies.
- Rename public symbols or change serialization/error contracts unless the user asks for it.
- Over-fragment trivial one-liners into helpers.
- Guess at ambiguous behavior. Flag it instead.

## Workflow
1. **Inspect:** Find high-complexity files, circular dependencies, tight coupling, and duplication with static analysis and dependency inspection. Note the test/lint commands.
2. **Plan:** Map each finding to a specific extraction or move. Flag any change that could touch a public contract.
3. **Execute:** Extract logic, data access, and config into dedicated modules. Consolidate error boundaries. Isolate side effects. Update `.claude/` files.
4. **Verify:** Run the formatter, linter, typechecker, and full test suite. Review the diff for contract drift or out-of-scope edits.

## Output
- Modified files, with a short summary per file of what was extracted or moved.
- Pass/fail result of each verification command.
- Unresolved risks and `TODO:` items.
- **Stop** and ask before you change DB schemas, auth/security boundaries, or public wire contracts, or if tests fail for reasons unrelated to the refactor.
