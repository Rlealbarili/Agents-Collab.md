# Lifecycle Reference — DAs and Sessions

---

## Active Decision (DA) Lifecycle

A DA starts when the team makes a decision that matters operationally but hasn't been documented permanently yet. It ends when the decision is either stable enough to promote or reversed.

```
created
  │
  ├── (no code written)
  │
implementing
  │
  ├── (code in progress)
  │
implemented
  │
  ├── (code done, unit tests passing)
  │
validating
  │
  ├── (running in staging / manual smoke test)
  │
  ├──── STABLE ──────► promoted
  │                       │
  │                       └── Content moves to AGENTS.md or spec.
  │                           Pointer remains in AGENTS-COLLAB.md.
  │
  └──── REVERSED ───────► superseded
                             │
                             └── Note the replacement DA.
                                 Keep header for traceability.
```

### When to create a DA

Create a DA when:
- A significant architectural or product decision was made in a session
- The decision has not yet been written into AGENTS.md or a spec
- Another agent working on the project could violate it if they don't know about it

### When to promote a DA

Promote a DA when:
- It has been implemented and tested
- It has held through at least one validation cycle (staging run, manual test, or sprint)
- It is unlikely to change in the next few weeks

Promotion steps:
1. Copy the DA content into the appropriate place in AGENTS.md or a spec
2. In AGENTS-COLLAB.md, replace the DA body with: `Promoted to AGENTS.md on YYYY-MM-DD. See [section].`
3. Change the DA status to `promoted`
4. Do not delete the DA header — it serves as a pointer and audit trail

### When to mark a DA as superseded

Mark as superseded when:
- The rule was reversed (e.g., an architectural decision was undone)
- A new DA replaces it

Format:
```markdown
### DA-003 — [Original title]

**Status:** superseded
**Superseded by:** DA-007 on YYYY-MM-DD
**Original rule:** [One sentence summary]
```

---

## Session Lifecycle

A "session" is any continuous period of work by one agent on the project.

### Session start protocol

1. Read AGENTS-COLLAB.md (this file)
2. Read AGENTS.md
3. Read the spec relevant to your task
4. If the task touches live data: check the actual database/runtime state before assuming
5. Do not write code until steps 1–4 are complete

### Session end protocol

Decide: did you do anything that the next agent needs to know about?

**If yes** (architectural change, new DA, new trap, finished a long task):
1. Update Block 3 (Active Decisions) — add, update, or promote DAs
2. Update Block 4 (Traps) — add any new nuances discovered
3. Update Block 5 (Live State) — update phase, completed work, next actions, Go/No-Go
4. Write a handoff entry at the top of Block 5 (see `templates/handoff-block.md`)

**If no** (only read files, or made trivial self-contained fixes):
- No update needed
- Optional: update "Last updated" field if you want to signal the file is current

### Multi-agent transition

When control passes from Agent A to Agent B:

1. Agent A writes a handoff entry in Block 5
2. Agent A updates all affected DA statuses
3. Agent A adds any new traps to Block 4
4. Agent B reads the full file before starting work
5. Agent B does NOT rely on Agent A's summary alone — they check the spec and runtime independently for anything that depends on live state

---

## File Maintenance

### When the file grows too large

If AGENTS-COLLAB.md exceeds 800 lines:

1. Identify all DAs with status `promoted` or `superseded` — reduce to one-line pointers
2. Move `recent completed work` entries older than 3 sessions to AGENTS.md as historical notes
3. Review Block 4 — remove traps that are now obvious from the code (they've become tribal knowledge, not hidden knowledge)
4. Review Block 1 — prune any facts about the human that no longer affect agent behavior

### When the file goes stale

If AGENTS-COLLAB.md hasn't been updated in more than 2 weeks:

1. Set `Status: Stale` in the header
2. Do not trust Block 5 (Live State) — verify all next actions against the actual runtime
3. Treat all DAs with status `implementing` as uncertain — re-verify with code and tests
4. Update the file as part of the next session's start, not end

### When to archive the file

Archive (set `Status: Archived`) when:
- The project is concluded
- All DAs have been promoted or superseded
- No further agent sessions are expected

An archived AGENTS-COLLAB.md is read-only history.

---

## Relationship with AGENTS.md

| | AGENTS-COLLAB.md | AGENTS.md |
|---|---|---|
| **Temporal scope** | Current sprint / in-flight | Permanent / historical |
| **Stability** | Changes every session | Changes rarely |
| **Who writes it** | The current agent | The team (human + agents) |
| **What it contains** | Live DAs, current state, handoffs | Stack, test commands, conventions, completed decisions |
| **Read order** | First | Second |

Think of AGENTS-COLLAB.md as the daily standup and AGENTS.md as the architecture document. Both are necessary; neither replaces the other.
