# Bootstrap Snippet — Agent System Prompt Addition

Copy the relevant snippet below into your agent's system prompt, CLAUDE.md, or equivalent bootstrap file.

---

## Generic (any platform)

```
## Multi-agent collaboration protocol

This project uses AGENTS-COLLAB.md for live multi-agent coordination.

**At the start of every session:**
1. Read AGENTS-COLLAB.md before any other project file
2. Read AGENTS.md second
3. Read the spec relevant to your current task
4. Check real runtime/database state before assuming anything about live data

**At the end of every session where relevant changes were made:**
Update AGENTS-COLLAB.md following the Handoff Protocol in Block 6.
Minimum handoff: what changed, files modified, tests run, blockers, next action.

**Core rule:**
If documentation and runtime disagree, trust the runtime and investigate before concluding.
Do not assume the reason for a discrepancy — check git log, database counts, and live endpoints.
```

---

## Claude Code (CLAUDE.md)

Add to your project's `CLAUDE.md`:

```markdown
## Collaboration protocol

This project uses AGENTS-COLLAB.md. Read it before AGENTS.md at every session start.

At session end (when you made relevant changes): update Block 5 (Live State) and
write a handoff entry following the format in Block 6. Takes 2–5 minutes.

Reading order:
1. AGENTS-COLLAB.md — live state
2. AGENTS.md — permanent rules
3. Relevant spec
4. Runtime/DB — source of truth when in doubt
```

---

## Codex / ChatGPT (system prompt)

```
This project uses AGENTS-COLLAB.md for multi-agent coordination.
Before touching any code, read /AGENTS-COLLAB.md then /AGENTS.md.
At session end, update AGENTS-COLLAB.md Block 5 and write a handoff entry per Block 6.
If docs and runtime disagree, investigate the runtime — don't assume.
```

---

## Cursor (.cursorrules)

Add to `.cursorrules`:

```
# Multi-agent protocol
- Read AGENTS-COLLAB.md before AGENTS.md at every session start
- Update AGENTS-COLLAB.md at session end if you made relevant changes
- Handoff format is in AGENTS-COLLAB.md Block 6
- When docs and runtime disagree: check the runtime, don't conclude from docs alone
```

---

## Tips for effective bootstrap

**Be specific about what "relevant changes" means for your project.**

For example:
> "Update AGENTS-COLLAB.md at session end if you: made architectural decisions, discovered a new trap or failure mode, changed the database schema, added or removed an Active Decision, or finished a task that another agent will continue."

**Tell agents what NOT to do with the file:**
> "Do not put secrets, SQL dumps, or full log output in AGENTS-COLLAB.md."

**Set the file size expectation:**
> "Keep AGENTS-COLLAB.md under 600 lines. If it grows past 800, compact it: promote stable DAs to AGENTS.md and remove outdated state."
