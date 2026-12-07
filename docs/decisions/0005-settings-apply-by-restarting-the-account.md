# ADR-0005 — Settings apply by restarting the affected account

- **Status:** Proposed
- **Date:** 2026-12-07

## Context

Every setting is read once at start. Preferences writes `config.yaml`, and the user must
restart the service to see an effect (R1 spec AC-20). Each account already has its own engine,
watchers and worker, started by `_start_account`, and its state lives on disk.

## Proposal

1. The daemon watches `config.yaml`. When it changes, the new file is loaded and compared
   with the running one, account by account.
2. An account whose settings changed is stopped and started again:
   - its worker finishes the transfer in progress;
   - its watchers flush;
   - the new engine starts with a full pass, which ADR-0002 makes safe at any moment.
3. Global settings that need no account (`log_level`, `icon_theme`) are applied in place.
4. A config file that does not load (syntax error, overlapping folders) is refused, logged
   and shown in the tray. The running settings stay.

## Consequences

- One mechanism for every setting, with no per-setting reload code.
- A change costs one full pass of the affected account, typically a few seconds.
- In R2 the same entry point serves the command-line tool and the plugins (BRD question 5).
