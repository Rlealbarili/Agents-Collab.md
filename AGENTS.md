# AGENTS.md — agents-collab.md repository

This repository defines the AGENTS-COLLAB.md open format. If you are an AI agent contributing to this repository, read this file before making changes.

---

## What this repository is

This is the specification repository for the `AGENTS-COLLAB.md` format — a live multi-agent collaboration protocol that complements [agents.md](https://agents.md).

The primary deliverables are:
- The format specification (`AGENTS-COLLAB.md` + `spec/`)
- Templates for adoption (`templates/`)
- Integration guides (`integration/`)
- Real-world examples (`examples/`)

---

## Repository conventions

### Files that must stay in sync

When you change the block structure in `AGENTS-COLLAB.md` (the spec), you must also update:
- `spec/format.md` (detailed reference)
- `templates/AGENTS-COLLAB.template.md` (the blank template)
- `examples/` (both examples should reflect current format)

### Block numbering

The six blocks are numbered 1–6 and their purpose is fixed:

| Block | Name | Purpose |
|---|---|---|
| 1 | The Human | Who is running this project |
| 2 | The Agents | Who is working on this project |
| 3 | Active Decisions | What rules are in-flight |
| 4 | Traps and Nuances | What must not be forgotten |
| 5 | Live State | Where the project is right now |
| 6 | Update Protocol | How to maintain this file |

Do not rename or reorder blocks without a major version bump.

### Version scheme

Format versions follow `MAJOR.MINOR`:
- `MINOR` bump: additive changes to the format (new optional fields, clarified guidance)
- `MAJOR` bump: breaking changes to block structure or required fields

The current version is in `AGENTS-COLLAB.md` header and in `CHANGELOG.md`.

### Writing style

- Plain English. No marketing language.
- Imperative mood in protocol sections ("Write a handoff entry." not "You should write...")
- Short sentences. If a sentence has more than two clauses, split it.
- Examples are always better than abstract descriptions.

---

## Development

This is a documentation-only repository. There is no build step, no tests, and no CI.

To contribute:
1. Fork the repo
2. Make changes following the conventions above
3. Open a PR with a clear description of what changed and why

---

## What NOT to change

- The core purpose of each block (their meaning is stable)
- The MIT license
- The relationship between this format and agents.md (complement, not replace)
