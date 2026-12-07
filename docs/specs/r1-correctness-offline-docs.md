# R1 — Correctness and offline Google documents

- **Status:** Accepted 2026-12-07
- **Date:** 2026-12-07
- **Requirements:** BRD BR-1–4, BR-10–16, BR-71, BR-73 ([docs/BRD.md](../BRD.md))

## Outcome

After R1, SyncoPath makes every sync decision the same way, from three versions of each file,
so a missed event, a crash or a restart can no longer lose or wrongly overwrite anything.
Google Docs, Sheets and Slides can be edited offline in LibreOffice: each edit goes back into
the same Google document, and when both sides changed, both versions are kept.

## Use cases

### UC-1 — Edit a file on both sides

**Actor:** the user, on two machines or with a colleague on Drive.

- **Main flow:** `plan.ods` is edited locally, and the same file is edited on Drive before the
  local edit was sent. Both versions are kept, and the user is told where the copy is.
- **Alternative:** both edits produce the same content. Nothing is copied; the file is marked
  synced.
- **Error:** the conflict copy cannot be uploaded (network down). It stays local, marked as an
  error, and is uploaded by a later pass.

### UC-2 — Work while SyncoPath is stopped or offline

**Actor:** the user, with the service stopped, the laptop asleep or no network.

- **Main flow:** the user edits, creates, renames and moves files. At the next start or
  reconnection, each change reaches Drive as what it was: an edit, a new file, a rename or a
  move. A renamed file keeps its Drive ID and history.
- **Alternative:** the same files also changed on Drive meanwhile. UC-1 applies to each one.
- **Error:** the sync folder is missing or empty at start. The deletion spec's
  unmounted-disk rule applies (no deletion, error shown).

### UC-3 — Edit a Google document offline

**Actor:** the user, in LibreOffice.

- **Main flow:** the user opens `Report.odt`, the local export of the Google Doc "Report",
  edits it and saves. SyncoPath re-imports it into the same Google Doc, as a new revision. The
  link, the sharing and the history are unchanged.
- **Alternative 1:** the Doc also changed on Drive since the export. UC-1 applies: the Drive
  version is exported again as `Report.odt`, and the local edit is kept as a conflict copy.
- **Alternative 2:** the file is saved without any content change. Nothing is re-imported.
- **Alternative 3:** the first re-import for this account shows a one-time warning that
  comments and suggestions can lose their anchors, and names where the previous revision is
  kept.
- **Error:** Drive refuses the import (unsupported content, too large). The local file is kept
  unchanged, marked as an error, and the Doc on Drive is not modified.

### UC-4 — Open the live document

**Actor:** the user, in Thunar.

- **Main flow:** next to `Report.odt` is a link file. Opening it opens the Google Doc in the
  default browser.
- **Alternative:** a Drawing, Form, Site or third-party app document has a link file only,
  plus a read-only PDF when Drive can export one.

### UC-5 — Choose the local format

**Actor:** the user, in Preferences.

- **Main flow:** the user switches an account from OOXML to ODF. Every `.docx`, `.xlsx` and
  `.pptx` export is replaced by its `.odt`, `.ods` or `.odp` export. Nothing is uploaded.
- **Alternative:** an export has a local edit not yet re-imported. The edit is re-imported
  first, then the file is re-exported in the new format.

### UC-6 — Change a setting

**Actor:** the user, in Preferences or by editing `config.yaml`.

- **Main flow:** the user changes a setting. It takes effect without restarting the service.
- **Alternative:** the user signs in with an account that has its own OAuth client. That
  client is used for sign-in and every later call.

## Done when

### The sync rules

Each file is compared in three versions:

- **base:** what was last synced, as recorded in the state database
- **local:** what is on disk now
- **Drive:** what Drive has now

"Changed" means the content changed: the MD5 for files, and the Drive content revision for
Google documents. A rename or a modification-time change alone is not a content change.

| Local vs base | Drive vs base | Result |
|---------------|---------------|--------|
| same | same | nothing |
| changed | same | upload (re-import for a Google document) |
| same | changed | download (export for a Google document) |
| changed | changed, same content | record as synced, transfer nothing |
| changed | changed, different | keep both (AC-6) |
| missing | same | local deletion — [deletion spec](deletion.md) |
| missing | changed | Drive version restored — deletion spec |
| same | in Drive's bin | Drive deletion — deletion spec |
| changed | in Drive's bin | local version uploaded as a new file — deletion spec |
| missing | in Drive's bin or gone | forget |
| new (no base) | absent | upload |
| absent | new (no base) | download |
| new | new at the same path | same content: link them; different: keep both |
| renamed or moved, same content | same | rename or move on Drive, same file ID |
| same | renamed or moved | rename or move locally |
| renamed or moved | renamed or moved elsewhere | Drive's name and place win; local content changes still apply |

- **AC-1** WHEN any combination of the table's local and Drive states occurs, THE system SHALL
  take the action in the table's row.
- **AC-2** WHEN a local or Drive change event is lost (watcher stopped, crash, missed
  notification), THE system SHALL reach the same result at its next full pass as if the event
  had arrived. A full pass runs at start and every 10 minutes.
- **AC-3** WHEN a transfer fails, THE system SHALL leave the base unchanged, so the next pass
  plans the same action again.
- **AC-4** WHEN files are renamed or moved while the service is stopped or offline, THE system
  SHALL rename or move them on Drive, keeping their file IDs. It SHALL NOT delete and
  re-upload them.
- **AC-5** WHEN the service is stopped at any moment and restarted, THE system SHALL lose no
  local edit and no Drive edit (checked by stopping it between each step of every action).

### Conflicts

- **AC-6** WHEN a file changed on both sides with different content, THE system SHALL:
  - keep the Drive version under the original name;
  - save the local version as `<name> (conflict <host> <YYYY-MM-DD HH-MM>).<ext>` in the same
    folder;
  - upload that copy to Drive as a new file.

  A second conflict on the same minute adds ` 2`, ` 3`… before the extension.
- **AC-7** WHEN a conflict copy is made, THE system SHALL log it, and list it in the account's
  Issues tab as a conflict, with the original's path, until the user removes or renames the
  copy.
- **AC-8** WHEN a file was created at the same path on both sides with no base, THE system SHALL
  link them if their content is equal, and apply AC-6 otherwise.
- **AC-9** WHEN a Google document has no base (first sync of an existing folder, state reset),
  THE system SHALL replace the local file with a fresh export if the local file is not newer
  than the document's last modification on Drive, and apply AC-6 otherwise.

### Google documents

- **AC-10** WHEN a Google Doc, Sheet or Slides document is synced, THE system SHALL write its
  export in the account's format:
  - **ODF:** `.odt`, `.ods`, `.odp`
  - **OOXML:** `.docx`, `.xlsx`, `.pptx`
- **AC-11** WHEN an account is added after R1, THE system SHALL default it to ODF. WHEN an account
  existed before R1, THE system SHALL keep it on OOXML until the user changes it.
- **AC-12** WHEN a Google document is synced, THE system SHALL write next to its export a link
  file that opens the document in the default browser when opened from Thunar.
  - The link file is never uploaded.
  - When deleted, it comes back at the next pass.
  - Deleting it never deletes the document.
- **AC-13** WHEN the export of a Google document changed locally and the document did not
  change on Drive, THE system SHALL re-import the file into the same document: same file ID, a
  new revision in its history.
- **AC-14** WHEN the export is saved with content identical to what was last exported or
  re-imported, THE system SHALL NOT re-import it.
- **AC-15** WHEN an account re-imports a document for the first time, THE system SHALL show a
  one-time warning that comments and suggestions can lose their anchors. Before each
  re-import, it SHALL log the document's previous revision so the user can restore it from
  Drive's version history.
- **AC-16** WHEN Drive refuses a re-import, THE system SHALL leave the Drive document
  unchanged, keep the local file, mark it as an error and retry it at the next pass.
- **AC-17** WHEN a document has no editable export (Drawing, Form, Site, third-party app) or
  its export is over Drive's export size limit, THE system SHALL write the link file and, when
  Drive can export one, a read-only PDF. A local change to that PDF SHALL be kept as a conflict
  copy (AC-6) and never re-imported.
- **AC-18** WHEN the user changes an account's format, THE system SHALL:
  - re-import first any export with a local change that is not re-imported yet;
  - then replace every export with the new format;
  - move the old files to the desktop trash.

  Nothing else is uploaded.
- **AC-19** WHEN the user creates a new `.odt`, `.docx` or other office file locally, THE system
  SHALL upload it as a file, without converting it to a Google document.

### Settings

- **AC-20** WHEN a setting is saved (Preferences or `config.yaml`), THE system SHALL apply it
  within 60 seconds without restarting the service. Adding or removing an account and changing
  an account's folder are excluded (BR-72, R2).
- **AC-21** WHEN `log_level` is set, THE system SHALL log at that level.
- **AC-22** WHEN an account has no value of its own for poll interval, debounce or exclusions,
  THE system SHALL use the `default_*` values.
- **AC-23** THE system SHALL no longer offer the conflict-resolution setting; a value left in
  `config.yaml` is ignored with a warning in the log.
- **AC-24** WHEN an account has its own `client_id` and `client_secret`, THE system SHALL use
  them for sign-in, token refresh and every Drive call of that account.

## Must not

- Change the behaviour of the [deletion specification](deletion.md). Its tests (AC-1 to AC-20
  there) pass unchanged.
- Re-download or re-upload an existing account's files when R1 is installed. The state
  database is migrated in place, and the first pass after the upgrade transfers only real
  changes.
- Change the emblems, their meaning or the tray menu.
- Break an existing `config.yaml`: every new key is optional.
- Upload a link file, a `.partial~` file or a file matched by an exclusion.
- Convert a file to a Google document unless it is the export of that document (AC-13).

## Sources of truth

- [docs/BRD.md](../BRD.md): requirements and the decisions of 2026-12-07.
- [docs/specs/deletion.md](deletion.md): every deletion rule.
- [ADR-0001](../decisions/0001-failed-sync-items-are-retried.md): failed items are retried.
- [ADR-0002](../decisions/0002-three-way-reconcile.md): the three-way comparison.
- Drive API v3: import formats (ODF and OOXML are importable into Docs, Sheets and Slides) and
  the export size limit.

## Decisions on the open questions

All four recommendations were accepted by the owner on 2026-12-07.

1. **What does the link file look like?** *Recommend:* `Report.gdoc.desktop`, a freedesktop
   `Type=Link` file. Thunar shows it as "Report (Google Docs)" and opens it in the browser with
   no extra software.
2. **How does the conflict show up in R1, before desktop notifications exist (R2)?**
   *Recommend:* through the log and the Issues tab (AC-7), plus a "Conflicts (N)" count in the
   tray menu. The desktop notification comes with the R2 plugin.
3. **What happens to the conflict copy of a Google document?** *Recommend:* upload it as a plain
   `.odt`/`.docx` file, not as a new Google Doc (consistent with AC-19).
4. **Is 60 seconds right for settings (AC-20)?** *Recommend:* yes. The affected account stops and
   restarts within that time; transfers in progress finish first.
