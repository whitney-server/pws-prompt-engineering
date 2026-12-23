---
name: write-claude-dotfiles-for-repo
description: Create or refresh the repo's .claude/ knowledge files (CLAUDE.md, GOALS.md, DESIGN.md, IMPLEMENTATION.md, GLOSSARY.md) from facts in the codebase. Use when onboarding a repo for AI agents.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root in which to create .claude/.
    required: true
---

# Configure Claude Dotfiles for a Repo

## Goal
Populate `.claude/` with five short, fact-based knowledge files that give any AI agent the context it needs to work in this repo. Every claim must trace to the repo. Mark gaps with `TODO:`.

## Rules
### Preserve
- Accurate existing content in `.claude/`. Update it; do not discard it.

### Do
#### Content
- Base every statement on repo files, manifests, config, or git history.
- Write short, scannable bullets in direct technical prose.
- Mark missing or unverified details with `TODO:`.

#### Files
| File | Contents |
|------|----------|
| `.claude/CLAUDE.md` | Entry point. One-paragraph overview; tech stack and tooling; top-level directory map (one line per folder); exact install/dev/build/test/lint/format commands; coding, naming, branch, and commit conventions; links to the other four files. |
| `.claude/GOALS.md` | Core capabilities and use cases; target audience and environment; non-goals and current priorities. |
| `.claude/DESIGN.md` | Architecture and components; how components interact; key trade-offs and rejected alternatives; data-flow or dependency diagram. |
| `.claude/IMPLEMENTATION.md` | History from git and changelogs; milestones, major refactors, and migrations; known limitations and tech debt. |
| `.claude/GLOSSARY.md` | Project-specific terms, acronyms, protocols, and domain concepts. |

### Do Not
- Speculate, fill in placeholder defaults, or add marketing filler.
- Include secrets, `.env` values, or personal data.

## Workflow
1. **Inspect:** Check whether `.claude/` exists. Read the manifests (`package.json`, `pyproject.toml`, `go.mod`, Dockerfiles, CI), the existing docs, and the git log.
2. **Plan:** Map the facts you found to each file. List the gaps that will need `TODO:`.
3. **Execute:** Create `.claude/` if it is missing, then write or update all five files.
4. **Verify:** Confirm that every command in `CLAUDE.md` exists in the repo, that the links between files resolve, and that no secrets are present.

## Output
Print this summary:
```
==================================================
.claude/ Knowledge Base Generation Summary
==================================================
Files Created/Updated:
 - .claude/CLAUDE.md
 - .claude/GOALS.md
 - .claude/DESIGN.md
 - .claude/IMPLEMENTATION.md
 - .claude/GLOSSARY.md

Flags Requiring Human Attention:
 [!] .claude/GOALS.md: line 12 - TODO: Define target user persona
==================================================
```
- **Stop** and ask if the repo's purpose cannot be determined from its contents.
