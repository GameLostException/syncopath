# SyncoPath — Business Requirements

- **Status:** Accepted 2026-12-07 (scope and §8 recommendations)
- **Supersedes:** the scope parts of `DESIGN.md` (v0.1 MVP list, non-goals) and `TODO.md`
- **Owner:** Boris

## 1. Purpose

SyncoPath is a Google Drive client for Linux that does everything the official Google Drive
for desktop client does on macOS and Windows. It then goes further where that client is weak:

- filters
- several accounts side by side
- settings that actually change behaviour
- real offline work on Google Docs, Sheets and Slides in formats that can be edited locally

**Success:** someone who moves from Drive for desktop on a Mac to SyncoPath on Linux misses
nothing, and never loses a file, an edit or a version.

## 2. Users and context

- **Primary user:** the owner. They run several Google accounts (Workspace and personal) on an
  XFCE desktop, edit office documents in LibreOffice, and sometimes work without a network.
- **Secondary users:** other Linux users who install a package and bring their own Google
  OAuth client.
- **Machines:**
  - XFCE desktops with Thunar
  - machines with no graphical session (servers, remote boxes), run headless

## 3. Scope decisions (2026-12-07)

| Topic | Decision |
|-------|----------|
| Desktops | XFCE/Thunar, plus headless (no GUI). GNOME and KDE are out of scope. |
| Integration | Plugins. The core has no desktop code; XFCE/Thunar is the first plugin. A developer guide lets anyone write their own plugin. |
| Drive-desktop parity | Stream mode, folder backup, file-manager context menu, notifications — all in scope. |
| Google native files | ODF by default (odt/ods/odp); OOXML can be chosen per account; a link file that opens the live document is created as well. |
| Offline edit of a native file | Re-imported as a new revision of **the same** Google document. |
| Conflicts | Keep both versions. Nothing is ever overwritten. |
| Filters | Name include/exclude, size min/max, folder-tree selection, direction and type rules. |
| Shared files | Syncing them stays opt-in per account (today's toggle). When on, shortcuts are followed in place, the `Shared with me/` folder is kept, and local edits are uploaded when you have writer access. |
| Stream vs Mirror | Chosen per account. |
| Distribution | Each user brings their own OAuth client; packages with a release process. |
| First release priorities | 1. Correctness. 2. Offline Docs. |

## 4. Requirements

Each requirement has an identifier, which never changes once given; a target release
(§6); and its status today: **Done**, **Partial** or **Missing**. A requirement becomes an
acceptance criterion in that release's spec.

### 4.1 Correctness and data safety

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-1 | No local or remote change is ever lost, whatever the order of events, crashes, restarts or network loss. | R1 | Partial — event handlers have no backstop (ADR-0002) |
| BR-2 | Every decision compares three versions of each file: the last synced one, the local one and the Drive one. A missed or failed event is corrected at the next pass. | R1 | Missing — ADR-0002 proposed |
| BR-3 | Work done offline (edits, creations, renames, moves, deletions) survives a restart and is sent when the network returns. | R1 | Partial — recovered by reconcile, not guaranteed for renames/moves |
| BR-4 | When a file changed on both sides, both versions are kept. The Drive version keeps the name. The local version is renamed `name (conflict <host> <date>).ext`, kept, and uploaded too. The user is notified. | R1 | Missing — newer modification time wins today |
| BR-5 | Deletions follow the [deletion specification](specs/deletion.md). | — | Done |
| BR-6 | Sync stops before the disk is full, and resumes on its own when space returns. | — | Done |
| BR-7 | An unmounted or emptied sync folder is never read as "delete everything". | — | Done |

### 4.2 Google Docs, Sheets and Slides offline

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-10 | Each native document gets an editable local file. ODF is the default (`.odt`, `.ods`, `.odp`); OOXML (`.docx`, `.xlsx`, `.pptx`) can be chosen per account. | R1 | Partial — OOXML only, fixed |
| BR-11 | Next to the editable file, a link file opens the live document in the browser. | R1 | Missing |
| BR-12 | A local edit of the exported file is re-imported as a new revision of **the same** Google document: same ID, same link, same sharing, history kept. | R1 | Missing — today the upload corrupts the native file's identity |
| BR-13 | A local file whose content has not changed is never re-imported, so a document is not degraded by round trips. | R1 | Missing |
| BR-14 | If the Google document changed on Drive since the last export, a local edit is a conflict (BR-4), not an overwrite. | R1 | Missing |
| BR-15 | A native type with no editable export (Drawings, Forms, Sites, third-party apps) gets a link file only, plus a read-only PDF when Drive can export one. | R1 | Partial — PDF only, no link file |
| BR-16 | Changing an account's format re-exports its documents without uploading anything. | R1 | Missing |

### 4.3 Filters and selective sync

Filters apply per account, and per folder where it makes sense. A filtered file shows the
"unsyncable" emblem and is never deleted on either side because of the filter.

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-20 | Name rules, both include and exclude, as glob or regex. | R2 | Partial — exclude globs only |
| BR-21 | Size rules with a minimum and a maximum. | R2 | Partial — maximum only |
| BR-22 | Selective sync: a tree of Drive folders to tick or untick. An unticked folder is not downloaded, and its local copy is removed only after confirmation. | R2 | Missing |
| BR-23 | A rule can apply in one direction only (upload-only or download-only), and can match a MIME type or a modification age. | R2 | Missing |
| BR-24 | Changing a rule applies right away, with no restart, and its effect is shown before it is applied. | R2 | Missing |

### 4.4 Sharing and shortcuts

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-30 | Syncing files shared with you stays optional per account. | — | Done |
| BR-31 | A shortcut in My Drive shows up as the real file or folder in its place. | R2 | Missing |
| BR-32 | A `Shared with me/` folder for shared items that no shortcut reaches. | — | Done |
| BR-33 | A local edit to a shared file is uploaded when you have writer access. Otherwise the file is read-only on disk, and an attempted edit is kept as a conflict copy (BR-4). | R2 | Partial — always read-only |

### 4.5 Stream mode

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-40 | Each account is either **Mirror** (full local copy, today's behaviour) or **Stream**. | R3 | Missing |
| BR-41 | In Stream mode, the whole Drive shows up as a filesystem, and a file is downloaded when it is opened. | R3 | Missing |
| BR-42 | Any file or folder can be marked "keep offline"; it is then mirrored and kept current. | R3 | Missing |
| BR-43 | The cache has a size limit; least-recently-used files that are not "keep offline" are evicted. | R3 | Missing |
| BR-44 | Offline, opening a file that isn't cached fails with a clear message, never hangs, and shows a notification. | R3 | Missing |

### 4.6 Folder backup

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-50 | Any local folder outside the sync folder (`~/Pictures`, `~/Projects`) can be backed up to Drive. | R3 | Missing |
| BR-51 | Backup runs one way, local to Drive, with the same filters (§4.3) and the deletion rules of safe mode. | R3 | Missing |

### 4.7 Desktop integration and control

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-60 | Tray icon with status, progress, pause, sync now and per-account state. | — | Done |
| BR-61 | Thunar emblems for every sync status. | — | Done |
| BR-62 | Thunar context menu on synced items: open in Drive, copy link, share, version history, keep offline (Stream). | R2 | Missing |
| BR-63 | Desktop notifications for conflicts, errors, deletions waiting for confirmation, and an expired sign-in; an activity window lists recent transfers and errors. | R2 | Missing |
| BR-64 | Headless: the daemon runs with no graphical session. A command-line tool shows status, pauses, resumes, lists pending deletions and issues, and confirms them. | R2 | Missing — ADR-0003 proposed |

#### Integration plugins

The sync core has no desktop-specific code. Everything that shows status in a desktop or
file manager, or acts from one, is a plugin.

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-65 | The core publishes a documented plugin interface. Plugins **receive** each file's sync status, each account's state, transfer progress, conflicts, deletions waiting for confirmation and notifications. Plugins **can ask** to pause, resume, sync now, get a file's Drive link, keep a file offline, and confirm or cancel pending deletions. | R2 | Missing |
| BR-66 | The XFCE/Thunar integration is the first plugin and uses only the public interface: Thunar emblems, Thunar context menu (BR-62), tray (BR-60) and notifications (BR-63). Once it exists, the core contains no Thunar, XFCE or tray code. | R2 | Missing — built into the core today |
| BR-67 | A plugin is installed by placing it in a plugin directory (or installing a package), with no change to SyncoPath. It is listed, enabled and disabled from Preferences and the command line. | R2 | Missing |
| BR-68 | A plugin that fails, hangs or is missing never stops or slows sync. The failure is logged and shown, and the plugin can be restarted. | R2 | Missing |
| BR-69 | The interface is versioned. Each plugin declares the version it needs. An incompatible plugin is refused, and a message names the version it needs. | R2 | Missing |
| BR-69a | A **plugin developer guide** (`docs/PLUGIN_GUIDE.md`) lets someone write their own plugin without reading SyncoPath's code. It covers concepts, lifecycle, the full interface reference, a complete example plugin, how to test a plugin against a fake core, and how to package and install it. CI runs the guide's example plugin so the guide cannot go stale. | R2 | Missing |

### 4.8 Accounts and settings

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-70 | Any number of Google accounts, each with its own folder, mode, filters and format. | — | Done |
| BR-71 | Every setting shown in Preferences has an effect, and takes effect without a restart. | R1 | Partial — `conflict_resolution`, `log_level`, `default_*` have no effect; everything needs a restart |
| BR-72 | An account can be added, signed in, signed out and removed from Preferences or the command line, with no restart. | R2 | Partial — adding an account needs a restart |
| BR-73 | A per-account OAuth client is honoured. | R1 | Partial — the override is ignored at sign-in |
| BR-74 | Bandwidth limit, poll interval and disk-space reserve can be set. | — | Done |

### 4.9 Distribution

| ID | Requirement | Release | Today |
|----|-------------|---------|-------|
| BR-80 | Each user brings their own OAuth client, with a step-by-step guide and an error message that names the cause (Testing mode, user not listed as a tester, expired token). | R2 | Partial |
| BR-81 | Packages for at least one distribution, built and released by CI from a tag. | R3 | Missing — `install.sh` only |
| BR-82 | Upgrades keep the state, the tokens and the settings, and migrate them when their format changes. | R2 | Missing |

## 5. Parity with Google Drive for desktop

| Drive for desktop | SyncoPath target | Ref |
|-------------------|------------------|-----|
| Mirror files | Mirror mode | Done |
| Stream files, "available offline" | Stream mode, "keep offline" | BR-40–44 |
| Several accounts (max 4) | No limit | BR-70 |
| Shared drives | Done | — |
| Shortcuts | Followed in place | BR-31 |
| Conflict → keep both | Keep both | BR-4 |
| Back up computer folders | Folder backup | BR-50–51 |
| Finder/Explorer badges | Thunar emblems, through the XFCE/Thunar plugin | BR-61, BR-66 |
| Right-click menu | Thunar context menu | BR-62 |
| Notifications, activity | Notifications, activity window | BR-63 |
| Bandwidth limits, pause | Done | BR-74 |
| Native Docs as browser links | Link file **plus** editable ODF/OOXML with re-import | BR-10–16 |
| — | Filters by name, size, folder, direction, type | BR-20–24 |
| — | Headless with a command-line tool | BR-64 |
| — | Integration plugins, with a developer guide | BR-65–69a |
| — | Safe-mode deletions through both bins | BR-5 |

## 6. Releases

- **R1 — Correctness and offline Docs.** BR-1–4, BR-10–16, BR-71, BR-73. The three-way
  planner (ADR-0002) comes first: keep-both conflicts and re-import both depend on it.
- **R2 — Control.** Filters BR-20–24, sharing BR-31/33, accounts and migrations BR-72/80/82.
  Integration starts with the plugin interface (BR-65–69a). The XFCE/Thunar plugin is built on
  it from the start, and the context menu, notifications and command-line tool (BR-62–64) are
  built inside it or on top of it, never in the core.
- **R3 — Reach.** Stream mode BR-40–44, folder backup BR-50–51, packages BR-81.

Each release gets its own specification with acceptance criteria before it is built.

## 7. Non-goals

- Shipping integrations for GNOME, KDE or other file managers. Anyone can write one as a
  plugin (BR-69a).
- Real-time co-editing: collaboration happens in the browser.
- Encryption at rest (use LUKS).
- A verified, shared OAuth app.

## 8. Decisions on the open questions

All recommendations below were accepted by the owner on 2026-12-07.

1. **Where does a folder backup go on Drive?** The public API cannot create entries in
   Drive's "Computers" section, which belongs to the official client.
   *Recommend:* a My Drive folder `Backups/<hostname>/<folder name>`.
2. **What does re-import lose?** Converting an ODF file into an existing Doc replaces its
   content: comment anchors, suggestions and some Sheets formulas can be lost.
   *Recommend:* re-import anyway (BR-12). Before each re-import, record the Drive revision ID
   in the activity window so it can be restored from version history. Show a one-time warning
   per account the first time it happens.
3. **What happens to existing accounts with the ODF default?**
   *Recommend:* existing accounts keep OOXML until the user changes it; new accounts get ODF.
   Nothing is re-exported behind the user's back.
4. **A shortcut and `Shared with me/` both reach the same item.**
   *Recommend:* it appears only where the shortcut is, never twice.
5. **How does the command-line tool talk to the daemon when headless?**
   *Recommend:* a Unix socket under `$XDG_RUNTIME_DIR`, with the tray and Preferences as
   clients of the same interface (this closes ADR-0003).
6. **What is the default cache size in Stream mode?**
   *Recommend:* 10 GB, or 10 % of the disk if that is smaller.
7. **Which package comes first?**
   *Recommend:* AUR. Flatpak's sandbox gets in the way of FUSE and of watching files under
   `$HOME`.
8. **The conflict-copy name.**
   *Recommend:* `report (conflict laptop 2026-12-07 14-05).odt`. It sorts next to the original
   and names the machine.
9. **How do plugins run: in the daemon or as separate processes?**
   *Recommend:* separate processes, clients of the same Unix-socket interface as the
   command-line tool (question 5). A plugin crash then cannot affect sync (BR-68), and a plugin
   can be written in any language. The cost is a small protocol to document, which the guide
   (BR-69a) has to cover anyway.
10. **What is in the XFCE/Thunar plugin, and what stays in the core?**
    *Recommend:* the plugin has the Thunar emblems and context menu, the tray icon and menu,
    and notifications. The core keeps only Preferences' sync settings, which also apply
    headless; the plugin opens Preferences on request.
11. **Is the developer guide written before or with the interface?**
    *Recommend:* with it. Its content is the interface reference, so it is drafted alongside
    the R2 spec and finished with the plugin. Writing it now would design the interface before
    the BRD is accepted.
