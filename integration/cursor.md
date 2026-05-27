# Integration Guide — Cursor and IDE Agents

How to wire AGENTS-COLLAB.md into Cursor, Windsurf, or other IDE-based agents.

---

## .cursorrules

Add to `.cursorrules` at the project root:

```
# Multi-agent collaboration protocol
# This project uses AGENTS-COLLAB.md for live multi-agent coordination.

## Session start (mandatory)
- Read AGENTS-COLLAB.md before any other project file
- Read AGENTS.md second
- Read the spec for your current task
- Check real runtime/DB state when touching live data

## Session end (when you made relevant changes)
- Update AGENTS-COLLAB.md Block 5 (Live State)
- Write a handoff entry (format is in Block 6)
- Update DA statuses that changed

## Core rule
If docs and runtime disagree: investigate the runtime, don't assume.

## What triggers a handoff entry
- Architectural or product decision made
- Non-obvious trap or failure mode discovered
- Task finished that another agent will continue
- DA status changed
```

---

## Windsurf / other IDE agents

Most IDE agents respect a `.windsurfrules`, `.aider-collab.md`, or similar file at the project root. Add the same content as the `.cursorrules` section above, adapted to your agent's filename convention.

---

## Tips

**Pin AGENTS-COLLAB.md in the context** if your agent supports pinned files. This ensures the live state is always in context without requiring the agent to explicitly open the file.

**Use the file as a checklist reminder** at the end of sessions — the Go/No-Go table in Block 5 is especially useful before committing or deploying.

**Keep the file in git** — agents that read from the file system will automatically get the latest state when another agent updates and commits it.
