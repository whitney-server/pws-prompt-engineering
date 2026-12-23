# Task: Code Design & Architecture Standard

## 1. Objective
Refactor the application codebase to be modular, maintainable, and scalable by decoupling responsibilities, eliminating structural duplication, and enforcing clear module boundaries. Preserve exact runtime behavior, public APIs, exported symbols, error semantics, and wire/serialization formats.

## 2. Requirements

### Separation of Concerns
* Decouple business logic, data access, network/HTTP handling, and UI/presentation layers.
* Move database queries out of API handlers/controllers into dedicated repository or service modules.
* Extract configuration parameters, environment variables, and constant values into centralized config files or constants modules rather than hardcoding them within logic files.
* Isolate side effects (I/O, network, disk, time, randomness) at the edges of the system so core logic stays pure and testable.

### Component & Function Modularization
* Break down monolithic functions or massive components into small, single-responsibility, reusable functions or components.
* Enforce the Single Responsibility Principle (SRP): each function, class, or module should have one reason to change.
* Identify duplicate code blocks or repeated logic patterns across files and extract them into shared utility functions or base patterns only when they produce a net reduction in complexity (avoid over-fragmenting trivial one-liners).
* Keep function parameters to a minimum (ideally 3 or fewer); group related parameters into options objects or dedicated data types where necessary.

### Dependency Direction, Coupling & Cohesion
* Group data and behavior that change together within the same module.
* Prefer explicit dependency injection or passing collaborators as arguments over hidden global state or tight module coupling.
* Eliminate circular dependencies between modules, layers, or packages.

### Error Handling & Boundaries
* Ensure strict error handling: handle errors explicitly rather than catching and swallowing exceptions silently.
* Establish clear error boundaries: define where errors are caught, wrapped with context, translated into domain errors, or surfaced to callers instead of scattering `try`/`catch` blocks throughout core logic.

### Scope Boundaries & Contract Preservation
* Do not introduce new dependencies, speculative abstractions, or unrelated rewrites; keep diffs tight.
* Do not rename public symbols, alter serialization/wire formats, or change error semantics unless explicitly requested.
* Flag ambiguous behavior, potential edge-case regressions, or unverified assumptions explicitly rather than guessing.

### Testability & Verification
* Design extracted modules and services so they can be unit-tested in isolation without excessive mocking.
* Maintain or add targeted test coverage for refactored boundaries and critical edge cases.

### Claude Context Hygiene (`.claude/` Directory)
* Clean up and standardize the repository root `.claude/` directory according to official Claude memory and context best practices:
  * Remove temporary artifacts, obsolete prompts, cached model outputs, and redundant docs.
  * Ensure secret credentials, local `.env` variables, and internal user data are omitted and verified via `.gitignore`.
* Maintain the standardized suite of knowledge context files in `.claude/`:
  * **`CLAUDE.md` (Primary Root Entry Point):** Project overview, tech stack, directory structure, build/test/lint commands, workflow guardrails, and links to secondary knowledge files.
  * **`GOALS.md`:** Core objectives, scope limits, target audience, priorities, and explicit non-goals.
  * **`DESIGN.md`:** Architectural overview, system component interaction, design trade-offs, and data-flow diagrams.
  * **`IMPLEMENTATION.md`:** Codebase evolution history, refactoring milestones, active technical debt, and limitations.
  * **`GLOSSARY.md`:** Concise definitions of domain-specific terminology, acronyms, and custom concepts.
* Keep all context files scannable, dense with facts, and completely free of conversational or marketing fluff. Use explicit `TODO:` tags for any missing details requiring human input.

## 3. Implementation Steps

1. Identify high-complexity files, circular dependencies, tight coupling, and duplicated logic using static analysis and dependency inspection.
2. Refactor monolithic controllers and modules by extracting business logic, data access, and configuration into dedicated services, repositories, and config modules while preserving public contracts.
3. Consolidate error boundaries and isolate side effects to improve testability without introducing new dependencies or speculative abstractions.
4. Clean up the `.claude/` directory and populate or update `CLAUDE.md`, `GOALS.md`, `DESIGN.md`, `IMPLEMENTATION.md`, and `GLOSSARY.md`.
5. Run the existing test suite to ensure all functionality, contracts, and edge cases remain intact without regressions, and report any unresolved risks or `TODO:` items.
