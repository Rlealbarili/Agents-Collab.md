# AGENTS-COLLAB.md — Full Example

> Fictional project: **CartographyOS** — SaaS for geodetic boundary management.
> This example shows a realistic multi-agent project state.

**Project:** CartographyOS
**Version:** 1.4
**Last updated:** 2025-06-10
**Updated by:** Atlas (Claude Code)
**Status:** Active

---

## Reading order for a new agent

1. `AGENTS-COLLAB.md` — current live state (this file)
2. `AGENTS.md` — permanent rules and project history
3. `openspec/SPEC-012_survey_import.md` — current active spec
4. Actual database / server logs when touching live data

**Rule:** If documentation and runtime disagree, trust the runtime and investigate before concluding.

---

## Block 1 — The Human

Carlos runs the product with a short feedback loop: he identifies a problem in the morning, expects a working implementation by afternoon, and validates it himself before the next day. When he says "ship it," he means push and deploy. When he asks "what do you think?", he wants a recommendation, not a list of options.

He gets frustrated when agents speculate without checking. If there's a question about whether an import returns 200 or 422 on a specific file format, he expects the agent to test it. He also expects that regressions introduced by one agent are caught by that agent — not left for Carlos to discover.

He doesn't want technical jargon in the user interface. Terms like "SRID", "reprojection", "WKT geometry" and "bounding box" are for logs and dev tools. The user sees: "Uploading boundary", "Validating map data", "Import complete."

**Project vocabulary:**

- `survey`: a geodetic property boundary file (DXF, KML, or SHP)
- `boundary`: the polygon geometry of a property
- `pin`: a geodetic marker (point geometry)
- `lot`: a single property record in the database
- `gate`: the full suite of tests that must pass before any deployment
- `IRON`: the internal validation server (not production)
- `AWS`: production destination after IRON validation

---

## Block 2 — The Agents

### Atlas

**Role:** Primary implementation agent. Handles backend, frontend, and import pipeline end-to-end.
**Platform:** Claude Code
**Capabilities:** Full-stack implementation, database schema changes, end-to-end feature delivery, test writing.
**Constraints:** Never deploy directly to AWS. Never change the production database schema without a migration file and human approval. Never expose internal terminology (SRID, WKT, bounding box) in user-facing UI.
**Handoff expectation:** Must update Block 5 and write a handoff entry. Must update any DA status that changed.

---

### Merlin

**Role:** Audit and quality agent. Reviews changes for correctness, runs gate, catches regressions.
**Platform:** Codex
**Capabilities:** Code review, test coverage analysis, regression detection, smoke test execution.
**Constraints:** Read-only on the database. Does not implement features. Does not modify AGENTS-COLLAB.md except to add traps it discovered.
**Handoff expectation:** Produces a structured review report in Block 5 when a gate run is complete.

---

### Sequence rule for a new agent

Before making any change:

1. Read `AGENTS-COLLAB.md` (this file)
2. Read `AGENTS.md`
3. Read `openspec/SPEC-012_survey_import.md` (current active spec)
4. Run `npm run db:status` to check migration state before any schema work
5. Only then write code

If Merlin flagged a regression in the last handoff, resolve it before starting new features.

---

## Block 3 — Active Decisions

### DA-001 — Import pipeline uses SRID 31982 internally, 4326 for display

**Status:** promoted
**Promoted to:** AGENTS.md on 2025-05-15. See "Coordinate System Policy."

---

### DA-002 — Lots with status "historical" are hidden from all user surfaces

**Status:** implemented
**Created by:** Carlos
**Date:** 2025-05-20
**Files affected:** `backend/routes/lots.js`, `frontend/js/map.js`, `frontend/js/export.js`

**Rule:**
Lots with `status = 'historical'` must not appear in: the main map, the CSV export, the GeoJSON API endpoint, or the list view. They may appear in a future "History" screen (not yet built) but not anywhere in the current product.

**Reason:**
Historical lots are superseded records. Showing them in the main map confused surveyors who interpreted them as active boundaries. The issue was reported in three different support tickets before the decision was made to hide them entirely.

---

### DA-003 — KML files must be read in their entirety before parsing coordinates

**Status:** implemented
**Created by:** Atlas
**Date:** 2025-05-28
**Files affected:** `backend/workers/kml_parser.js`

**Rule:**
Never parse KML coordinates from a streaming or truncated read. Always buffer the full file content before extracting coordinate arrays. Partial reads produce stretched or open polygons that pass geometry validation but are geometrically wrong.

**Reason:**
A production incident in May 2025 produced 47 invalid lot boundaries. Root cause: the stream parser was cutting coordinate arrays mid-value when files exceeded 2MB. The full-buffer approach is 40ms slower per file but eliminates the class of error entirely.

---

### DA-004 — The import API must be idempotent on file hash

**Status:** implementing
**Created by:** Carlos + Atlas
**Date:** 2025-06-08
**Files affected:** `backend/routes/imports.js`, `migrations/2025-06-08_add_file_hash_to_imports.sql`

**Rule:**
Submitting the same file twice (same SHA-256 hash) must return the existing import result, not create a duplicate. The API must return HTTP 200 with `{ "status": "already_imported", "import_id": NNN }` on a duplicate submission.

**Reason:**
Surveyors frequently retry uploads when the progress bar stalls. Without idempotency, the same boundary appeared twice in the database, causing duplicate pins in the map cluster.

---

## Block 4 — Traps and Nuances

- `tenant_id = 1` is the internal admin tenant; queries without a tenant filter may accidentally include internal test data in production results.
- The `lots` table has both `geometry` (SRID 31982) and `geometry_display` (SRID 4326) — always write to `geometry` and let the trigger populate `geometry_display`; writing directly to `geometry_display` bypasses validation.
- The KML artefact path changed in API v2; the canonical path is `/geo/export/lot/kml/{uuid}/` — the old path `/lots/{id}/kml` still works but returns the legacy format without altitude data.
- PostGIS `ST_IsValid()` returns `true` for self-touching polygons; use `ST_IsValidDetail()` when you need to distinguish them.
- The survey import worker runs as a separate process; changes to `backend/workers/` require a worker restart (`npm run worker:restart`), not just a server restart.
- DXF files from older AutoCAD versions use block references that must be exploded before coordinate extraction; the parser handles this but silently drops blocks it cannot resolve.
- Carlos tests on Chrome only; any UI change should be verified in Firefox before reporting as done.

---

## Block 5 — Live State

**Last updated:** 2025-06-10
**Updated by:** Atlas

### Handoff — 2025-06-10 — Atlas

**What changed:**
- DA-004 (idempotent imports) is now implementing: migration file created, route updated, unit tests written
- File hash column added to `imports` table in local dev database
- KML parser refactored to full-buffer approach (DA-003 closes — now validated)

**Files modified:**
- `backend/routes/imports.js` — added hash check before insert
- `backend/workers/kml_parser.js` — removed streaming read, full buffer
- `migrations/2025-06-08_add_file_hash_to_imports.sql` — new migration
- `tests/imports.test.js` — 8 new unit tests

**Tests / commands run:**
- `npm run test:unit` → passed (144/144)
- `npm run test:integration` → passed (31/31)
- Manual smoke: re-uploaded the same KML twice → second upload returned `already_imported` correctly

**Runtime state:**
- Local DB: migration applied, 3 existing imports now have `file_hash` populated
- KML parser: processed 12 test files without stretched polygon

**Blockers:**
- DA-004 needs Merlin gate run before Atlas marks it `implemented`
- Historical lot filter (DA-002) needs one more validation cycle in IRON

**Next action:**
Merlin: run `npm run gate` and report the result. Pay attention to the import integration tests — specifically `imports.test.js:line 88` which tests the hash collision path.

---

### Current phase

Import idempotency is implemented locally and awaiting gate validation; KML full-buffer fix validated; IRON deploy is the next milestone.

### Recent completed work

- KML stretched-polygon root cause identified and fixed (DA-003 → implemented → validated)
- File hash migration written and applied locally
- Import idempotency endpoint implemented with 8 unit tests
- Historical lot filter confirmed working in local smoke test

### Next recommended actions

1. Merlin: run full gate (`npm run gate`) and report result
2. Atlas: if gate passes, deploy to IRON and run smoke test against real survey files
3. Atlas: validate DA-002 historical lot filter in IRON with real tenant data
4. Carlos: sign off on IRON before AWS promotion

### Go / No-Go

| | Condition |
|---|---|
| **Go** | Run gate and continue local polish |
| **Go with caution** | IRON deploy — needs gate pass first |
| **No-Go** | AWS deploy — not until IRON + Carlos sign-off |
| **No-Go** | New features — finish open DA-004 validation first |

---

## Block 6 — Update Protocol

### When to update this file

- A new Active Decision is made that isn't yet in AGENTS.md
- An investigation reveals a trap that could cause future bugs
- One agent finishes a task and another continues
- Block 5 becomes stale (outdated phase or next actions)

### What NOT to put here

- Secrets, tokens, API keys, passwords
- Full SQL dumps or log output
- Git history (use `git log`)
- Speculative ideas without operational consequence

### Minimum handoff format

```
### Handoff — YYYY-MM-DD — [Agent name]

**What changed:** [bullet list]
**Files modified:** [list with brief descriptions]
**Tests / commands run:** [command → result]
**Runtime state:** [counts, server status — if applicable]
**Blockers:** [what is blocking progress]
**Next action:** [exactly what the next agent should do first]
```

### Promotion rules

When a DA reaches `implemented` + one validation cycle:
1. Copy DA content to AGENTS.md (appropriate section)
2. Replace DA body with: `Promoted to AGENTS.md on YYYY-MM-DD. See [section].`
3. Change status to `promoted`

### File size budget

- Target: 400–600 lines
- Maximum: 800 lines
- Compact by: promoting stable DAs, archiving old completed-work entries, removing obvious traps
