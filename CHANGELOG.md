# CHANGELOG

## v1.0 — 2025-06-01

Initial release of the AGENTS-COLLAB.md format.

### Format

- Defined the six-block structure (Human, Agents, Active Decisions, Traps, Live State, Update Protocol)
- Defined the Active Decision lifecycle (created → implementing → implemented → validating → promoted / superseded)
- Defined minimum handoff format
- Defined file size budget (target 400–600 lines, max 800)

### Repository

- README with purpose, quick start, and relationship to agents.md
- AGENTS-COLLAB.md (the format spec, meta-example)
- AGENTS.md (agents.md file for this repo itself)
- `spec/format.md` — block-by-block reference
- `spec/lifecycle.md` — DA lifecycle and session protocol
- `templates/AGENTS-COLLAB.template.md` — blank template
- `templates/bootstrap-snippet.md` — agent system prompt additions
- `templates/handoff-block.md` — handoff format reference
- `examples/full-example.md` — realistic multi-agent example
- `examples/minimal-example.md` — solo developer example
- `integration/claude-code.md` — Claude Code integration
- `integration/codex.md` — Codex/ChatGPT integration
- `integration/cursor.md` — Cursor/IDE integration

---

## Versioning

Format versions follow `MAJOR.MINOR`:
- `MINOR` bump: additive changes (new optional fields, clarified guidance, new examples)
- `MAJOR` bump: breaking changes to block structure or required fields

Changes are documented here before they appear in the spec files.
