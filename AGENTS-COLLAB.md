# AGENTS-COLLAB.md — Format Specification

> This file is the format spec itself.
> Copy `templates/AGENTS-COLLAB.template.md` into your project — don't copy this file.

**Version:** 1.0
**Spec status:** Stable
**Last updated:** 2025-01-01
**Maintained by:** agentsmd/agents-collab.md

---

## What this file is

AGENTS-COLLAB.md is a **live protocol document** placed at the root of a project where multiple AI agents (and humans) collaborate across sessions. It is read at the start of every agent session and updated at the end.

Its job is to answer one question: *"Where did the last agent leave off, and what do I need to know before touching anything?"*

---

## The Six Blocks

A valid AGENTS-COLLAB.md contains six blocks. All are required; none should be empty.

---

### Block 1 — The Human

Describe the human who owns this project. Include:

- How they communicate (direct/exploratory, prefer evidence over speculation)
- How they decide (fast/deliberate, what signals a committed decision)
- What frustrates them (vague answers, regressions, magic strings in UX)
- Domain-specific vocabulary they use that agents might misinterpret

**Why this block exists:** Different humans run projects very differently. An agent that misreads the human's working style will optimize for the wrong things. A human who says "let's go" and means "implement fully" is different from one who means "spike it and show me."

**Format:** Prose. 150–300 words. No bullet lists unless each item is truly independent.

---

### Block 2 — The Agents

List every AI agent that works on this project. For each:

- **Name and role** — What is this agent primarily responsible for?
- **Capabilities** — What can it do that others can't?
- **Constraints** — What should it not do (e.g., never write to prod, never change the DB schema)?
- **Handoff expectations** — What must it leave behind for the next agent?

Include a **Sequence Rule**: what must a new agent read/check before making changes?

**Why this block exists:** Agents don't know each other. Without this block, Agent B rewrites what Agent A just built, or leaves behind no state for Agent C to pick up.

**Format:** One section per agent with a small prose description. End with the Sequence Rule as a numbered list.

---

### Block 3 — Active Decisions (DAs)

The most important block. Each Active Decision is a rule or commitment that:

- Is **not yet in a permanent document** (not in AGENTS.md, not in a spec)
- **Must be respected** by any agent working on the project
- Has a **clear owner** (who decided it) and a **clear reason** (why)

**DA format:**

```
### DA-NNN — Short title

**Status:** [created | implementing | implemented | validating | promoted | superseded]
**Created by:** [human name / agent name]
**Date:** YYYY-MM-DD
**Files affected:** comma-separated list of key files

Rule:
[The actual rule. 1–5 sentences. Specific enough to be followed without context.]

Reason:
[Why this decision was made. Evidence, trade-offs, what was rejected.]
```

**DA lifecycle:**

1. `created` — decision made but not yet coded
2. `implementing` — currently being built
3. `implemented` — code done, tests passing, not yet validated in production/staging
4. `validating` — running on staging or in manual testing
5. `promoted` — stable; content moved to AGENTS.md or a spec; only a pointer remains here
6. `superseded` — decision reversed or replaced; note the replacement DA

**Why this block exists:** Active decisions are the most fragile knowledge in a project. They exist because the team just discovered something important, but haven't had time to formalize it. Without this block, the next agent will undo them.

---

### Block 4 — Traps and Nuances

A list of non-obvious facts, failure modes, and hard-won discoveries that any agent working on this project must know. These are things that:

- Are not obvious from reading the code
- Have caused bugs or regressions before
- Are likely to be mishandled by a new agent

**Format:** Bullet list. Each item: one fact, one sentence. No paragraphs.

**Examples:**
- `cargo='admin'` is not global admin — global admin requires `tenant_id IS NULL` and `client_id IS NULL`.
- KML files must be read in full; truncation produces stretched polygons.
- The SIGEF portal blocks all programmatic fetch/XHR — manual auth is required.

**Why this block exists:** This is the "don't touch the red wire" section. It is cheap to write and saves enormous debugging time.

---

### Block 5 — Live State

The current operational state of the project. Updated every session. Contains:

**Current phase:** One sentence describing where the project is right now (not where it's going — where it is).

**Recent completed work:** Bulleted list of things finished since the last significant update. No more than 10 items. Move older items to AGENTS.md.

**Next recommended actions:** Numbered list of what the next agent should do, in priority order. Be specific enough that the agent can start without asking questions.

**Go / No-Go:** A short table of what is safe to do and what is not. Protects against accidental regressions or premature promotions.

| | Condition |
|---|---|
| **Go** | What is safe to proceed with |
| **Go with caution** | What needs verification first |
| **No-Go** | What must not happen yet |

**Why this block exists:** This is the heartbeat of the file. Without it, every agent has to re-derive the project state from scratch. With it, an agent can be productive in 5 minutes.

---

### Block 6 — Update Protocol

The rules for how and when to update this file. Specifies:

- **When to update** — Which events trigger an update
- **What not to put here** — Things that belong elsewhere (secrets, git history, specs)
- **Minimum handoff format** — The mandatory structure of a handoff entry
- **Promotion rules** — When and how to move a DA to permanent docs

**Why this block exists:** Without explicit rules, agents either over-update (bloating the file) or under-update (letting it go stale). Both are fatal to the format.

---

## Reading Order for a New Agent

When you arrive on a project that uses this format:

1. Read `AGENTS-COLLAB.md` — understand the current state
2. Read `AGENTS.md` — understand the permanent rules
3. Read the relevant spec for your task
4. Check the actual runtime, database, or logs when the task touches live state
5. Only then edit

If documentation, memory, and runtime diverge: **trust the runtime and investigate before concluding**.

---

## What this file is NOT

- It is not a git log. History belongs in git.
- It is not a spec. Stable rules belong in AGENTS.md or your spec directory.
- It is not a knowledge base. If a fact doesn't affect the next agent's decisions, leave it out.
- It is not a secret store. Never put tokens, passwords, or credentials here.

---

## File Size Budget

- **Target:** 400–600 lines
- **Maximum:** 800 lines
- **If you exceed 800 lines:** You are storing history, not state. Promote DAs that are stable, archive completed work entries, and delete nuances that are now obvious from the code.

---

*See `spec/format.md` for the detailed block-by-block reference.*
*See `spec/lifecycle.md` for the DA lifecycle and session protocol.*
