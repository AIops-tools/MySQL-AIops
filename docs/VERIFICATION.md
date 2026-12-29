# Live verification status

## Audit input privacy — v0.13.3 (2026-12-29)

- Local regressions exercise 5 MCP sensitive-field cases and 2 direct CLI cases (15 tests). Fields: `definition, explain_sql, sql, statements, value`.
- The same tests fail against the previous released source in an isolated Git archive; the operation receives the original input and new audit parameter values are `***`. Pending intents and final outcomes are checked for applicable write paths. Synthetic operation probes isolate the existing audit integration; this is not a new live-platform verification.
- Only caller declarations and the CLI decorator factory changed. The vendored governance files are byte-for-byte unchanged. Existing authorization, risk, budget and undo semantics are retained.
- This change does not rewrite old audit rows, protect terminal/client transcripts or encrypt raw undo snapshots. Keep existing local file protections and retention procedures.

This document records what has and has not been validated against a real
MySQL / MariaDB server, so the maturity claim is auditable rather than a vibe.

## Already live-verified ✅ — MySQL 8.4.10, 2026-07-19

Exercised end-to-end against a real **MySQL 8.4.10** server (Docker), with a
100,000-row table carrying a deliberately unindexed filter column:

- `doctor` against a live server: flavor correctly detected as `mysql`,
  `performance_schema` reported ON, replica role identified as
  primary/standalone.
- Reads cross-checked against the values the `mysql` client reports:
  `overview`, `server status/variables/engines/connections/databases`,
  `activity sessions/long/transactions`, `table sizes/fragmentation`,
  `index unused/stats`, `query top`, `repl status`.
- `analyze slow-query` on genuine full scans (5 executions, 500,000 rows
  examined): correctly classified `full scan / no index used` at
  `noIndexUsedPct 100.0%`, citing the measured number.
- Governance loop end-to-end: `create_index` via the MCP tool actually created
  the index, the audit row landed in `audit.db` with the optional approver +
  rationale annotation set, an undo token was recorded with `drop_index` as
  the inverse, and `undo_apply` really dropped it — capturing the exact
  `CREATE INDEX` definition as `priorState` so the undo is itself reversible.
- `remediate ... --dry-run` made no change (verified against `SHOW INDEX`).
- The harness authorizes nothing — there is no read-only, deny-rule, or
  approver gate to test.

**A real bug was found and fixed by this run**: `server databases` crashed with
`TypeError: Object of type Decimal is not JSON serializable`. MySQL returns
`SUM()` aggregates as `decimal.Decimal`; the mock suite handed back plain ints,
so no unit test could see it. Fixed with `as_int()` plus a regression test that
models the driver's real types.

## Not yet live-verified ⚠️

- **MariaDB** — partially closed. The **`information_schema.innodb_lock_waits`
  branch is live-verified** (2026-08-04, real MariaDB 11.8.8): flavor detected
  as `mariadb`, a genuinely contended row lock produced the right wait-for edge
  (blocked thread 11 on blocking thread 10, matching the server's own
  `innodb_lock_waits`), the RCA named the root blocker with its real wait, and
  the MySQL-only columns came back **`null` rather than `""`** — the branch
  reports "this flavour cannot supply it", not "it is empty". A real MariaDB
  deadlock was parsed correctly too (and exposed the `MariaDB thread id`
  spelling bug, below). **`SHOW SLAVE STATUS` on a real MariaDB replica is now verified**
  (2026-08-12, real MariaDB 11.8.8 primary/replica pair): `doctor` identified
  each end correctly, `repl status` matched the server's own output field for
  field, and a genuinely broken applier (`Table 'shop.orders' doesn't exist`)
  surfaced as `lastSqlErrno: 1146` with the full message and the right RCA cause
  — with `secondsBehindSource: null` rather than `0` while the SQL thread was
  stopped. **That run also found a real defect**: on MariaDB every GTID field was
  null, so a replica running `Using_Gtid: Slave_Pos` / `Gtid_IO_Pos: 0-1-6` was
  indistinguishable from one not using GTID. `usingGtid` / `gtidIoPos` (per
  channel) and `gtidCurrentPos` / `gtidStrictMode` (global) are now reported, and
  MySQL 8.4.11 was re-checked to confirm its own answer did not move.
- ~~**Replication** (`replication_lag_rca`, `repl status` against a real replica)~~
  — **closed 2026-08-03 against a real MySQL 8.4.11 primary/replica pair with
  GTID replication. No defects found.** Recorded because a clean result is
  evidence too:
  - `doctor` identified each end correctly (`role: replica (seconds behind
    source: 0)` vs `primary/standalone`); `repl status` returned the full
    record (GTID sets, relay-log space, thread states) and the primary side
    listed its connected downstream replica.
  - A **deliberate `SOURCE_DELAY=120`** was reported as *"intentional apply
    delay configured"*, not as a lag incident — the distinction that decides
    whether anyone gets paged.
  - Replication was then genuinely **broken** by colliding a row written
    directly on the replica with one replicated from the primary
    (`Last_SQL_Errno: 1062`). The RCA reported `sqlThreadRunning: false`, named
    duplicate-key/schema divergence as the cause, and advised repairing rather
    than skipping the event. `secondsBehindSource` came back **null, not 0** —
    the difference between "no lag" and "unknown while stopped".
- ~~**Lock waits** (`lock_wait_rca`) — needs deliberately contended transactions.~~
  **Verified 2026-08-04 on BOTH flavours** with genuinely contended
  transactions: a real row-lock wait (MySQL 8.4.11) and a real deadlock produced
  on MySQL 8.4.11 **and** MariaDB 11.8.
  - The wait-for read matched ground truth exactly (blocked thread 21 waiting on
    thread 20, matching `performance_schema.data_lock_waits`), and the RCA named
    the right root blocker with its real 47-second wait. The MySQL-only columns
    are genuinely populated (`objectSchema: labdb`, `objectName: accounts`) —
    the data the MariaDB branch cannot supply, so the flavour split is real and
    not just two code paths returning the same thing.
  - **Two defects were found in the deadlock parser, which had never been run
    against real `SHOW ENGINE INNODB STATUS` output.** (1) `transactions[].query`
    carried InnoDB's own bookkeeping — it began "mysql tables in use 1, locked 1
    LOCK WAIT 3 lock struct(s), heap size 1128, ..." before reaching the actual
    UPDATE — because every line before the lock listing was folded into a field
    named `query`. (2) `detectedAt` carried the trailing thread handle
    ("2026-08-04 05:25:29 136464230757952"), so it was not a parseable
    timestamp. The unit fixture was **idealised**: it put the statement directly
    under the TRANSACTION header, a shape no real server emits, which is why the
    parser passed. Fixed by anchoring on the thread-id line and extracting the
    timestamp; the fixture is now verbatim real output.
  - **The first fix was MySQL-only and MariaDB caught it**: MariaDB writes
    `MariaDB thread id`, MySQL writes `MySQL thread id`, so anchoring on the
    MySQL spelling sent MariaDB down the fallback path and reported the entire
    thread-id line as the query. Both spellings now match, verified live on
    both servers.
- Privilege-degradation paths and `performance_schema = OFF` behaviour.

## Governance hardening — local synthetic verification (2026-10-30)

The shared governance tests exercise a durable `pending` row before a write, refusal when the audit DB cannot persist that row, a visible pending row after finalization failure, explicit reconciliation to `unknown`, async/preview parity, result minimization, and metadata-only telemetry with `AIOPS_WORKFLOW_ID`. The tests use a temporary SQLite DB and synthetic tools; they do not claim a new live upstream write was performed. Existing audit rows and rotated archives from earlier releases are not automatically scrubbed. A pending intent from another process is never auto-reconciled. On POSIX the rotation/intent lock spans processes; on Windows it currently protects only threads in this process.


## MCP execution outcome consistency — 2026-12-27

The shared adapter now executes the SDK tool callable once without result
conversion, waits for the original governed value to complete audit/undo,
then uses SDK metadata conversion and projects explicit execution errors or
outcomeUnknown into isError=true. Ordinary business lists or strings are not
classified by searching their content. Legacy list/text failures have internal
carriers; JSON shapes are retained. Unknown list failures add outcomeUnknown
and the existing verify-before-retry note to their error item. Audit keeps
summary-only error/unknown metadata and does not record false failure undo.
This corrects implementation of the existing outcome contract; no authorization
switch, approval gate, audit bypass or automatic retry was introduced.

The new test_mcp_execution_outcomes.py regressions fail against this repository's
pre-fix HEAD. They cover explicit unknown without an error field, null and
nested item-error successes, raw value compatibility and real stdio sessions.
A synthetic mutation checks durable pending intent before its one execution,
final audit status and no undo on failure. Synthetic failures use this tool's
own existing exception classification; no production requests or faults are
involved. Read-only previews have no uncertain-exception handler and skip that
specific case while still testing explicit unknown result projection. These
are local protocol tests, not newly claimed live platform acceptance.

Release validation for 0.13.1: 417 passed in 178.63s (0:02:58). Ruff, Bandit (zero Medium+)
and all five root gates passed. Fresh outside-checkout wheel installation with
site-packages imports and the resolved MCP SDK passed the outcome suite;
additional declared-return-schema regressions passed in source and installed
environments. This is local protocol evidence, not new live platform testing.


## CLI input and current documentation — 2026-12-29

The new `test_cli_secure_inputs.py` contract covers encrypted stdin storage,
hidden-prompt compatibility, legacy argv warnings on stderr, whitespace and
line-ending handling, bounded reads, and failure before password resolution
or storage for invalid inputs. These use synthetic credentials and isolated
stores; they add no live platform acceptance or production fault evidence.
The original credential path failed the new regressions before the correction.

Current installation examples and capability claims were reviewed separately
from historical verification records. Vendored governance source, platform
operations, authorization, risk levels, budgets and undo design are unchanged.
Full release validation and actual channel acceptance are recorded separately.

Release-candidate validation after the 0.13.2 bump: the locked full
suite passed (461 collected cases), Ruff passed, and Bandit reported zero
Medium-or-higher findings. A fresh outside-checkout installation of the built
wheel matched all Python source hashes and passed the MCP outcome tests.
All 35 tool suites and all five handbook gates passed for this batch.
