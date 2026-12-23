---
name: code-style-pass
description: Clean up local code style (comments, control flow, naming, dead code, formatting) without changing behavior. Use for readability and hygiene passes.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Files or directories to clean. Defaults to the whole repository.
    required: true
---

# Code Style & Local Hygiene Pass

## Goal
Make every file in scope readable, idiomatic, and free of dead code and comment noise. Success means identical behavior, clean linter output, and passing tests.

## Rules
### Preserve
- Runtime behavior, public APIs, error semantics, and wire/serialization formats.

### Do
#### Comments
- Use single-line comments (`//`, `#`, or the language equivalent) only. Keep a comment only if it explains:
  - Non-obvious domain logic, invariants, edge cases, ordering constraints, or complex algorithms.
  - A framework/API workaround or a spec/ticket reference.
  - A security assumption or a warning for future maintainers.
- Update kept comments so they match the final code.

#### Control Flow
- Use early returns and guard clauses. Nest at most 2–3 levels deep.
- Simplify redundant booleans (`x === true`, `!!x`) and remove unreachable branches.
- Replace non-idiomatic or error-prone constructs with standard language equivalents.
- Name a complex predicate only when the name makes the intent clearer.

#### Declarations
- Remove unused imports, functions, variables, parameters, and types, plus debug statements (`console.log`, `print`, `debugger`).
- Declare variables as close to first use as possible.
- Default to immutable bindings (`const`, `final`, `readonly`).
- Replace magic numbers and strings with named constants.

#### Formatting & Naming
- Leave mechanical formatting (indentation, quotes, import order) to the project's formatter.
- Order each file as: imports → constants/types → public API → private helpers.
- Use intent-revealing names. Single letters are allowed only for loop counters.
- Follow the language's standard style:
  - **JS/TS:** Airbnb/Standard style, `const`/`let`, `async`/`await` over promise chains.
  - **Python:** PEP 8, type hints, `snake_case`, docstrings on public APIs.
  - **Go:** `gofmt`, explicit error handling, short `camelCase` names.
  - **Java/C#:** `PascalCase`/`camelCase`, encapsulation, interface-driven design.

### Do Not
- Keep narration comments (`// increment i`, `// end if`), commented-out code, decorative banners, or docstrings that only repeat the signature.
- Hand-format code that the formatter owns.
- Change structure or architecture. That belongs in `code-design-pass`.

## Workflow
1. **Inspect:** Run the formatter, linter, typechecker, and static analysis to list violations, dead code, and unused declarations.
2. **Plan:** Group the findings by file. Flag any removal that might be used outside the codebase (e.g., reflection, public exports).
3. **Execute:** Flatten conditionals, then clean declarations and literals, then prune comments and debug statements, then normalize ordering and naming.
4. **Verify:** Re-run the formatter, linter, typechecker, and full test suite.

## Output
- Modified files with a one-line summary each.
- Pass/fail result of each verification command.
- Any kept comment whose value is unclear, with the reason you kept it.
- **Stop** and report if a check fails for reasons unrelated to the cleanup.
