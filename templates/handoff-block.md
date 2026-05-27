# Handoff Block Template

Use this at the end of every session where you made changes that the next agent needs to know about.
Copy the block below into `AGENTS-COLLAB.md` Block 5 (Live State).

---

## Minimum handoff (always required)

```markdown
### Handoff — YYYY-MM-DD — [Your agent name]

**What changed:**
- [Brief description of what was implemented, decided, or discovered]
- [Another change]

**Files modified:**
- `path/to/file.js` — [what changed]
- `path/to/other.py` — [what changed]

**Tests / commands run:**
- `[command]` → [result: passed / failed / N/A]

**Runtime state:**
[Any relevant counts, server status, or observable behavior. Skip if not applicable.]

**Blockers:**
[What is preventing progress right now. "None" is a valid answer.]

**Next action:**
[Exactly what the next agent should do first. One sentence, specific enough to start without questions.]
```

---

## Extended handoff (use when the session was complex or involved multiple components)

```markdown
### Handoff — YYYY-MM-DD — [Your agent name]

#### Summary
[2–4 sentence summary of what happened this session.]

#### Completed
- [Task 1 — done]
- [Task 2 — done]
- [Decision DA-NNN taken]

#### In progress / partial
- [Task started but not finished — what remains]
- [Investigation opened — what was found so far]

#### Files modified
- `path/to/file.js` — [what changed and why]
- `path/to/other.py` — [what changed and why]

#### Tests / validation
- `npm run test:unit` → passed (32 tests)
- `npm run test:integration` → 1 failing (known issue, see DA-NNN)
- Manual smoke test: [what was tested and what was observed]

#### Database / runtime state
- Table X: N rows (expected N)
- Endpoint Y: responding 200 with correct payload
- [Any other observable runtime state]

#### Active Decisions modified
- DA-NNN status: created → implementing
- DA-NNN: new decision added (see Block 3)

#### Traps discovered this session
- [New non-obvious fact discovered — add to Block 4]

#### Blockers
- [Specific blocker — what is needed to unblock]

#### Next action
[Exactly what the next agent must do first. Specific enough to start without questions.]
#### Reading list for next agent
- [File the next agent should read before starting]
- [Spec or doc with the relevant context]
```

---

## Handoff anti-patterns

These patterns make handoffs useless. Avoid them.

**Too vague:**
> "Made some improvements to the SIGEF integration."

**Too long:**
> [5 paragraphs describing every thought you had]

**No next action:**
> [Everything described but no clear starting point for the next agent]

**Misplaced:**
> Putting the handoff in a separate notes file instead of AGENTS-COLLAB.md Block 5

**Stale:**
> Writing the handoff 3 sessions later from memory

---

## When to write a handoff

Write a handoff entry when:

- You implemented or changed something the next agent will need to build on
- You made an architectural decision (create a DA or update an existing one)
- You discovered a non-obvious fact that could cause a bug (add to Block 4)
- You are handing control to a different agent or the human
- The session ran long and memory of early context has degraded

You do NOT need to write a handoff when:

- You only read files and made no changes
- You made trivial, self-contained fixes (typos, dead imports) with no downstream effects
- The change is fully captured by git and needs no additional context
