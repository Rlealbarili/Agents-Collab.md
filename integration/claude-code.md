# Integration Guide — Claude Code

How to wire AGENTS-COLLAB.md into a Claude Code project.

---

## Option 1: CLAUDE.md (recommended)

Add to your project's `CLAUDE.md`:

```markdown
## Multi-agent collaboration protocol

This project uses AGENTS-COLLAB.md for live multi-agent coordination.

**Session start — read in this order:**
1. AGENTS-COLLAB.md — live state and active decisions
2. AGENTS.md — permanent rules and conventions
3. The spec relevant to your current task
4. Real runtime/database when the task touches live data

**Session end — update AGENTS-COLLAB.md when you:**
- Made an architectural decision not yet in AGENTS.md
- Discovered a non-obvious fact that could cause bugs
- Finished a task that another agent will continue
- Changed a DA status

Minimum handoff format is in AGENTS-COLLAB.md Block 6.

**Core rule:** If docs and runtime disagree, trust the runtime and investigate.
```

---

## Option 2: Memory file

If you use Claude Code's memory system, add to your project memory file:

```markdown
## AGENTS-COLLAB.md protocol

Read AGENTS-COLLAB.md before AGENTS.md at every session start.
Update it at session end when you made relevant changes.
Format spec: see AGENTS-COLLAB.md Block 6.
```

---

## Option 3: Settings hook (automatic reminder)

Add to `.claude/settings.json` to trigger a reminder at session end:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'SESSION END: Did you update AGENTS-COLLAB.md? Check Block 5 and write a handoff entry if you made relevant changes.'"
          }
        ]
      }
    ]
  }
}
```

---

## Workflow with worktrees

If you use Claude Code worktrees, AGENTS-COLLAB.md lives in the main project root. Agents working in worktrees should:

1. Read the main branch version of AGENTS-COLLAB.md at session start
2. Write their handoff to the main branch file (not the worktree copy)
3. Include the worktree branch name in the handoff entry

---

## What Claude Code does well in this protocol

- Reading the full AGENTS-COLLAB.md at session start is reliable and fast
- Writing structured handoff entries follows naturally from the template
- Updating DA statuses is straightforward when the format is explicit
- Running validation commands and reporting results fits the handoff format well

## Common failure modes

**Agent doesn't read the file at start:** Add the read instruction explicitly to CLAUDE.md. "At the very beginning of every session, before any other action, read AGENTS-COLLAB.md."

**Agent writes vague handoff:** Provide the minimum template verbatim in CLAUDE.md so the agent can copy it rather than improvise.

**File grows too large:** Set the size budget explicitly: "Keep AGENTS-COLLAB.md under 600 lines. If it exceeds this, compact it before writing new content."

**Agent promotes DAs too early:** Add to CLAUDE.md: "Only promote a DA to AGENTS.md when it has been implemented, tested, AND validated in staging or by the human. Not before."
