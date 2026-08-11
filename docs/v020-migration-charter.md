# Hermes v0.20.0 staged migration charter

## Authority and scope

- **Authorized:** prepare and validate the isolated v0.20.0 candidate, candidate virtual environment, and cloned Hermes-home state; make scoped candidate-branch documentation/test fixes needed for these checks.
- **Explicitly prohibited without Nathan's confirmation:** stopping, restarting, replacing, disabling, or reconfiguring the live Hermes gateway; modifying the live `~/.hermes/config.yaml`, live virtual environment, or source checkout; activating a candidate gateway against the production Telegram bot; deleting the rollback archive.
- **Rollback assets:** live `~/.hermes/hermes-agent` on `hermes-fork/auth-main`, its `venv`, and the restricted durable-state archive in `~/.hermes/migration-backups/`.

## Execution lanes and gates

1. **Candidate/code lane — complete:** v0.20.0 (`v2026.8.3`) candidate worktree and isolated `.venv`; local shared-Codex-auth and runtime-hardening behavior ported and previously regression-tested.
2. **Durable-state lane — complete:** restricted, checksummed backup created; transactional SQLite backup passed `integrity_check`.
3. **Configuration lane — complete (clone-only):** legacy config version 11 could not be auto-migrated by v0.20.0 (support floor 12), so the v11→v12 boundary was reviewed and v12→v33 migrations were applied only in the isolated home after preserving a pre-reconciliation copy. Never copy this result to live state before the cutover gate.
4. **Compatibility lane — complete (clone-only):** the invalid first clone (only `async_delegations`) was retained and replaced atomically from a live transactional backup made with a locally verified SQLite 3.51.3 CLI. The new clone passed `integrity_check`, contains the live `sessions` and `messages` schema, and candidate `SessionDB` discovery succeeded after candidate-only schema initialization; a pre-initialization clone is retained. The isolated candidate venv now routes `sqlite3` imports through a locally compiled pysqlite3/SQLite 3.51.3 runtime, which is in Hermes's WAL-reset fixed range; its clean-environment session discovery succeeded without the prior vulnerability warning. Clone-only configuration (v33), skills, memory, cron, auth, and credential-free gateway/Telegram configuration parsing all completed without starting a candidate gateway or reading production bot credentials.
5. **Cutover gate — blocked on explicit owner confirmation:** immediately before cutover, independently re-verify candidate path/version, active live gateway path, backup checksum, candidate clone compatibility, WAL-safe SQLite runtime, and rollback command. The cutover itself is a brief planned gateway restart only after Nathan confirms.

## Reporting

The supervisor reports only independently verified material progress or a concrete owner-only blocker. It responds `[SILENT]` when no material change. It must not infer progress merely from an enabled schedule.

## Execution record

- 2026-08-10: Clone-only config reconciliation completed through v12→v33 after preserving a pre-reconciliation copy. Candidate `config check` reports schema version 33. Live configuration remains version 11 and untouched.
- 2026-08-10: Replaced the invalid candidate state clone using a SQLite 3.51.3 transactional backup, with integrity and live session-schema readback verified. Preserved both the invalid predecessor and a pre-candidate-schema-initialization clone. Rebuilt the candidate-only SQLite binding at 3.51.3, then independently passed clean-environment configuration, durable-state session discovery, skills, memory, cron, auth, and credential-free gateway configuration parsing. No candidate gateway was started and live state/configuration/gateway remained untouched.
- 2026-08-10: Supervisor independently re-verified the current candidate clone with the candidate's SQLite 3.51.3 runtime: `integrity_check` returned `ok`, and the required `sessions`, `messages`, and `async_delegations` tables are present. The live gateway remained on the production path; no candidate gateway process was started.
- 2026-08-10: Re-ran the large clone-only state verification as a bounded background process and confirmed its real PID before collecting its final status. The candidate SQLite 3.51.3 runtime returned `integrity_check=ok` and confirmed the required `sessions`, `messages`, and `async_delegations` tables. Live gateway process/path remained production-only; no candidate gateway was started.
- 2026-08-10: Supervisor independently re-ran the clone-only large-state verification using the candidate SQLite 3.51.3 runtime. The tracked check was observed live before completion and returned `integrity_check=ok` with all three required durable-state tables present. The production gateway remains on its production checkout; no candidate gateway or cutover was started.
- 2026-08-11: Supervisor again observed a tracked clone-only verification worker live before completion. Using the candidate SQLite 3.51.3 runtime, it returned `integrity_check=ok` with `sessions`, `messages`, and `async_delegations` present; isolated `SessionDB` open also succeeded. The target live gateway was observed on its production checkout, and no candidate gateway was found or started.
- 2026-08-11: Supervisor observed a new tracked clone-only verification worker live before completion. The candidate SQLite 3.51.3 runtime returned `integrity_check=ok` with `sessions`, `messages`, and `async_delegations` present; no candidate gateway process was found. The live gateway command remains on the production Hermes checkout, with no live-state or gateway changes.
