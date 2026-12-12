# Project memory

## Product intent & audience

- **CivicLadder**: civic-info application (officer console + public site). Work is organized in numbered batches (1–3 complete/verified; Batch 4 now verified; Batch 5 not started).
- Audience includes public users and officers with role-scoped (level-based) admin access.

## Brand personality & voice

- Precise, engineering-truthful tone: docs report actual test numbers and honestly document gaps (e.g., UI-vs-API feature lag).

## Visual design & UX direction

- Officer console is React-based; it still uses the legacy demo PIN flow for login (token-based login is implemented/tested at the API level but not yet wired into the UI). Swapping the UI to bearer-token auth is a known next step.

## Decisions, constraints & rationale

- Shell resets to workspace root between calls: chain directory changes or use `npm run <script> --prefix <project-dir>`; the test harness spawns servers with relative paths so it must run from project root.
- Batch 4 scope (now complete): officer auth with bearer tokens, level-scoped access, lockout, audit log; `officers` + `audit_log` tables; migration v4.
- `LEGACY_PIN=1` is wired into all test-server configurations (test runner and hands-free simulator); the auth suite deliberately boots a second server *without* it to verify production rejects the legacy PIN.
- Test runner uses a fixed `SESSION_SECRET` for tests.
- Preserve all existing features; never rebuild completed batches or start Batch 5 without user direction.
- Documented tolerated test gap: 1 held-out miss (Mount Road/Thousand Lights gazetteer issue), accepted by the suite.

## Open questions & assumptions

- Migration status: v1–v4 verified applied; `usage_events`, `officers`, `audit_log` tables present with expected columns.
- Verification results (Batch 4): 306 checks / 0 failures across suites; officer-auth suite is 37 checks; Offscript 61/61; held-out 29/30; TypeScript and lint 0 errors (3 pre-existing lint warnings); production build succeeds. Results recorded in `docs/FINALE_STATUS.md`.
- Remaining known gap: swap officer console React UI from legacy demo PIN to token-based login.
- User works across Bolt accounts due to token limits — memory should carry cross-account context.