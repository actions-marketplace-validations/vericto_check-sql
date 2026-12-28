# Changelog

All notable changes to the Vericto SQL Check action are documented here. The
format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-19

**The default CLI moves to 2.4.2, so the build attestation of the downloaded
CLI is confirmed instead of only warned about.** `uses: vericto/sql-check@v1`
moves to 1.5.0. Inputs, outputs and exit codes are unchanged, and online checks
are unchanged: they use your workspace's rules on the server's engine, as
always. **Offline verdicts can change** (see "Upgrade notes"). Workflows that
pin `cli-version` keep the version they pin. The rest of the release repairs
the pull request checks: the `CLA` check could leave a pull request waiting
forever, and the documentation and the provenance check still named the
repositories' former paths.

### Upgrade notes

- **Offline verdicts can change.** The default CLI moves from 2.0.0 (engine
  5.0.0) to 2.4.2 (engine 5.1.0). CLI 2.3.0 is where that lands, and it caps
  schema DDL differently, so an offline run (`offline: true`, or no credential
  with `offline: auto`) can now fail with exit 1 on SQL it passed before.
  Nothing that 2.0.0 blocked passes now. From the
  [CLI 2.3.0 behaviour changes](https://github.com/vericto/cli/blob/main/CHANGELOG.md#230---2026-11-15),
  for the files this action checks:
  - **Schema DDL outside a migration file blocks.** The cap that reported
    `DROP TABLE`, `ALTER TABLE … DROP COLUMN / RENAME / DROP CONSTRAINT /
    ALTER TYPE`, `DISABLE TRIGGER` / RLS, `DROP INDEX` without `IF EXISTS`,
    Snowflake `CREATE OR REPLACE` and retention changes, and the SQLite safety
    pragmas as FLAGGED now applies to migration files only. Any other `.sql`
    file the `files` or `changed` selection picks up — a schema snapshot, a
    view definition, an ad-hoc script — is checked like SQL that runs against
    the database, where those rules block.
  - **`TRUNCATE`, `DROP SCHEMA` and `DROP DATABASE` block everywhere**,
    migration files included (engine 5.1.0 no longer lets the cap soften
    VERICTO-011 / 012, and VERICTO-012 now also covers `DROP DATABASE`).
  - **A `WHERE` that keeps every row of its own table blocks** like no `WHERE`
    (VERICTO-003 / 030 / 042): `id IN (SELECT id FROM users)` on `users`,
    `= ANY (…)`, `EXISTS (SELECT 1 FROM users)`,
    `x IS NULL OR x IS NOT NULL`.
  - **SQL Server `DELETE TOP (n)` is evaluated** instead of being a parse
    error: `DELETE TOP (10) FROM t` without `WHERE` blocks (VERICTO-001).
- **What counts as a migration file**, and so keeps the cap: one of its
  directories is `migrations`, `migration` or `migrate` (any case), its name
  is a Flyway (`V2__x.sql`, `U2__x.sql`, `B1__x.sql`, `R__x.sql`) or
  golang-migrate (`1_x.up.sql`, `1_x.down.sql`) name, or it is under a path
  listed in the new `.vericto.toml` key **`migration_paths`** (relative to the
  repository root), for example `migration_paths = ["drizzle", "sql/changes"]`.
  A failure on a schema DDL rule outside a migration adds a `note:` line that
  says how a migration is recognised.
- **To see what moves before it fails a run**, pin `cli-version: "2.0.0"` for
  one more release, or run `vericto check --offline --monitor` over the same
  selection locally. A statement that is meant to run can be allowed with an
  inline `-- vericto:ignore[RULE] reason`, a baseline, `fail_on` in
  `.vericto.toml`, or, online, in the workspace's rules.
- The number of standard rules (42) and their default severities are
  unchanged, and offline reports and the job summary's `Mode` row name engine
  `5.1.0` and `ruleset_version` `standard@engine-5.1.0` (was `5.0.0` and
  `standard@engine-5.0.0`).

### Changed

- **The default `cli-version` moves to 2.4.2, so the build attestation is
  actually confirmed.** The provenance check was repaired to ask about
  `vericto/cli`, but 2.4.2 is the first default that can satisfy it. CLI releases
  have carried attestations since v1.5.1; the ones from before the repository was
  renamed are indexed under the account that signed them, so
  `gh attestation verify --repo vericto/cli` fails on the 2.0.0 asset and
  succeeds on 2.4.1 and later. Pinning an older `cli-version` still works and
  still falls back to a warning, since the SHA-256 gate is the hard one.
  Verified on 2.4.2: offline mode reports the same 42 standard rules at their
  default severities (engine 5.1.0), and `vericto --version` prints `vericto
  2.4.2`. Workflows that pin `cli-version` keep the version they pin; inputs,
  outputs and exit codes are unchanged.

### Fixed

- **The CLA check can no longer leave a pull request waiting forever.** Since
  2026-12-02 GitHub blocks `pull_request_target` by default in public
  repositories, so the CLA run ended in `startup_failure`: no jobs, no logs,
  and a required check that never reports does not fail a pull request, it
  stalls it. `recheck` could not clear it either, because it only re-ran runs
  whose conclusion was `failure`. The `recheck` path now publishes the `CLA`
  commit status itself and re-runs `startup_failure`, `cancelled` and
  `timed_out` runs as well.
- Documentation links that pointed at the repository's former names:
  `vericto/check-sql` is now `vericto/sql-check` and the CLI is
  `vericto/cli`, not `vericto/vericto-cli`. Every `uses:` line, issue
  template, `SECURITY.md` link, `NOTICE` and the CLA privacy notice name the
  current paths. GitHub redirects the old ones, so nothing was broken, but a
  `uses:` line a reader copies should name the repository that serves it. The
  wrong-verdict and engine-security links also pointed at
  `vericto/vericto-engine` instead of `vericto/engine`.
- **The build attestation of the downloaded CLI is verified again.**
  `scripts/install.sh` asked `gh attestation verify --repo vericto/vericto-cli`,
  but the CLI repository is `vericto/cli` and a Sigstore certificate names the
  repository it was built from, so the check could only fail. It is advisory
  (the SHA-256 gate is the hard one), so every run logged a warning instead of
  confirming provenance. The download URL was unaffected: GitHub redirects the
  former name. `scripts/install.sh`, its tests and the `cli-version`
  description now name `vericto/cli`.
- `release.yml`'s comment and the `cli-version` input description still named
  `vericto/check-sql` and `vericto/vericto-cli`.
- `.github/CODEOWNERS` listed `@vericto`, the organisation rather than an
  account that can own code. GitHub reported it as an unknown owner and ignored
  the line, so no review was ever requested; it now lists the maintainer
  accounts.
- The CLA check exempts `vericto-admin` as well. It is a maintainer account
  that has authored merged commits here, and without the exemption its own
  pull requests would have been asked to sign the CLA.
- **The CLA workflow creates its signatures branch instead of assuming it.**
  `cla-signatures` did not exist. Reading signatures tolerated that (a 404
  means nobody has signed), but writing one did not, so the first outside
  contributor to sign would have thrown and failed the required `CLA` check
  with no way to recover. The branch is now created on demand as an orphan
  commit, which also self-heals if it is ever deleted.

### Added

- `startup-failure-guard.yml`: a daily job that fails when any workflow run in
  this repository ended in `startup_failure`, so a trigger the organisation's
  Actions event policy does not allow is noticed the next day instead of after
  days of silently blocked pull requests.

## [1.4.1] - 2026-11-16

### Changed

- Marketplace branding colour `blue` → `gray-dark`, to match the new Vericto
  ink identity. No behaviour change.

### Removed

- `mcp-registry/`. It held a copy of the MCP Registry entry so a reader could
  "see exactly what is listed", but it had fallen to `1.1.0` while the registry
  serves `1.2.0`, so it showed the opposite. The published manifests now live
  in [vericto/mcp](https://github.com/vericto/mcp), which the registry entry
  itself points at. Publishing is unaffected: it uses DNS namespace
  verification for `vericto.com`, not anything scoped to this repository.

## [1.4.0] - 2026-11-10

**The default CLI moves to 2.0.0, which is open source under the AGPL.**
`uses: vericto/sql-check@v1` moves to 1.4.0. Workflows that pin `cli-version`
keep the version they pin. Inputs, outputs and exit codes are unchanged, and
online checks are unchanged: they use your workspace's rules on the server's
engine, as always. **Offline verdicts can change** (see "Upgrade notes").

### Upgrade notes
- **Offline verdicts can change.** CLI 1.13.0 moved offline mode to
  `vericto-engine` 4.7.0 (from 4.3.0, the engine in CLI 1.12.0), and 2.0.0
  embeds engine 5.0.0, which changes no rule, severity or evaluation code from
  4.7.1. The engine's standard rules now see the same destructive operation
  through more equivalent SQL forms, so an offline run (`offline: true`, or no
  credential with `offline: auto`) can now fail with exit 1 on SQL it passed
  before. Examples from the
  [CLI 1.13.0 upgrade notes](https://github.com/vericto/cli/blob/main/CHANGELOG.md#1130---2026-10-31),
  with what CLI 1.12.x reported:
  - `DELETE FROM users WHERE NULL IS NULL` is BLOCKED by VERICTO-003 (was
    ALLOWED);
  - `UPDATE users SET active = false WHERE 1 IN (1, NULL)` on MySQL by
    VERICTO-030 (was ALLOWED);
  - `... WHERE status = 'active' OR NULL IS NULL` by VERICTO-090 (was FLAGGED
    by VERICTO-050);
  - Snowflake `INSERT INTO t (SELECT * FROM s)` by VERICTO-040 (was FLAGGED by
    VERICTO-051);
  - SQL Server `SELECT * INTO #users_copy FROM users` by VERICTO-084 (was
    FLAGGED by VERICTO-050).

  All five were re-checked with CLI 1.12.0 and 2.0.0 before this release.
  To see what moves before enforcing, run `vericto check --offline --monitor`
  once locally, or keep `cli-version: "1.12.0"` until you have. Intentional
  copies and all-row operations can be allowed with an inline
  `-- vericto:ignore[...]` or a baseline, or, online, in the workspace's rules.
  The number of standard rules (42) and their default severities are
  unchanged.
- Offline reports, and the job summary's `Mode` row, name engine `5.0.0` and
  `ruleset_version` `standard@engine-5.0.0` (was `4.3.0` and
  `standard@engine-4.3.0`).

### Changed
- The default `cli-version` is now **2.0.0** (was 1.12.0). Its assets keep the
  names and the `.sha256` format `scripts/install.sh` expects on all six
  runner targets; the download is verified as before, against the release's
  `.sha256` file before extraction, and the installed binary must report
  `vericto 2.0.0`. The 2.0.0 assets were checked against their `.sha256` files
  and Sigstore build attestations before this release. The CLI's other
  changes since 1.12.0 do not affect the action: it always runs
  `vericto check`, never a bare `vericto` (which exits 0 from CLI 1.13.3), and
  the CLI's pre-commit hooks (1.13.1) are a separate way to run it.
- The action's own test fixtures give the same verdicts with 2.0.0 as with
  1.12.0: `DELETE FROM users` is BLOCKED by VERICTO-001 offline, and the other
  fixtures pass.
- README (and the Marketplace listing, which shows it): the top now says what
  the action does in one line, that no account is needed, a minimal offline
  workflow to copy (9 lines, `offline: true` and `upload-sarif: false`, so it
  needs no `permissions`) and a demo GIF of `vericto check --offline` on a
  `DELETE` without `WHERE` (BLOCKED) and a `DROP TABLE` (FLAGGED). The
  previous no-account quick start, with Code Scanning, is now "Full setup (no
  account)"; the API key and OIDC sections follow unchanged. Pins `@v1.4.0`
  (Versioning, SHA pin example).
- New `docs/assets/`: the demo GIF (about 140 KB) and the `vhs` tape that
  records it with the real CLI, so it can be re-recorded for a new CLI pin.
- `mcp-registry/server.json`: the entry is listed as `com.vericto/mcp`
  (formerly `com.vericto/sql-firewall`), version 1.1.0, with the registry's
  current title, description, icons and API key description.

### License
- **The default CLI, 2.0.0, is open source under the GNU Affero General Public
  License, version 3 only (AGPL-3.0-only),** and free to use in production,
  including commercially; a commercial license from Vericto S.A.S. is
  available for closed or embedded use. Earlier CLI releases keep their
  license: FSL-1.1-ALv2 for 1.10.0 to 1.13.3 (including 1.12.0, the default of
  action 1.2.0 to 1.3.0) and the Elastic License 2.0 for 1.9.1 and earlier.
  The action itself stays under the Apache License 2.0. README (English and
  Spanish) and `TRADEMARKS.md` say so.

## [1.3.0] - 2026-10-30

**Check SQL without an account.** A new `offline` input runs
`vericto check --offline`: the engine built into the CLI applies Vericto's
standard rules on the runner, with no API key, no account and no request.
`uses: vericto/sql-check@v1` moves to 1.3.0. Workflows with a credential are
unchanged: they check online, as before.

### Added
- **`offline` input** (`auto`, `true` or `false`; default `auto`).
  - `true`: always offline. Combined with `api-key` or `oidc: true` it is a
    usage error (exit 2); a job-level `VERICTO_API_KEY` is not used (a notice
    says so). `api-url`, `timeout` and `workspace` are not used offline.
  - `auto`: online when `api-key`, a job-level `VERICTO_API_KEY` or
    `oidc: true` is set; **offline when none is**, with a warning annotation
    (in 1.2.0 that was exit 3). See "Changed" below.
  - `false`: always online; no credential is exit 3, as in 1.2.0.
  - Offline needs CLI 1.9.0 or later (1.11.0 on Windows runners). With an
    older pinned `cli-version`, `offline: true` is exit 2 and `auto` without
    a credential stays exit 3, each saying why.
- **`mode` output**: `online` or `offline`.
- **Offline in the job summary**: a `Mode` row (with the engine version read
  from the SARIF or JSON report) and one line on what an account adds
  (custom rules, business policies, sensitive columns, check history and
  audit in the dashboard). Annotations, the SARIF upload, the finding counts
  and the other outputs work offline as online.
- Self-tests on every runner with the real CLI: no account (`auto`, exit 1 on
  the fixtures' DELETE, `mode: offline`) and `offline: true` (exit 0).

### Changed
- **No credential at all now checks offline instead of failing with exit
  3**, unless `offline: false` is set. The action cannot tell an empty secret
  from a missing one, so `api-key: ${{ secrets.VERICTO_API_KEY }}` with the
  secret unset, or a pull request from a fork, now gets an offline check (and
  a warning) instead of a failure. Set `offline: false` where a missing
  credential must fail the job, as in 1.2.0.
- **A configured credential never falls back to offline.** A rejected key or
  OIDC login is still exit 3, and an unreachable API still exit 4, so a gate
  never weakens silently.
- A job-level `VERICTO_OFFLINE` still never chooses the mode: with a
  credential it is ignored, with a warning that points to `offline: true`.
- The plain-http `api-url` warning is only shown when the check runs online.
- The action's description (Marketplace) says no account is needed.
- README: a no-account quick start first, then the API key and OIDC; an
  "Offline and online" comparison and a mode table replace "Offline mode is
  not used".

## [1.2.0] - 2026-10-25

**The default CLI moves to 1.12.0, and Windows ARM64 runners are supported.**
`uses: vericto/sql-check@v1` moves to 1.2.0. Workflows that pin `cli-version`
keep the version they pin. Inputs, outputs and exit codes are unchanged.

### Security
- The default `cli-version` is now **1.12.0** (was 1.8.2). Among the CLI
  changes since 1.8.2 that reach this action: 1.12.0 updates rustls-webpki and
  webpki-roots (RUSTSEC-2026-0382, RUSTSEC-2026-0381), so the TLS connection
  to the Vericto API no longer trusts distrusted intermediates; 1.11.0 checks
  SQL files saved with a UTF-8 byte-order mark instead of letting them through
  as a parse error, and reads UTF-16 files with a BOM. See the
  [CLI changelog](https://github.com/vericto/cli/blob/main/CHANGELOG.md#1120---2026-10-22).
  The download is verified as before, against the release's `.sha256` file
  before extraction; the 1.12.0 assets were checked against `sha256.sum` and
  their Sigstore build attestations before this release.
- **A job-level `VERICTO_OFFLINE` is ignored.** CLI 1.9.0 added an offline
  mode (`--offline` or `VERICTO_OFFLINE=1`) that checks with the embedded
  engine's standard rules only, without the workspace's custom rules,
  overrides, sensitive columns or audit trail. With the variable set on the
  job, the action would have checked offline with an `api-key`, or failed with
  exit 2 with `oidc: true`. `check.sh` now unsets it before running the CLI and
  logs a warning when it was set, so the action always checks online. The
  rest of the 1.9.0 change does not affect the action: in CI a missing
  credential is still exit 3 (the action fails with 3 before the CLI runs),
  and an unreachable API is still exit 4, never an offline verdict.

### Added
- **Windows ARM64 runners** (`windows-11-arm`), with CLI 1.11.0 or later,
  which publishes a native `vericto-cli-aarch64-pc-windows-msvc.zip`. With an
  older `cli-version` on Windows ARM64, the action stops with exit 2 and says
  so instead of failing on a missing download.

### Changed
- Reports from CLI 1.9.0 and later carry the check mode: JSON has top-level
  `mode` and `engine_version`, SARIF a run `properties` bag. The action's
  outputs (`blocked`, `flagged`, `monitored`, `parse-errors`, `result`) are
  read from the same fields as before and are unchanged.
- CLI 1.11.0 reports Windows paths with `/` in SARIF and annotations, so on
  Windows runners Code Scanning annotations attach to files like on Linux.
- The test fixtures (the stand-in CLI, the `file://` release in
  `test/install-test.sh`, the versions in `test/resolve-test.sh`) and the
  example in the `cli-version` error message use 1.12.0. The CI self-test runs
  on `windows-11-arm` too, and its unreachable-API case sets
  `VERICTO_OFFLINE=1` on the step to prove it is ignored.

### Fixed
- The README and the 1.1.0 notes said the Vericto CLI was under the Elastic
  License 2.0 "up to 1.9.0". Per the CLI's `LICENSING.md`, versions 1.9.1 and
  earlier are under the Elastic License 2.0 and 1.10.0 and later under
  FSL-1.1-ALv2. The README (English and Spanish) now says so; the default CLI,
  1.12.0, is under FSL-1.1-ALv2.

## [1.1.0] - 2026-10-18

**Now open source under the Apache License 2.0.** From this version on, the
action is licensed under the Apache License, Version 2.0 (SPDX `Apache-2.0`)
instead of the Elastic License 2.0. **All previously released versions, 1.0.3
and earlier, remain under the Elastic License 2.0.** No change in behavior:
the inputs, outputs and the default `cli-version` (1.8.2) are those of 1.0.3.
`uses: vericto/sql-check@v1` moves to 1.1.0.

### Changed
- **License: Apache-2.0.** `LICENSE` is the Apache License 2.0 text from
  apache.org, verbatim, which GitHub and the Marketplace detect as
  `Apache-2.0`. New `NOTICE` (product name and copyright, Vericto S.A.S.) and
  `TRADEMARKS.md`: the license grants no right to the Vericto name or logo.
- The Vericto CLI that the action installs keeps its own license (the
  Functional Source License from CLI 1.10.0, the Elastic License 2.0 up to
  1.9.0); the README says so.
- Every script, including the test stand-in CLI, starts with
  `SPDX-FileCopyrightText` and `SPDX-License-Identifier: Apache-2.0` lines (the
  REUSE convention).
- README (License section, in English and Spanish) and CONTRIBUTING name the
  new license. Contributions are accepted under the Apache License 2.0
  (inbound = outbound, its section 5); no contributor agreement is needed.

## [1.0.3] - 2026-10-18

### Security
- The default `cli-version` is now **1.8.2** (was 1.7.1). vericto-cli 1.8.2
  fixes leaks in sanitized mode: in some dialect-specific cases (Snowflake
  and MySQL backslash escapes, MySQL double-quoted strings, Oracle
  quote-delimited strings, dollar-quoted strings, comments, prefixed literals
  and numbers, unterminated quotes) part of a literal was sent as written. In
  1.8.2 the sanitized telemetry no longer leaks literal fragments. See the
  [CLI changelog](https://github.com/vericto/cli/blob/main/CHANGELOG.md#182---2026-10-18).
  Workflows that pin `cli-version` are unaffected and keep the version they
  pin; with a `sanitized` workspace, pin 1.8.2 or later. Nothing changes for a
  workspace in `raw` mode.

### Changed
- The test fixtures (the stand-in CLI, the `file://` release in
  `test/install-test.sh`, the versions in `test/resolve-test.sh`) and the
  example in the `cli-version` error message use 1.8.2. The CI self-tests and
  the checksum gate read the version from `action.yml`, so they run against
  1.8.2.

## [1.0.2] - 2026-10-18

### Fixed
- Multi-line inputs no longer pass validation. The validators matched with
  `grep`, which works line by line, so a `cli-version`, `dialect`, `timeout`,
  `api-url`, `workspace` or `since` with a line break passed as long as one of
  its lines was valid; `check.sh` then handed the CLI one argument with a
  newline in it (not a shell injection, but validation was defeated), and
  `resolve.sh` stopped with exit 1 at `set_output` instead of the input error.
  A value containing a line feed or a carriage return, including a trailing
  one, is now an input error (exit 2) with the input's usual message. All
  validators share one whole-value helper, `matches` in `scripts/lib.sh`
  (bash `=~`, bash 3.2 and 5.x). If a workflow passes one of these inputs as a
  YAML block scalar (`dialect: |`), which adds a trailing newline, write it on
  one line instead.
- `check.sh` no longer aborts with "VA_FILES: unbound variable" (exit 1) on
  bash 4+ when `VA_FILES` is unset. Only direct runs of the script were
  affected; `action.yml` always sets it.

### Added
- Offline unit tests for every script (`test/lib-test.sh`,
  `test/resolve-test.sh`, `test/verify-checksum-test.sh`,
  `test/install-test.sh`, `test/check-test.sh`), with a stand-in CLI and a
  `file://` release fixture, run in CI on Linux and macOS and covered by
  shellcheck. Line coverage of `scripts/` measured with kcov: 21% to 97%. No
  behaviour change.

## [1.0.1] - 2026-10-12

### Changed
- Shorter `description` in `action.yml` (under 125 characters), as the GitHub
  Marketplace requires. No behaviour change.

## [1.0.0] - 2026-10-12

### Added
- Composite action wrapping `vericto check` from the Vericto CLI, pinned to
  CLI **1.7.1**, on Linux (x64, arm64), macOS (x64, arm64) and Windows (x64)
  runners.
- Install step that downloads the release asset for the runner, verifies its
  SHA-256 against the release's `.sha256` before extracting it, runs
  `gh attestation verify` when it can (advisory), and caches the verified
  download with `actions/cache`.
- Inputs: `api-key`, `oidc`, `workspace`, `files`, `changed`, `since`,
  `dialect`, `baseline`, `format`, `upload-sarif`, `api-url`, `timeout`,
  `cli-version` and `working-directory`.
- Outputs: `exit-code`, `result`, `sarif-file`, `report-file` and the finding
  counts `blocked`, `flagged`, `monitored` and `parse-errors`.
- Changed-files base for `pull_request`, `merge_group`, `push` and other
  events; glob patterns (including `**`) and directories in `files`.
- SARIF upload to Code Scanning, with paths made relative to the repository
  root, and a job summary.

[Unreleased]: https://github.com/vericto/sql-check/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/vericto/sql-check/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/vericto/sql-check/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/vericto/sql-check/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/vericto/sql-check/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/vericto/sql-check/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/vericto/sql-check/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/vericto/sql-check/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/vericto/sql-check/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/vericto/sql-check/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/vericto/sql-check/releases/tag/v1.0.0
