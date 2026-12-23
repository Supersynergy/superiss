# Changelog

## 1.6.2 — Node runtime for hosts without Bun, native Windows (2026-12-23)

- Release bundles include `dist/cli.node.js`. `bin/sis` falls back to Node 22.13+ when Bun is absent, so the CLI, daemon, recurrences and `sis work` run on FreeBSD. Under Node the daemon socket is guarded by an atomic lock directory with a live-owner check; DuckDB analytics and the custom SQLite library load only under Bun.
- Native Windows: `tools/install.ps1` installs a checksum-verified release with a `sis.cmd` shim; the CLI and `sis work` run in direct mode and oracles run in `cmd.exe` with process-tree termination via `taskkill`.
- Socket clients check the database file and its project ID before every request. If the store is replaced, a symlink is retargeted or a daemon still serves an old file, the client stops with `project_binding_mismatch` instead of writing to the wrong project.
- `install.sh` accepts Node 22.13+ when Bun is missing. CI adds a FreeBSD 14 VM (Node only) and a windows-latest job.

## 1.6.1 — routine loops without outbox growth (2026-11-20)

- `install.sh` works with BusyBox `flock` (Alpine), which has no `-w` timeout. CI installs and runs a recur -> work cycle on Debian 12, Ubuntu 22.04/24.04, Fedora 41, Rocky 9, Amazon Linux 2023, openSUSE Leap 15.6, Arch and Alpine 3.20; platform table in docs/FEATURES.md.
- Tasks with `meta.lesson: false` (health checks, recurring gates) no longer add a `lesson` outbox row on close, so routine loops do not grow an undrained outbox.
- `recur` rejects `local_zero` templates without `budget_eur: 0`; such templates could only create tasks whose verification always fails.

## 1.6.0 — 24/7 orchestration on any host (2026-11-19)

- Added `admit` (alias `why`): a read-only admission report that lists every non-terminal task as admitted or held with machine-readable reasons. Idle workers can now see why nothing is claimable instead of polling `ready`.
- Added parking: after `meta.max_failures` (default `SIS_MAX_FAILURES`, `0` = unlimited, legacy behavior) failed proofs since the last unpark or reopen a task is no longer granted, `verify` refuses with `parked`, and a `parked` event is emitted. `unpark` (controller or admin, reason required) and `reopen` reset the count. Workers cannot change `max_failures`; reopening a parked task needs the controller or admin. A `proofs(issue,passed)` index keeps the check cheap. `unpark all:true` (admin) sets a store-wide baseline so enabling parking on an existing store ignores historical failures.
- Added recurring tasks: `recur`, `recur_tick`, `recur_list`. Deterministic instance ids per slot start (`<name>-<epoch seconds>`), templates validated at definition time, a broken spec disables itself with `last_error` while others keep running, explicit tick clocks clamped to at most one minute ahead, missed slots collapse into one, no overlap by default. The daemon materializes due recurrences every `SIS_TICK_SECS` (default 30 s, `0` disables), so nightly or hourly work needs no external LLM poller.
- Added `sis work lane=NAME`: an oracle-only worker that claims tasks of one lane, verifies, closes with a proof or releases (parking bounds retries). `sis unit mode=work` prints its service; launchd plists now also capture stdout.
- Added `tools/install.sh` (checksum-verified, https-only download, probe before switch, atomic `current` switch with GNU/BSD-safe `mv`, `--no-same-owner` extraction, checksum-verified install for root or a user on Linux/macOS, keeps earlier releases, never replaces a wrapper, optional AppArmor setup for bubblewrap) and `tools/release-asset.sh`.
- Added `sis unit` to print a systemd unit (Linux) or launchd plist (macOS) for a bound database and socket; secrets are refused.
- Linux local-zero execution now uses bubblewrap when user namespaces work (all namespaces unshared, read-only root, only the task directory writable). Without it local-zero still fails closed. CI installs bubblewrap with an AppArmor profile and runs the sandbox escape tests on Linux.
- Fixed: `acquire`/`claim_next` could grant deferred tasks whose `defer_until` was stored as text (for example `2026-12-10` or `+7d`), while `ready` hid them. Task times are now normalized to epoch seconds on write (numbers, ISO dates, `+<n>[smhdw]`); legacy ISO text is read identically in SQL and JS, other legacy text reads as never due and `admit` reports it as `deferred_unparsable`.
- Behavior change for stores with legacy text times: `create`, `update` and `defer` now reject unparsable times with `bad_args`; legacy ISO-text `expires_at` in the past now counts as expired (and `compact` reaps it). Text without a zone is read as UTC by the same SQLite expression in every path. `admit` marks claimable `in_progress` rows with an expired lease as `lease_expired:true`.
- Fixed: the FTS update trigger fired on every `issues` update, including each heartbeat lease extension. On a production store this grew the search index to 3.1 GB for 1,558 tasks. The trigger now fires only for `title`, `desc` and `acceptance`; existing stores get the corrected trigger and the `proofs(issue,passed)` index on open, without rewriting data. Reclaim existing bloat once with `INSERT INTO issues_fts(issues_fts) VALUES('rebuild')` followed by `VACUUM` while no daemon is running.
- Clients accept a same-major daemon from 1.5.0 on that advertises the requested operation, so client and daemon upgrades no longer need a simultaneous restart. Lifecycle commands still require the exact version. No schema or protocol change; recurrences and parking marks live in `kv`.

## 1.5.2 — help and documentation (2026-11-11)

- Add database-free CLI help for optional hybrid search, sqlite-vec index controls, DuckDB analytics and persistent RPC sessions.
- Document where task authority, search and analytics data live; verify FTS fallback when a configured model has no installed vector extension.
- Keep the schema and protocol unchanged. Clients still require a matching daemon version; a 1.5.2 client cannot silently attach to a running 1.5.1 owner.

## 1.5.1 — release candidate (2026-11-11)

- Promote the optional, rebuildable sqlite-vec search projection from the 1.5.0 local candidate; SQLite/FTS5 remains the default and DuckDB remains an explicit analytics snapshot.
- Version the CLI, package, operation catalog, protocol fixtures and publication gate together. Clients reject an older daemon before mutations; no task database schema migration or automatic model installation is required.
- Keep existing release artifacts for rollback. A source/package check does not imply that a running daemon or another machine has been upgraded.

## 1.5.0 — local candidate: optional semantic search (2026-11-11)

- Keep SQLite/FTS5 as the default task authority and search path. Add an opt-in local sqlite-vec projection with explicit rebuild, source/project/model identity checks, change detection and lexical fallback.
- Require a locally supplied sqlite-vec library and an explicitly selected local embedding model; never install extensions or download models. Hybrid suggestions cannot mutate claims, budgets or proofs.
- Retain isolated DuckDB 2 snapshot analytics without changing the SQLite schema, production databases, installed 1.4 runtime or running daemons. Version the source package, registry and wire contract for explicit 1.5 adoption.

## 1.4.0 — local candidate: persistent sessions (2026-11-11)

- Added `sis rpc --db PATH`: a native, serial NDJSON session that keeps one engine open, preserves per-request actor/idempotency/run IDs and closes owned resources at EOF or termination.
- Added a reusable Unix-socket client with one identity handshake, correlated replies, bounded pending calls, deadlines and transport abort. Database, project, protocol, runtime and private socket ownership are checked; ambiguous mutations are never replayed.
- MCP socket mode now reuses that connection. Dedicated watch connections retain the existing watch protocol. Direct MCP already reused its engine and is not represented as a new optimization.
- Added input, reconnect, lost-acknowledgement, identity, cancellation and MCP-reuse regressions. Updated package identity and the current CI gate without dependencies, schema changes, publication or a live-daemon cutover.

## 1.3.0 — WOOP and separate evidence stages (2026-11-09)

- Added bounded `woop` compilation to native atomic goal planning, with controller ownership, revision-bound intent, three ordered proof-gated tasks and native replay/rollback semantics. No jobs, claims or customer confirmations are created implicitly.
- Added a preview-first board form and SuperSynergy template; implementation/delivery/outcome show separate stored oracle receipts, contract drift and unknown source currency. Filter, draft and expanded intent survive refresh; untrusted text is escaped.
- Rejected case-folded hierarchy collisions and read board goals/tasks/receipt revisions in one SQLite snapshot.
- Kept the local 1.2 Forge completed-commit acknowledgement fix, old contract hashes, protocol/fence checks and explicit runtime mismatch refusal. Updated the runtime/catalog/package/docs to 1.3.0 (89 core operations); no database migration or new dependencies.


## 1.2.0 — Forge safety integration (2026-11-09)

- Added `forge reserve` across CLI, HTTP and MCP: atomically create the contract and claim, then bind the returned live fence. Native idempotency permits acknowledgement reconciliation without duplicate claims; binding failures preserve the claim and foreign work.
- Added repository/base merge exclusion shared across linked worktrees and separate project stores. Read-only reconciliation lists locks; changed owner markers, crashes and expired leases do not trigger reclamation.
- Bind merge path scope to the validated proof's exact contract revision. Preserve whitespace and Unicode BOM in Git paths; reject invalid UTF-8 bytes instead of allowing decoded aliases.
- Recheck branch and source identity after asynchronous preflight and after Git. Applied merges with lost acknowledgements report uncertainty and the observed target instead of a false no-effect result; native task closure remains fenced.
- Bound retained command output to 8 MiB, preserve split UTF-8 and distinguish failed spawn from dispatched timeout/overflow/exit. Propagate uncertainty through CLI, HTTP and MCP without automatic retries.
- Wait at most five seconds for short concurrent Forge-state writes. The restart oracle now observes the committed actor/epoch binding before interruption, while retaining its original recovery assertions.
- Extend the current hosted gate to API/capsule/customer-outcome and snapshot regressions alongside the existing complete wire/Forge/package gates. Existing installations and live stores are not replaced by source publication.

## 1.2.0 — local source candidate (2026-11-08)

- Reference builds invoke bounded Cargo directly; the disabled automatic resource wrapper stays disabled.

- Merged GitHub main `2b200f3` into the local 1.2 source. Retained API/client/capsules, local-zero/outbox protections, conflict reconciliation and optional workflow/service adapters alongside integrated Forge/MCP, `close_check`, repository routing and proof-gated local merges. Runtime and bundles remain 1.2.0; this merge does not switch installed daemons or publish a release.
- Forge stores task binding conflicts across restart and keeps unrelated tasks moving; added read-only reconciliation and a bounded ten-client regression. Existing ownership and infrastructure failure checks remain.
- Snapshot sync refuses another owner's staged index/unrelated tracked edits and commits only its snapshot path. Active task updates require a live actor/epoch even when omitted by a caller.
- Documented CLI/MCP/HTTP/client bridges, patch-based upstream remigration and the remaining remote merge boundary in `docs/FORGE-BRIDGES.md`. Historical 1.0 soak evidence remains separately pinned.

## Unreleased

- Preserve completed Forge Git commits in failed acknowledgements when HEAD, state writes or evidence recording fail. Return the known HEAD and require reconciliation without retrying the commit or releasing the claim/worktree; cover the boundary with real Git regressions.

- Preserve optional declared customer outcome in native contract revisions and mandatory compact briefs. Old tasks keep their existing revision input. Added budget/claim, acquire/resume and stale-proof regressions; no installed daemon cutover or customer-confirmation claim.

- Added opt-in source-bound worker capsules with exact local token budgets, mandatory contract/fence retention and explicit drift invalidation. Added a reusable loopback HTTP client with bounded keepalive connections, correlation, deadlines/cancellation, queued-request shutdown and no automatic retries or redirects. Documented controller/worker/reviewer ownership and evidence-based sweetspot decisions; no paid routing, runtime cutover or 1.1 publication.

- Added opt-in 1.1 tracker snapshots with consistent event cursors, bounded filters/paging and blocked/expired/failed-proof views. Compact source-bound loop receipts retain scope/oracle/fence/checkpoints and drift without auto-replaying commands; unknown timing/proof-currency values remain explicit. Restart/reconnect and input/security regressions are covered. This is not a published 1.1 release.

- Added opt-in versioned local HTTP API discovery/OpenAPI, correlated JSON RPC/named operations, atomic batches, resumable event cursors and browser-origin/body/header guards. The existing board remains a read-only tracker.
- Integrated version-pinned workflow/runner/service/Forge adapters and optional hash-bound relocatable bundles. Local-zero execution now enforces explicit zero budgets, security metadata/source binding, sandboxed execution and fenced bounded outbox delivery. Durable effect markers reconcile lost acknowledgements without replay; interrupted effects fail closed for manual reconciliation. Unsupported platforms fail closed; reference runtimes and running services are not switched.
- Added real isolated workflow/proof/close, interruption recovery, service drain, Forge/TypeScript watch and relocated adapter acceptance; documented usage and a separately scoped 1.1 loop-speed roadmap in `docs/V1-INTEGRATIONS.md`.

- Added a private installed-bundle endurance runner with real 24-hour wall/monotonic gates, native fenced lifecycle proofs, hourly analytics and three owned daemon crash recoveries. A short probe is explicitly not endurance acceptance. Existing production services and databases are not changed; see `docs/V1-FINAL.md`.

## 1.1.0 — 2026-11-08

- Unified current source CLI, MCP and relocatable bundle; reference runtimes are explicit.
- Integrated forge CLI/HTTP/MCP, version-bound current watch protocol, Git/Worktrunk backend and repository routing.
- Added real Git commit/push/rebase, matching-PR reuse and GitHub/Gitea/Forgejo CI connectors.
- Added read-only `close_check` and a proof/CI/merge-slot-gated local fast-forward-and-close workflow, with explicit partial-success reporting.
- Packaged forge/MCP with the core and manifest; corrected host-specific SQLite assertions to compare the actual library result.
- Enforced selected core MCP tools and JSON-only HTTP writes; disallowed mutating/executing HTTP GET operations.
- Replaced stale entry-point docs and corrected Beads lease/recovery comparison. Preserved historical records separately.
- No live database migration, daemon replacement or remote PR merge is performed automatically. See [validation](docs/VALIDATION.md).

## 1.0.0 — 2026-11-03

- Added the TypeScript 7.1/Bun runtime in `packages/superiss`, with 87 operations and a separate `bin/sis-v1` source launcher. The existing `bin/sis`, Rust/Python sources, service and forge adapter remain the 0.9 reference; their recorded validation is unchanged.
- SQLite remains authoritative. DuckDB 2.0 provides bounded, read-only snapshot analytics in a separate worker and database. Neither installation nor publication migrates live project databases.
- Added version-bound daemon identity checks, fenced verification/close, bounded concurrent work and explicit copy-only SQLite adoption.
- Added source-stable bundle packaging, runtime-file SHA-256 manifests and relocated lifecycle checks, including `up/status/down`, owner-receipt protection and the HTTP board. A bundle's `bin/sis` runs 1.0; retained 0.9 installations provide rollback.
- Removed automatic `mac-resource-run` invocation from the new runtime. Analytics still requires an installed `run-guard`, DuckDB 2.0 and Bun. No dependency or extension is installed automatically.

### Packaging correction

The initial 1.0.0 archive omitted the MIT license file. The corrected `superiss-1.0.0-bun-licensed.tar.gz` includes `LICENSE` in both its source-input hash and runtime-file manifest. It is accompanied by `manifest-licensed.json` and `SHA256SUMS-licensed`. The original tag and assets remain unchanged; use the licensed archive. Runtime code is unchanged.

### Verification boundaries

macOS/arm64: complete source and packaged lifecycle gates with Bun 1.4.4, a TypeScript 7.1 development compiler, SQLite 3.54.1 and DuckDB 2.0. Netcup/Linux: Bun 1.4.4, system SQLite 3.53.4 and DuckDB 2.0; 12 targeted hybrid/guard tests, 11 strict protocol checks and copy-only lifecycle/analytics checks on three existing schema-8 databases. The Linux checks exclude compiler/version fixtures and do not constitute a complete compiler gate or a 24-hour soak.

Existing daemons and the separately pinned Python runtime of the SynergyCoder night supervisor are not silently switched. Running jobs are preserved. The daemon owner must arrange any production cutover; a 1.0 client rejects a 0.9 daemon.
