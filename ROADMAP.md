# Roadmap

## Honest assessment (2026-12-02)

Checked on 2026-12-02 by running `task gate` on `main` at fa7d43f: it ends green.

- Emolysis is in public beta. This repository is the public template format and its
  tooling; the SDK is at version 0.1.0 and template format v0 is still a draft that may
  change incompatibly before v1. No template outside this repository has been written
  against it that this repository shows.
- What works: the v0 spec (`docs/format.md`) and JSON Schemas; `validate` with 42
  validation problem codes (51 problem codes with the 9 test-stage ones), each with a
  fixture directory (38 invalid, 8 failing) that reports exactly that code; `render` for
  all eleven slot types in SQL and Python; `run_tests` on DuckDB, with SQLGlot
  transpilation for Databricks, Snowflake and Fabric entries, and a `stop` callback that
  ends a long run; the `emo-template` CLI (`validate`, `new`, `test`); one example
  (`aggregation-gold-duckdb`, two cases, three runs, passing); 7 valid fixtures,
  including Databricks, Snowflake, Fabric and Python entries.
- Numbers: 621 tests pass (`task gate`); 108 Parquet fixtures match
  `scripts/make_fixtures.py`; 25 public names in `emolysis_template_sdk.__all__`;
  DuckDB's 75 reserved words match the installed DuckDB 1.5.6.
- Identifier slot values the dialect reserves are written quoted, and SQL transpiled to
  DuckDB quotes every identifier DuckDB reserves.
- Release: `pyproject.toml` says version 0.1.0 and `task package` builds a wheel that
  contains the schemas. This repository has no release workflow and no tag, and its
  README says the package is not published to PyPI and is installed from source. Whether
  it is on a registry: not verified.
- CI: `ci.yml` runs on `ubuntu-latest` only. The latest run on `main` that checked is a
  push of 2026-11-10 (success); later scheduled runs of 2026-11-15 and 2026-11-29 on the
  same commit also succeeded.
- Local tests prove logic on DuckDB only. Nothing here runs a template on Databricks,
  Snowflake or Fabric, and SQLGlot transpilation has known gaps (see Gaps).

## Current focus

1. Write one template per production platform against v0 (Databricks, Snowflake, Fabric)
   as examples, and fix the format where it gets in the way.
2. Decide the open format questions below that block real templates: platform-only
   statements and Fabric warehouse templates.
3. Add a tag-driven release workflow and publish 0.1.x (the README still says "not
   published").

## Gaps

- No way to mark platform-only statements (`OPTIMIZE`, `VACUUM`, `CLUSTER BY`, table
  properties) so local tests skip them; today such a template fails with
  `transpile-failed`.
- Fabric warehouse (T-SQL) templates cannot be declared; every `fabric` entry is read as
  Spark SQL.
- Python entries for `databricks`, `snowflake` and `fabric` are compiled but never run;
  their test cases are skipped.
- Transpiled date arithmetic (`date_add`, `DATEADD`) returns `TIMESTAMP` on DuckDB and
  shows up as a type mismatch; authors must cast by hand.
- No escape for a literal `{{` in entry files.
- A Snowflake object created with a quoted lower- or mixed-case name cannot be named by a
  slot value; reserved words in `expression` and `expressions` values are the author's to
  quote. Spark's `enforceReservedKeywords` set to `true` is not handled.
- `profile_version`, `requires` and `forbids` are only syntax-checked; there is no
  published list of feature names.
- Floating-point columns compare exactly; there is no tolerance option.
- `emo-template test` runs template SQL and Python with the user's privileges and no
  sandbox; only the docs and `test --help` warn about it.
- The format does not say which slots a shape's templates must declare. The
  `aggregation-gold` example declares `source_table`, `target_table`, `group_by` and
  `measures`; nothing checks other templates against a per-shape list.
- `expressions` items are not checked for duplicate aliases; a duplicate fails only when
  the test runs.
- `validate` reports manifest schema errors without line numbers.
- One example template; none for the other nine shapes.
- No release workflow; not on PyPI.
- CI runs on Linux only.
- The README Status section still reads "Fresh scaffold, version 0.1.0 (2026-10-12)" and
  does not carry the public beta status line that `AGENTS.md` has.

## Done

- 2026-11-10: `AGENTS.md` says Emolysis is in public beta (pull request #8).
- 2026-10-27: `run_tests(path, *, stop=None)`; a stopped run reports `stopped` per case
  and `stopped: true` (pull request #7).
- 2026-10-25: an `expressions` item whose written form does not parse in the template's
  dialect is refused with `slot-value-invalid` (pull request #6).
- 2026-10-25: `write_identifier` and `write_table` are public; importing the package
  loads no submodule until a name is used (pull request #5).
- 2026-10-25: SQL transpiled to DuckDB quotes every identifier DuckDB reserves (pull
  request #4).
- 2026-10-25: identifier slot values that the dialect reserves are written quoted, in the
  case the dialect gives the unquoted name (Snowflake's 92 keywords, DuckDB's 75).
- 2026-10-23: a draft pull request runs its checks when marked ready (pull request #2).
- 2026-10-20: CI skips docs-only changes, cancels superseded runs and skips drafts
  (pull request #2).
- 2026-10-12: scaffold. Format v0 spec and schemas, validator, renderer, DuckDB test
  runner with SQLGlot transpilation, `emo-template` CLI, `aggregation-gold` DuckDB
  example, fixture generator, test suite with fuzzing, CI gate.
- 2026-10-12: slot type `expressions`; per-dialect literal rendering documented and
  tested; `aggregation-gold` example on `group_by` and `measures`; warning that testing
  executes templates.
