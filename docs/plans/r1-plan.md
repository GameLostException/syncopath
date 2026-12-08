# R1 — Plan

- **Status:** Draft, for the engineer's review. Built from the
  [R1 spec](../specs/r1-correctness-offline-docs.md), accepted 2026-12-07.
- **Decisions:** [ADR-0002](../decisions/0002-three-way-reconcile.md) (accepted),
  [ADR-0005](../decisions/0005-settings-apply-by-restarting-the-account.md) (proposed)

## Design in short

`sync_engine.py` (1,574 lines) is split, as ADR-0002 proposes, into:

| Module | Role | I/O |
|--------|------|-----|
| `snapshot.py` | Builds the local and Drive views of a set of paths. The local view uses an MD5 cache keyed on size and mtime. The Drive view uses the listing cache plus the Changes API. | Reads only |
| `planner.py` | `plan(base, local, drive) -> list[Action]`. The spec's rule table, as a pure function. | None |
| `executor.py` | Applies one action at a time. Each action is idempotent, and the base is written only after success. | Disk, Drive |
| `native_docs.py` | Export format, link file, re-import, PDF fallback. | Through the executor |
| `sync_engine.py` | Wires them together. Events mark paths dirty; dirty paths are planned in the next batch; the full pass plans everything. | — |

Deletion actions call the existing deletion code unchanged. Its tests are the safety net.

## Tasks

Each task ends with the test suite green on CI. Tests cite the spec's criteria.

| # | Task | Depends on | Done when |
|---|------|-----------|-----------|
| 1 | **State v2 migration.** New columns: `kind` (file / native / link / conflict), `drive_revision` (content revision of a Google document at export), `export_md5` (hash of what was exported or re-imported). Migration in place with a schema version in `metadata`; `export_format` per account in config. | — | A v1 database from today's tests opens, migrates, and the first pass transfers nothing (Must-not #2) |
| 2 | **Planner.** Pure function and one table test per spec row, plus rename/move detection by hash. | 1 | AC-1, AC-4, AC-8, AC-9 table tests pass |
| 3 | **Snapshots.** Local walk with MD5 cache; Drive view from cache and changes; dirty-set API. | 1 | Unit tests; a 10,000-file folder snapshots in under 5 s on the second pass |
| 4 | **Executor.** download, upload, rename/move both ways, keep-both, link, and delegation to the deletion code; base written last. | 2, 3 | AC-3, AC-6; the crash test of AC-5 (stop between each step, restart, compare) |
| 5 | **Switch the engine.** Events become dirty marks; reconcile becomes the full pass. Remove `_download_or_conflict`, `_save_conflict`, the mtime winner, and the event-specific upload paths. | 4 | AC-2; all 182 existing tests pass, except the ones that assert the old mtime-winner rule, which are rewritten to AC-6 |
| 6 | **Conflicts visible.** Issues-tab entry and a "Conflicts (N)" count in the tray. | 5 | AC-7 |
| 7 | **Native documents.** Export map per format (ODF default for new accounts, OOXML kept for existing ones); `.gdoc.desktop` link files; re-import via `files.update` with the ODF/OOXML media; skip when the MD5 equals `export_md5`; one-time warning; PDF fallback; format switch. | 5 | AC-10 to AC-19, against the mock Drive extended with conversion and revisions |
| 8 | **Settings.** Config watcher; per-account stop/start (ADR-0005); `log_level`; `default_*`; drop `conflict_resolution` from Preferences. | — (parallel to 2–7) | AC-20 to AC-23 |
| 9 | **Per-account OAuth client.** Use it at sign-in and refresh. | — (parallel) | AC-24 |
| 10 | **Docs.** User manual (conflicts, offline documents, formats, link files), architecture (modules, schema v2), spec and ADR status, AUDIT changelog. | 6–9 | Docs audit clean; the spec says "Implemented" |

Tasks 8 and 9 touch neither the engine nor the state, so they can be separate pull requests
first. Tasks 1–5 form one change, kept on its own branch until task 5 is green. The old and the
new engine never coexist on master.

## Risks

- **Detecting a content change in a Google document.** Drive gives no MD5 for them. `version`
  also moves on renames and sharing changes, and `modifiedTime` moves on renames. Task 7 starts
  with a spike against a real account to pick the field (the revisions list's
  `headRevisionId`, or `version` filtered through the changes feed). Until then, a document
  renamed on Drive while edited locally may raise a false conflict. That is safe (both kept),
  just noisy.
- **ODF round trips.** Re-import loses comment anchors (accepted, BRD §8 question 2). The spike
  also measures whether an unchanged round trip alters the document; AC-14 stops that from
  happening by accident, but not on a real edit.
- **Size of task 5.** It replaces the core. The 36 deletion tests and the 2026-11-09 regression
  tests must stay unmodified, except where the spec changes the behaviour (the mtime winner).
- **Integration tests on a real Drive.** The mock cannot prove import fidelity. An opt-in test
  run against a throwaway account (not in CI, no secrets in the repo) is run by hand before the
  release.

## Release

Version 0.3.0. R1 changes conflict behaviour and the default format for new accounts; it
breaks no config and no state.
