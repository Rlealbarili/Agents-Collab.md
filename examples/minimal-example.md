# AGENTS-COLLAB.md — Minimal Example

> For a solo developer + one AI agent. Smallest valid file.

**Project:** MyApp API
**Version:** 1.0
**Last updated:** 2025-06-10
**Updated by:** Claude Code
**Status:** Active

---

## Reading order

1. `AGENTS-COLLAB.md` (this file)
2. `AGENTS.md`
3. Runtime if in doubt

---

## Block 1 — The Human

Sam ships fast. He wants a recommendation, not options. "Ship it" means commit and push. He trusts agents to test before reporting done.

**Vocabulary:** "prod" = Render.com deployment. "local" = Docker Compose.

---

## Block 2 — The Agents

### Claude Code

**Role:** Full implementation.
**Constraints:** Never push to main without passing tests. Never use `any` in TypeScript.
**Handoff:** Update Block 5 and write a handoff entry.

**Sequence:** Read this file → read AGENTS.md → check `npm test` → then code.

---

## Block 3 — Active Decisions

### DA-001 — Rate limiting is per-IP, not per-user

**Status:** implemented
**Created by:** Sam
**Date:** 2025-06-09
**Files affected:** `src/middleware/rateLimit.ts`

**Rule:** Rate limiting uses client IP, not auth token. 100 requests/minute per IP.

**Reason:** Auth tokens aren't always present on public endpoints; IP is the only universal identifier available.

---

## Block 4 — Traps and Nuances

- The `users` table has a soft-delete column `deleted_at`; queries without `WHERE deleted_at IS NULL` will include deleted users.
- `NODE_ENV=test` must be set in CI or the database connection defaults to production.

---

## Block 5 — Live State

**Last updated:** 2025-06-10

### Current phase

Rate limiting implemented; moving to email verification next.

### Next recommended actions

1. Implement email verification flow (`POST /auth/verify-email`)
2. Add `email_verified` column to `users` table with migration
3. Block unverified users from non-public endpoints

### Go / No-Go

| | Condition |
|---|---|
| **Go** | Email verification implementation |
| **No-Go** | Deploy to prod — email verification must ship first |

---

## Block 6 — Update Protocol

Update when: new DA created, trap discovered, task handed off.
Never put: secrets, SQL dumps, full logs.
Handoff minimum: what changed / files / tests run / next action.
Promote DAs to AGENTS.md when implemented + validated.
Max file size: 300 lines (small project).
