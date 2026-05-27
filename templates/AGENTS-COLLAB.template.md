# AGENTS-COLLAB.md

> Live multi-agent collaboration file for **[PROJECT NAME]**.
> Read this before AGENTS.md. Update this at the end of every relevant session.
> Format: [agents-collab.md](https://github.com/agentsmd/agents-collab.md) v1.0

**Project:** [PROJECT NAME]
**Version:** 1.0
**Last updated:** YYYY-MM-DD
**Updated by:** [Agent name / human name]
**Status:** Active

---

## Reading order for a new agent

1. `AGENTS-COLLAB.md` — current live state (this file)
2. `AGENTS.md` — permanent rules and project history
3. [Relevant spec or doc for your task]
4. Actual code, runtime, database — when in doubt, check the source of truth

**Rule:** If documentation and runtime disagree, trust the runtime and investigate before concluding.

---

## Block 1 — The Human

<!--
Describe the person who owns this project.
- How do they communicate? (direct, exploratory, want evidence?)
- How do they signal commitment? ("let's go" = implement, or = spike?)
- What frustrates them? (vague answers, regressions, jargon in UX?)
- Domain vocabulary they use that could be misread?
Target: 150–300 words, prose.
-->

[Describe the human who owns this project here.]

**Project vocabulary:**

- `[term]`: [what it means in this context]
- `[term]`: [what it means in this context]

---

## Block 2 — The Agents

<!--
One section per AI agent. Include role, capabilities, constraints, and handoff expectations.
End with the Sequence Rule.
-->

### [Agent Name 1]

**Role:** [Primary responsibility]
**Platform:** [Claude Code / Codex / Cursor / etc.]
**Capabilities:** [What this agent does best on this project]
**Constraints:** [What this agent must NOT do]
**Handoff expectation:** [What it must leave for the next agent]

---

### [Agent Name 2]

**Role:** [Primary responsibility]
**Platform:** [Claude Code / Codex / Cursor / etc.]
**Capabilities:** [What this agent does best on this project]
**Constraints:** [What this agent must NOT do]
**Handoff expectation:** [What it must leave for the next agent]

---

### Sequence rule for a new agent

Before making any change:

1. Read `AGENTS-COLLAB.md` (this file)
2. Read `AGENTS.md`
3. Read the spec relevant to your task
4. Check actual runtime/database state when the task touches live data
5. Only then write code

If another agent caused a regression, locate the diff between current state and last-known-good before writing new code.

---

## Block 3 — Active Decisions

<!--
Each DA is a rule or commitment that is NOT yet in AGENTS.md or a spec.
It must be respected by all agents until promoted or superseded.
Format: DA-NNN with status, creator, date, affected files, rule, reason.
-->

### DA-001 — [Short title]

**Status:** created | implementing | implemented | validating | promoted | superseded
**Created by:** [human / agent name]
**Date:** YYYY-MM-DD
**Files affected:** `path/to/file.js`, `path/to/other.js`

**Rule:**
[The actual rule. 1–5 sentences. Specific enough to follow without extra context.]

**Reason:**
[Why this decision was made. What was rejected and why.]

---

### DA-002 — [Short title]

**Status:** created
**Created by:** [human / agent name]
**Date:** YYYY-MM-DD
**Files affected:** `path/to/file.js`

**Rule:**
[Rule here.]

**Reason:**
[Reason here.]

---

<!--
Add more DAs as needed. Remove or mark as superseded when replaced.
When a DA is stable and validated, promote it to AGENTS.md or a spec.
Keep only a short pointer here after promotion.
-->

---

## Block 4 — Traps and Nuances

<!--
Non-obvious facts, failure modes, and hard-won discoveries.
One bullet = one fact. One sentence each.
Things that will cause a bug or regression if an agent doesn't know them.
-->

- [Non-obvious fact that an agent must know]
- [Failure mode that has burned someone before]
- [Thing that looks safe but isn't — with the specific context that makes it dangerous]
- [Terminology confusion between two layers of the stack]
- [External service behavior that is not obvious from the code]

---

## Block 5 — Live State

**Last updated:** YYYY-MM-DD
**Updated by:** [agent / human]

### Current phase

[One sentence: where the project is right now, not where it's going.]

### Recent completed work

- [Thing finished]
- [Thing finished]
- [Thing finished]

### Next recommended actions

1. [Specific, actionable task — precise enough to start without questions]
2. [Specific, actionable task]
3. [Specific, actionable task]

### Go / No-Go

| | Condition |
|---|---|
| **Go** | [What is safe to proceed with] |
| **Go with caution** | [What needs a check first] |
| **No-Go** | [What must not happen yet] |

---

## Block 6 — Update Protocol

### When to update this file

Update AGENTS-COLLAB.md when:

- A new Active Decision is made and not yet in a permanent doc
- An investigation reveals a nuance that will prevent future bugs
- One agent finishes a task and another needs to continue
- The Live State block becomes stale or misleading

### What NOT to put here

- Secrets, tokens, passwords, credentials, cookies, API keys
- SQL dumps, full log output, raw stack traces
- Complete history (belongs in git or AGENTS.md)
- Ideas without operational consequence

### Minimum handoff format

When writing a session handoff, include:

```
### Handoff — YYYY-MM-DD — [Agent name]

**What changed:**
[Bullet list of what was implemented or decided]

**Files modified:**
[List of key files changed]

**Tests / commands run:**
[What was validated and the result]

**Runtime state:**
[Relevant database counts, server status, or observable behavior — if applicable]

**Blockers:**
[What is preventing progress, if anything]

**Next action:**
[Exactly what the next agent should do first]
```

### Promotion rules

When a DA reaches `implemented` + `validating` status and holds for one full sprint or manual validation cycle:

1. Copy the DA content to `AGENTS.md` or the relevant spec
2. Replace the DA body with: `Promoted to AGENTS.md — [date]. See [section].`
3. Keep the DA entry header for traceability; change status to `promoted`

### File size budget

- Target: 400–600 lines
- Maximum: 800 lines
- If you exceed 800 lines, compact: promote stable DAs, archive old completed-work entries, remove nuances that are now obvious from the code
