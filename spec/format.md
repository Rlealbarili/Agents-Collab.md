# Format Reference — Block by Block

Detailed reference for every field and section in the AGENTS-COLLAB.md format.

---

## File header

```markdown
# AGENTS-COLLAB.md

> Live multi-agent collaboration file for **[PROJECT NAME]**.
> Read this before AGENTS.md. Update this at the end of every relevant session.
> Format: agents-collab.md v1.0

**Project:** [PROJECT NAME]
**Version:** 1.0
**Last updated:** YYYY-MM-DD
**Updated by:** [Agent name / human name]
**Status:** Active | Stale | Archived
```

**Status field:**
- `Active` — file is being updated regularly; use it
- `Stale` — file hasn't been updated in >2 weeks; treat with caution
- `Archived` — project concluded; file is historical only

---

## Block 1 — The Human

**Required:** Yes
**Length:** 150–300 words
**Format:** Prose

### What to include

**Working style:** How does this person prefer to receive information? Do they want options or a recommendation? Do they prefer evidence first or conclusion first?

**Decision signals:** What signals that a decision is final vs. exploratory? "Let's go" can mean "implement it fully" or "show me a spike" — specify which.

**Frustration triggers:** What causes friction? Vague answers? Regressions on known-working features? Technical jargon surfaced in the UX? Magic values in production?

**Domain vocabulary:** Terms the human uses that an AI might misinterpret. Document the gap between common meaning and project-specific meaning.

### What NOT to include

- Personal information beyond working style
- Praise or flattery
- Anything that changes weekly

### Example entry

```markdown
## Block 1 — The Human

Ana runs a tight loop: she identifies a problem, frames it precisely, then wants the agent to execute end-to-end without stopping to ask permission on every sub-decision. When she says "let's build this," she means "implement it, test it, and commit it." When she says "what do you think?", she wants a recommendation, not a list of options.

She gets frustrated when agents speculate without checking. If there's a question about whether the API returns 200 or 403 in a specific case, she expects the agent to test it, not guess. She also expects regressions to be caught by whoever caused them — not silently left for the next session.

Domain vocabulary:
- "ship it" = merge to main; not "deploy to prod"
- "green" = tests passing AND behavior visually correct
- "gate" = the full suite of checks that must pass before deploy
```

---

## Block 2 — The Agents

**Required:** Yes
**Length:** 50–100 words per agent
**Format:** One section per agent, prose + Sequence Rule list

### Agent section fields

| Field | Required | Description |
|---|---|---|
| Name | Yes | How this agent is referred to in the file |
| Role | Yes | Primary responsibility on this project |
| Platform | Yes | Claude Code, Codex, Cursor, Gemini, etc. |
| Capabilities | Yes | What this agent does better than others on this project |
| Constraints | Yes | Hard limits — what this agent must never do |
| Handoff expectation | Yes | What it must leave for the next agent |

### Sequence Rule

Always include a numbered sequence that tells a new agent what to do before writing code. This is the most important sub-element of Block 2.

Minimum sequence:
1. Read AGENTS-COLLAB.md
2. Read AGENTS.md
3. Read relevant spec
4. Check runtime when touching live data
5. Then write code

---

## Block 3 — Active Decisions

**Required:** Yes (minimum 1 DA, even if just "DA-001 — No active decisions yet")
**Length:** 30–100 words per DA
**Format:** Structured header + prose Rule + prose Reason

### DA Status values

| Status | Meaning | Who sets it |
|---|---|---|
| `created` | Decision made, not yet coded | Human or agent who made the decision |
| `implementing` | Being built right now | Agent doing the work |
| `implemented` | Code done, tests passing | Agent that finished the work |
| `validating` | Running on staging/production | Human or agent running validation |
| `promoted` | Content moved to AGENTS.md; pointer remains | Human or agent doing the promotion |
| `superseded` | Reversed or replaced by another DA | Agent or human who reversed it |

### DA numbering

Number DAs sequentially (`DA-001`, `DA-002`, ...). Never reuse a number, even if the DA is superseded.

### Minimum DA (when you have no active decisions)

```markdown
### DA-001 — No active decisions

**Status:** implemented
**Created by:** [name]
**Date:** YYYY-MM-DD
**Files affected:** N/A

**Rule:** There are no in-flight decisions at this time. All architectural choices are documented in AGENTS.md.

**Reason:** Project is in steady state.
```

---

## Block 4 — Traps and Nuances

**Required:** Yes (minimum 3 items after first week of development)
**Length:** 1 sentence per item
**Format:** Unordered list

### What qualifies as a trap

A trap is a fact that:
- Cannot be derived by reading the code alone
- Has caused or would likely cause a bug, regression, or wasted investigation time
- Is specific enough to be actionable

### Anti-patterns

**Too vague:**
> "The API can be unreliable."

**Too obvious:**
> "Always test before deploying."

**Too long:**
> [3-sentence explanation — split into multiple single-sentence traps or move to a DA]

### Good trap examples

> `Role 'admin'` is not a global bypass — global admin requires `tenant_id IS NULL` AND `client_id IS NULL`.

> The payment gateway returns 200 for declined cards; check `response.body.status` not `response.status`.

> File uploads over 10MB silently drop without error; the S3 bucket has a 10MB policy that is not surfaced to the API.

---

## Block 5 — Live State

**Required:** Yes
**Update frequency:** Every session
**Format:** Structured sections

### Current phase

One sentence. Present tense. Describes where the project is, not where it's going.

Good: "The checkout flow is feature-complete; currently fixing regressions found in staging."
Bad: "We're building a great checkout experience."
Bad: "Phase 2 of the roadmap."

### Recent completed work

Bulleted list of things finished since the last significant update. Maximum 10 items. Move older entries to AGENTS.md when the list exceeds 10. Keep only what a new agent needs to understand the current state.

### Next recommended actions

Numbered list, most important first. Each item must be specific enough that the next agent can start without asking a clarifying question.

Good: "Run `npm run test:integration` and fix the 2 failing tests in `auth.test.js` before touching any auth endpoints."
Bad: "Fix the tests."

### Go / No-Go

Use this table to protect against common mistakes at transition points.

```markdown
| | Condition |
|---|---|
| **Go** | [Safe] |
| **Go with caution** | [Needs check first] |
| **No-Go** | [Hard stop] |
```

---

## Block 6 — Update Protocol

**Required:** Yes
**Update frequency:** Rarely (only when the protocol itself changes)
**Format:** Rules list + handoff template

Block 6 is the one block that should rarely change across sessions. It defines the meta-rules for the file. Set it once and leave it.

### Required elements

- When to update the file
- What NOT to put in the file
- The minimum handoff format (verbatim template)
- Promotion rules (when to move a DA to AGENTS.md)
- File size budget (target / maximum lines)
