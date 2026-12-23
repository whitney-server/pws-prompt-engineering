---
name: format-readme
description: Write or rewrite README.md as a concise, developer-focused doc that ends with a copy-pasteable runbook. Use when a README is missing, bloated, or out of date.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root containing (or to contain) README.md.
    required: true
---

# Format README

## Goal
Produce a scannable `README.md` that tells a developer what the project is, how it fits together, and how to run it. Every command in it must be real and copy-pasteable.

## Rules
### Preserve
- Accurate facts from the existing README (commands, env vars, links) unless you verify that they are wrong.

### Do
#### Tone
- Write concise, direct sentences with no marketing prose.
- Keep design high-level: say which components/interfaces exist and how data flows between them, not every API.
- Point to `.claude/DESIGN.md` or other docs for deep architecture.
- Include only sections that apply to the project (e.g., skip build steps for scripts that need no build).

#### Section Order
1. **Title & one-liner:** Project name plus a single-sentence summary.
2. **Key features:** 3–6 bullets.
3. **System design diagram:** A container-level Mermaid diagram (GitHub-rendered).
4. **Prerequisites:** Minimum runtimes/tools and versions, plus the dependency install command.
5. **Configuration:** A table of essential env vars with defaults, marking which are secrets.
6. **Releases & versioning** *(optional):* How releases ship (GitHub Releases, image tags, registry) and the versioning scheme.
7. **Operational runbook** *(always last):* Copy-pasteable commands for:
   - Local setup & dev (clone, install, configure, start)
   - Testing & linting
   - Production build & run
   - Common operations (migrations, logs, cleanup)

### Do Not
- Add redundant intro headers, generic badges, or filler.
- Invent commands, versions, or env vars. Use `TODO:` when one is unknown.

## Workflow
1. **Inspect:** Read the package manifests, Dockerfiles, CI config, scripts, and existing docs to collect the real commands and env vars.
2. **Plan:** Choose which sections apply and note any missing facts.
3. **Execute:** Write the README in the section order above.
4. **Verify:** Check every runbook command against the repo (scripts exist, flags are valid). Cut redundant sections and wording.

## Output
- Updated `README.md`.
- A list of commands you could not verify, and any `TODO:` items.
- **Stop** and ask if the project's purpose or deployment target is unclear from the repo.
