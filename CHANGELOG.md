# Changelog

## v0.13.3 — 2026-12-29

- Declare sensitive configuration/query bodies and values at the MCP and applicable direct CLI audit call sites; new audit parameters use the existing redactor. Raw input still reaches the operation unchanged.
- Add 15 privacy regressions covering 5 MCP field cases and 2 direct CLI cases, including pending write intents and completion outcomes where applicable.
- Preserve authorization, risk levels, budgets, operation results, undo behavior and historical audit/undo data.

## v0.13.2 — 2026-12-29

- Add bounded `secret set --stdin` input, retain hidden prompts and legacy `--value` compatibility, and warn about command-line exposure on stderr. Reject invalid or conflicting stdin before unlocking the credential store.
- Default current setup examples to TLS certificate verification and clarify encrypted-store scope and legacy plaintext cleanup.
- Clarify current audit persistence boundaries and retain historical verification evidence.

- Add layered PR/push CI, weekly full/compatibility runs, and full release checks with verified wheel artifacts.

## v0.13.1 — 2026-12-27

- Fixed execution failures and unknown outcomes being returned with a successful MCP envelope. Governance completes on the original result before one SDK conversion; the operation executes once.
- Explicit legacy list/text failure carriers preserve JSON shapes while recording truthful error/unknown audit summaries and avoiding false undo records. Ordinary business lists, nested item errors and literal text remain successful.
- Added direct and actual stdio regressions for outcome flags, audit results, a single durable intent, one execution, success boundaries and raw value compatibility. Authorization, durable-intent enforcement, budgets and undo policy are unchanged.

## v0.13.0 — 2026-10-30

### Security and observability (BREAKING)
- **BREAKING:** Writes now require a durable audit intent before contacting the upstream platform. If the audit database cannot accept the intent, the write fails closed; a failed final audit update leaves an unresolved `pending` intent.
- Real writes now commit a durable `pending` audit intent before the upstream call. If audit storage is unavailable, the write does not start; a failed final update leaves a visible pending intent and blocks further writes in that process.
- Audit rows retain outcome metadata instead of full business responses. `AIOPS_WORKFLOW_ID` links calls across a workflow; optional `AIOPS_TELEMETRY=1` emits metadata-only JSON events and `AuditEngine.health()` reports audit failures and pending intents.


## v0.12.0 — 2026-10-15

### Fixed
- The MCP server moved from a top-level `mcp_server` package to
  `mysql_aiops.mcp_server`. Every AIops tool used to ship its own top-level
  `mcp_server`, so installing two of them into one environment merged the two
  into one package: `mysql-aiops-mcp` could start another tool's server, and
  `mysql-aiops undo` wrote audit and undo rows into the other tool's home
  directory. Installs through `uvx`, the Claude Code plugin or the OpenClaw
  bundle were isolated and unaffected. The `mysql-aiops-mcp` command is
  unchanged; only code that imported `mcp_server` directly must now import
  `mysql_aiops.mcp_server`.

## v0.11.0 — 2026-10-15

### Added
- MCP tool annotations derived from each tool's governance `risk_level`, so
  clients can gate approval from `tools/list` alone. `low` tools advertise
  `readOnlyHint: true`; every other tool advertises `readOnlyHint: false` and
  `destructiveHint: true`. The `medium` tier includes deletes and hard
  power-offs, so a tool is never advertised as non-destructive on the strength
  of its tier. `idempotentHint` only repeats an explicit declaration. The exact
  level is published in `_meta` under `io.github.AIops-tools/riskLevel`. These
  are hints for the client; audit and undo are unchanged.

### Fixed
- `lock_wait_rca`: the chain root's query was turned back into `""` after the
  read layer had correctly returned `null`. InnoDB reports a NULL statement for
  a transaction left open while its session sits idle — the most common chain
  root — and the action then recommended `kill_query`, which has nothing to stop.
  `rootQuery` is now `null` in that case, each root carries `rootTrxState` and
  `rootIdle` (`null` when the statement was never reported), and the action for an idle root points at
  `kill_session` (which rolls the transaction back) and says why.

## v0.10.4 — 2026-09-17

### Fixed
- `agent-guardrails.md` promised, in the table headed "what the tool enforces — do not
  waste prompt budget on these", that `slow_query_rca`, `lock_wait_rca` and
  `replication_lag_rca` "rank findings worst-first" with "priority in the payload".
  Neither half held: the first two append findings in the order the checks run (the sort
  inside `slow_query_rca` orders the statements it picks `worst` from), `lock_wait_rca`
  returns no `findings` key at all, and no finding carries a `rank` or a `severity`. The
  row now lists the values each finding actually cites, the one checkable ordering
  (`lock_wait_rca`'s `roots`, by `blockedCount`, with `worstRootId` naming the blocker) is
  called out as the exception, and the copyable system prompt gained a line telling the
  model not to treat the first finding as the headline.

## v0.10.3 — 2026-09-15

### Fixed
- CLI commands that read the engine without calling an MCP tool now write an
  audit row, as every MCP call does: they run through the same `@governed_tool`
  harness, budget and runaway guard included. Before, an operator's CLI reads
  left no trace in `audit.db`, contrary to the documented guarantee that MCP
  and CLI are audited alike. A test fails if any engine command escapes it.

## v0.10.2 — 2026-09-12

### Changed
- **The ClawHub bundle plugin moved from `@aiops-tools/mysql-aiops` to
  `@zw008/mysql-aiops`**, matching the publisher the skill has always been under.
  ClawHub cannot move a package between scopes — the scope is the publisher
  identity — so this is a republish under the new name; the old name is
  withdrawn. Install with:
  `openclaw plugins install clawhub:@zw008/mysql-aiops`. Nothing about the Python
  package, the CLI, the MCP server or the Claude Code plugin changes.

## v0.10.1 — 2026-09-12

### Added
- **The OpenClaw install path is documented.** The ClawHub bundle channel went
  live but neither the README nor this skill said how to install from it:
  `openclaw plugins install clawhub:@aiops-tools/mysql-aiops`. States the `uvx`
  prerequisite (without it the skill installs but reports `Visible to model:
  no`) and that the MCP server is pinned to this exact release.
- **Where an exported master password lives** is now stated next to the
  instruction to export it: readable by every process the shell starts, and
  kept in shell history.

## v0.10.0 — 2026-09-12

### Added
- **Installable as a Claude Code plugin.** `.claude-plugin/plugin.json` plus a
  root `.mcp.json` make this repo a plugin, so `/plugin install mysql-aiops@aiops-tools`
  delivers the skill and registers the MCP server in one step. The server is
  pinned to the exact package version the manifest declares, so an audit row
  stays traceable to the code that produced it. Nothing about the tool itself
  changed — the CLI and the standalone MCP server work exactly as before.
- **Installable from ClawHub as an OpenClaw bundle plugin** (`@aiops-tools/mysql-aiops`): one install delivers the skill *and* its MCP
  server, pinned to this exact release. `clawhub.ai/plugins`.

### Fixed
- **The skill was invisible to the model in OpenClaw.** Its metadata
  declared `requires.config` (OpenClaw reads that as config *keys*, not file
  paths, so it can never be satisfied), `requires.env` and `requires.bins`
  naming our own CLI — which a plugin user never has on PATH — plus a
  `primaryEnv` that turned a config path into an API-key prompt. Measured on
  OpenClaw 2026.6.35: `Visible to model: no`. It now requires
  `anyBins: [mysql-aiops, uvx]` — either one suffices — with every variable kept
  in `optional.env` (still declared, no longer a load gate), which the same
  command reports as `Visible to model: yes`.
## v0.9.0 — 2026-08-12

### Fixed
- **On MariaDB every GTID field came back null, so a GTID-based replica looked identical to one not using GTID.** MariaDB has no `gtid_mode` variable and no `Executed_Gtid_Set` / `Retrieved_Gtid_Set` columns — which the code knew; what it did not do was report the fields MariaDB *does* have. Measured on a real MariaDB 11.8.8 replica switched between both modes: with `MASTER_USE_GTID=slave_pos` the server reported `Using_Gtid: Slave_Pos` and `Gtid_IO_Pos: 0-1-6`, and this tool still said nothing at all. Whether a replica is GTID-based decides whether it can be repointed safely, so a null reading as "not in use" is a wrong answer to a first-order question.
  - `repl binlog` now also reports `gtidCurrentPos` and `gtidStrictMode` (MariaDB), plus a `gtidNote` naming which fields belong to which flavour, so a null `gtidMode` on MariaDB cannot be read as "GTID is off".
  - `repl status` now also reports `usingGtid` and `gtidIoPos` per channel.
  - MySQL's answer is unchanged, verified against a real MySQL 8.4.11 with `gtid_mode=ON`: `gtidMode: "ON"` and the MariaDB-only fields null.

### Verified
- **`SHOW SLAVE STATUS` against a real MariaDB replica** — the last remaining gap in `docs/VERIFICATION.md`; replication had only ever been exercised on MySQL. Against a real MariaDB 11.8.8 primary/replica pair, `doctor` identified each end correctly (`role: replica (seconds behind source: 0)` vs `primary/standalone`) and `repl status` matched the server's own output field for field, with the MySQL-only columns null rather than `""`.
- **A genuinely broken replica**: with the applier stopped on `Table 'shop.orders' doesn't exist`, `lastSqlErrno: 1146` and the full message matched MariaDB exactly, `analyze replication` named the cause and the right action, and a stopped SQL thread correctly produced `secondsBehindSource: null` rather than `0`.

## v0.8.0 — 2026-08-10

### Fixed
- **An undetermined outcome no longer exits as a plain failure.** A write whose response was lost carries *both* `error` and `outcomeUnknown`, and the harness deliberately judges unknown first when writing the audit row — the change may have taken effect, so a blind retry could apply it twice. The CLI guard judged `error` first, so the audit said "may have taken effect" while the exit status told a script it had not happened. The two layers now agree (exit 2, not 1), and a test pins the ordering so it cannot silently flip back.
- **The CLI reported a refused or failed governed write as a success.** 9 write call sites printed the governed twin's payload and exited **0** whatever it said — and `@tool_errors` flattens every refusal, guard rejection and upstream failure into `{"error": ...}` rather than raising, so nothing downstream of a `&&` chain or a CI step could tell a blocked write from a landed one. The dry-run path already exited non-zero, which made the asymmetry worse: the preview was stricter than the write it previews. Results now route through a `checked()` helper — exit 1 on an error payload, exit 2 on an undetermined outcome, unchanged on success. This defect class had been fixed repo-by-repo several times and kept coming back; an audit across the whole line found it live in **18 of the 24 tools at once (87 call sites)**, so each tool now carries an invariant test that fails if any future CLI command prints a governed result without checking it.

## v0.7.0 — 2026-08-10

### Fixed
- **The deadlock parser returned InnoDB's bookkeeping as the query.** `lastDeadlock.transactions[].query` began "mysql tables in use 1, locked 1 LOCK WAIT 3 lock struct(s), heap size 1128, ..." before reaching the actual statement, because every line between the `TRANSACTION` header and the lock listing was folded into a field named `query` — text a model would quote back as SQL. The statement is now taken from after the thread-id line. The unit fixture had been **idealised** (statement directly under the header, a shape no real server emits), which is why the parser passed without ever having seen real `SHOW ENGINE INNODB STATUS` output; it is now verbatim real output from MySQL 8.4.11 and MariaDB 11.8.
- **The same field was wrong on MariaDB for a second reason**: MariaDB writes `MariaDB thread id` where MySQL writes `MySQL thread id`, so a MySQL-only anchor sent MariaDB down the fallback path and reported the entire thread-id line ("MariaDB thread id 6, OS thread handle …, query id 12 localhost root Updating UPDATE …") as the query. Both spellings are matched now, verified live on both servers.
- **`lastDeadlock.detectedAt` was not a timestamp.** MySQL stamps the deadlock line as `<timestamp> <thread handle>` (MariaDB as `<timestamp> <hex handle>`), and the whole string was returned, so `detectedAt` was "2026-08-04 05:25:29 136464230757952" — unparseable as a time. Only the timestamp is returned now.

## v0.6.0 — 2026-08-03

### Fixed
- **`undo apply` replays against the target the original write ran on.** It dispatched the inverse against whatever target the *caller* named — in practice the config's first entry — while the write's own target sat unused in the undo record. On a multi-target config the inverse therefore ran against the wrong host; it only looks harmless because the resource usually is not there, but two hosts holding the same name and the inverse **succeeds on the wrong one, silently**. An explicitly named target still wins. Line-wide: all 24 copies had the identical defect. Caught live in container-host-aiops, where a stop recorded against a Podman target replayed against a Portainer one.

## v0.5.0 — 2026-08-02

### Changed (BREAKING)
- **Requires MCP SDK 2.0** (`mcp[cli]>=2.0,<3.0`). `mcp.server.fastmcp` no longer exists in 2.0; the server is now built with `MCPServer` and reports its package version in the stdio handshake.

### Fixed
- **`undo apply` works from the CLI.** Every write tool is imported lazily inside its own CLI command, so a CLI-driven undo ran in a process where the inverse tool was never registered and failed with "inverse tool is not registered" — for every write tool. Only the MCP entry point, which imports the whole server, worked. Found while live-verifying against a real cluster.
- **An undetermined outcome is audited `unknown`, not `ok`.** The harness only classified a result as undetermined when the payload *also* carried an `error` key, so a write that looked successful but had not been confirmed was recorded as a success.
- **`as_int` rejects a bool rather than coercing it.** `bool` subclasses `int`, so a boolean would otherwise have been reported as a count. The conversion itself was already exact (no float round-trip), unlike the sibling copies fixed in the same sweep.


## v0.4.0 — 2026-07-21

### Changed (BREAKING)
- **Removed the authorization layer** — read-only mode, the approver gate, and rules.yaml deny are gone. The skill no longer decides read vs write; that is the agent's judgement or the connecting account's permissions. `<PREFIX>_READ_ONLY` now has no effect (a startup warning is logged); `<PREFIX>_AUDIT_APPROVED_BY`/`_RATIONALE` are optional audit annotations.
- The retained guarantee is **unbypassable audit over MCP and CLI alike** — no unaudited entry point. Harness = audit + runaway safety guard + undo + sanitize; `risk_level` is a descriptive audit label, not a gate.

See RELEASE_NOTES.md for tool-specific changes.


## v0.3.0 — 2026-07-20

### Fixed
- **`kill_session` / `kill_query` refuse this tool's own connection**, and `set_global_variable` refuses the globals that lock it out (`init_connect`, `max_connections`, `read_only`, `skip_networking` and the rest).
- A connection lost **mid-statement** now raises a dedicated error and is audited as `unknown`, not `error` — the statement may have committed before the link died..
- Harness: a write whose response is lost is audited `status=unknown`, not `error` — it may have taken effect. Undo tokens gain `effectVerified` (undo.db migrated in place).
- Harness: a dry-run no longer records an undo token, and no longer requires a named approver. Guards now run on the preview path.
- Truncated strings end in an ellipsis instead of being cut silently; error messages are capped at 800 chars, not 300.

See RELEASE_NOTES.md for the full detail.

All notable changes to mysql-aiops are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); this project uses semantic
versioning (currently 0.x preview — the API may change).

## v0.1.0 — 2026-07-17

Initial preview release: governed AI-ops for **MySQL 8.x and MariaDB 10.6+ DBA
operations** — connecting via **PyMySQL** and reading `information_schema` /
`performance_schema` — with a bundled governance harness. **Mock-validated only
— not run against a live server.** Community-maintained; not affiliated with
Oracle or the MariaDB Foundation.

### Added

- **PyMySQL connection layer** (`mysql_aiops.connection`) — parameterised reads
  with a `DictCursor`, autocommit for maintenance statements (OPTIMIZE /
  ANALYZE / KILL), 30s connect/read/write timeouts, an injectable connection
  for tests, teaching error translation (`MySQLError`, with connect / privilege
  / missing-performance_schema hints), and **flavor detection** (mysql vs
  mariadb from `version()`) so flavor-dependent statements branch
  (`SHOW REPLICA STATUS` vs `SHOW SLAVE STATUS`;
  `performance_schema.data_lock_waits` vs `information_schema.innodb_lock_waits`).
- **33 governed MCP tools**, every one wrapped with `@governed_tool`:
  - **Overview** — `overview` (one-shot server health snapshot incl. flavor,
    connection headroom, replica role).
  - **Server** — `server_version`, `show_variables`, `show_status`,
    `list_databases`, `list_engines`, `connection_stats`.
  - **Activity** — `list_sessions`, `long_running_queries`,
    `list_transactions`, `lock_waits`.
  - **Queries** — `top_queries` (statement digests), `explain_query`
    (EXPLAIN FORMAT=JSON).
  - **Indexes** — `unused_indexes`, `redundant_indexes`, `index_stats`.
  - **Tables** — `table_sizes`, `table_fragmentation`, `table_status`.
  - **Replication** — `replica_status`, `binlog_status`.
  - **Analysis (flagship)** — `slow_query_rca`, `lock_wait_rca` (incl. last
    deadlock parsed from `SHOW ENGINE INNODB STATUS`), `replication_lag_rca`,
    `fragmentation_analysis`.
  - **Writes** — `kill_session` (high), `kill_query` (high), `drop_index`
    (high), `optimize_table` (medium), `analyze_table` (medium), `create_index`
    (medium), `set_global_variable` (medium), `reset_query_stats` (medium).
- **Guarded writes** — every write supports a `dry_run` preview and (at the
  CLI) double confirmation. Reversible writes fetch the **real before-state**
  and record a faithful inverse: `create_index`↔`drop_index` (drop rebuilds the
  index definition from `SHOW CREATE TABLE` so undo recreates it exactly;
  the descriptor replays through `create_index(definition=...)`);
  `set_global_variable` captures the prior value from `SHOW GLOBAL VARIABLES`.
  Irreversible ops record prior state for audit but no undo.
- **SQL-injection defenses** — all values are bound query parameters; the few
  identifiers that cannot be parameterised (schema/table/index/column/variable
  names, ORDER BY columns) are validated against a strict charset / allow-lists
  and backtick-quoted before interpolation. EXPLAIN rejects multi-statement
  input.
- **Bundled governance harness** (`mysql_aiops.governance`) — audit log, policy
  engine, token/runaway budget guard, undo-token recording, graduated risk
  tiers (secure by default: high-risk needs a named approver), output
  `sanitize`. State under `~/.mysql-aiops/` (relocatable via
  `MYSQL_AIOPS_HOME`).
- **Encrypted secret store** — account passwords in `~/.mysql-aiops/secrets.enc`
  (Fernet + scrypt); legacy `MYSQL_<TARGET>_PASSWORD` env fallback +
  `secret migrate`.
- **CLI** — `init` wizard (targets, TLS mode with verify_ca/verify_identity,
  encrypted password, seeded rules.yaml), `overview`, `server`, `activity`,
  `query`, `index`, `table`, `repl`, `analyze`, `remediate`, `secret`,
  `doctor` (connectivity + flavor + performance_schema + replica-role probes),
  `mcp`.

### Known limitations

- Preview / mock-only: the `information_schema` / `performance_schema` queries
  need live verification against MySQL 8.x and MariaDB 10.6+.
- `top_queries` / `slow_query_rca` require `performance_schema=ON`.
- `SET GLOBAL` changes are runtime-only (persist in my.cnf / SET PERSIST
  yourself).
- Coverage is a curated subset of MySQL's surface; open an issue/PR for gaps.

[v0.1.0]: https://github.com/AIops-tools/MySQL-AIops/releases/tag/v0.1.0
