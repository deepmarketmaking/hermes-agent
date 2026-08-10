# Hermes v0.20.0 staged migration charter

## Authority and scope

- **Authorized:** prepare and validate the isolated v0.20.0 candidate, candidate virtual environment, and cloned Hermes-home state; make scoped candidate-branch documentation/test fixes needed for these checks.
- **Explicitly prohibited without Nathan's confirmation:** stopping, restarting, replacing, disabling, or reconfiguring the live Hermes gateway; modifying the live `~/.hermes/config.yaml`, live virtual environment, or source checkout; activating a candidate gateway against the production Telegram bot; deleting the rollback archive.
- **Rollback assets:** live `~/.hermes/hermes-agent` on `hermes-fork/auth-main`, its `venv`, and the restricted durable-state archive in `~/.hermes/migration-backups/`.

## Execution lanes and gates

1. **Candidate/code lane — complete:** v0.20.0 (`v2026.8.3`) candidate worktree and isolated `.venv`; local shared-Codex-auth and runtime-hardening behavior ported and previously regression-tested.
2. **Durable-state lane — complete:** restricted, checksummed backup created; transactional SQLite backup passed `integrity_check`.
3. **Configuration lane — in progress:** legacy config version 11 cannot be auto-migrated by v0.20.0 (support floor 12). A clone-only reconciliation begins by reviewing the v11→v12 boundary, then applying v12→v33 migrations in an isolated home. Never copy this result to live state before the cutover gate.
4. **Compatibility lane — in progress:** configuration parses at v33 and cloned Codex auth is available without re-login. The first clone's `state.db` was found to contain only `async_delegations` rather than the live session schema, so it is not valid evidence. Rebuild a fresh clone-only state database using a transactional SQLite backup; then validate session discovery, skills/memory/cron discovery, candidate imports, and Telegram configuration parsing without starting a second production-bot gateway. Candidate Python currently reports SQLite 3.50.4, which is below the project's WAL-safe fixed version; resolve or explicitly gate that runtime before cutover.
5. **Cutover gate — blocked on explicit owner confirmation and compatibility completion:** immediately before cutover, independently re-verify candidate path/version, active live gateway path, backup checksum, candidate clone compatibility, WAL-safe SQLite runtime, and rollback command. The cutover itself is a brief planned gateway restart only after Nathan confirms.

## Reporting

The supervisor reports only independently verified material progress or a concrete owner-only blocker. It responds `[SILENT]` when no material change. It must not infer progress merely from an enabled schedule.

## Execution record

- 2026-08-10: Clone-only config reconciliation completed through v12→v33 after preserving a pre-reconciliation copy. Candidate `config check` reports schema version 33. Live configuration remains version 11 and untouched.
