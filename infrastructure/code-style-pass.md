# Task: Code Style & Local Hygiene Standard

## 1. Objective
Standardize local syntax, formatting, naming, and comment hygiene across the codebase so every file is readable, idiomatic, and free of dead code or noise. Preserve exact runtime behavior, public APIs, error semantics, and wire/serialization formats.

## 2. Requirements

### Comment Hygiene
* Remove obvious, redundant, outdated, or narration comments (e.g., commenting what a line plainly states, such as `// increment i`, or marking `end if`).
* Delete commented-out code blocks; rely on Git history for code retrieval instead.
* Delete decorative banners, ASCII dividers, and boilerplate docstrings that merely repeat function signatures.
* Restrict comments strictly to **single-line comments** (`//`, `#`, or the language equivalent) explaining:
  * Non-obvious domain logic, invariants, edge cases, ordering constraints, or conceptually complex algorithms.
  * Workarounds for framework edge cases, external API quirks, or spec/ticket references.
  * Essential context, security assumptions, or warnings for future maintainers.
* Update any retained comments so they accurately reflect the refactored code.

### Control Flow & Syntax Hygiene
* Enforce early returns and guard clauses to eliminate deeply nested `if-else` blocks (aim for a maximum nesting depth of 2–3 levels).
* Eliminate redundant boolean expressions (e.g., `if (x === true)`, double negations) and unreachable or dead branches.
* Replace verbose, error-prone, or non-idiomatic constructs with standard equivalents for the language.
* Simplify complex inline predicates into named boolean variables or helpers only when they clarify intent.

### Declarations, Scoping & Immutability
* Remove unused imports, dead functions, unreferenced variables, unused parameters, unused types, and leftover debugging statements (`console.log`, `print`, `debugger`).
* Narrow variable scopes as close to their first use as the language allows.
* Default to immutable bindings (`const`, `final`, `readonly`) unless reassignment or mutation is required.
* Replace unexplained inline literals (magic numbers and strings) with named constants.

### Formatting, Ordering & Language Guidelines
* Defer mechanical formatting (indentation, line length, semicolons, quotes, import sorting) to the project's automated formatter rather than manual edits.
* Standardize file-level ordering (e.g., imports → constants/types → exported/public APIs → private helpers).
* Enforce clear, intent-revealing variable and function names (avoid single-letter names except in standard loop counters).
* Adhere strictly to the standard style guide and idiomatic patterns of the primary language:
  * **JavaScript / TypeScript:** Standard JS / Airbnb style guide, consistent `const`/`let` usage, early returns, `async`/`await` over raw promise chains.
  * **Python:** PEP 8 compliance, explicit typing hints, `snake_case` naming, clear docstrings for public APIs.
  * **Go:** Standard `gofmt` style, explicit error handling, short `camelCase` variable names.
  * **Java / C#:** Standard `PascalCase`/`camelCase` conventions, object-oriented encapsulation, interface-driven design.

## 3. Implementation Steps

1. Run the project's automated formatter, linter, typechecker, and static analysis tools to identify style violations, dead code, and unused declarations.
2. Flatten deeply nested conditionals, remove redundant boolean checks, and clean up scoping and magic literals in modified files.
3. Prune low-signal comments, decorative dividers, boilerplate docstrings, commented-out code, and debug statements; reconcile any retained comments with the final code.
4. Normalize file-level ordering and naming conventions to match repository and language standards.
5. Run the existing test suite to confirm exact runtime behavior is preserved without regressions.
