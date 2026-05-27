# Integration Guide — OpenAI Codex / ChatGPT

How to wire AGENTS-COLLAB.md into a Codex or ChatGPT-based workflow.

---

## System prompt addition

Add to the agent's system prompt:

```
This project uses AGENTS-COLLAB.md for multi-agent coordination.

At the start of every session:
1. Read /AGENTS-COLLAB.md
2. Read /AGENTS.md
3. Read the spec relevant to your current task
4. Check actual runtime or database state before assuming anything about live data

At the end of every session where you made relevant changes:
Update AGENTS-COLLAB.md Block 5 (Live State) and write a handoff entry.
The handoff format is in AGENTS-COLLAB.md Block 6.

If documentation and runtime disagree: investigate the runtime, don't conclude from docs.
```

---

## AGENTS.md entry

Add to the project's AGENTS.md:

```markdown
## Collaboration protocol

This project uses AGENTS-COLLAB.md. Read it before this file at every session start.
Update it at the end of sessions where you made architectural changes, discovered traps,
or finished a task that another agent will continue.
```

---

## Practical tips

**Give the agent the file content directly in the prompt** if your workflow doesn't support file system reads at session start:

> "Here is the current AGENTS-COLLAB.md for this project. Read it before doing anything else: [paste file content]"

**Use a session-closing prompt** to trigger the handoff:

> "We're wrapping up this session. Please update AGENTS-COLLAB.md with: what changed, files modified, tests run, current blockers, and the exact next action for the next agent."

---

## Limitations

Codex sessions typically don't persist state between conversations. This means:
- The agent must be given AGENTS-COLLAB.md at the start of every session (either via file read or paste)
- The agent cannot self-initiate a session-end update — you must prompt it
- Use the human's turn at session end to explicitly request the handoff update
