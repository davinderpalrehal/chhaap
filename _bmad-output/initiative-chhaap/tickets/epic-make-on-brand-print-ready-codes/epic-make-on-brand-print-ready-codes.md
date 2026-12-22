---
type: epic
title: Make on-brand, print-ready codes
parent: initiative-chhaap
covers: ["CAP-3", "CAP-4", "CAP-5", "CAP-6", "CAP-12", "CAP-13", "CAP-14"]
sources:
  - _bmad-output/initiative-chhaap/archive-v6/epics.md
  - _bmad-output/initiative-chhaap/archive-v6/SPEC.md
companions:
  - _bmad-output/initiative-chhaap/tickets/epic-make-on-brand-print-ready-codes/acceptance-criteria.md
after:
  - epic-team-sign-in-and-a-working-app-shell
risk: low
---

# Make on-brand, print-ready codes

## Description

A team member creates a client, sets its preset and logo with a live preview, makes a code that passes the scan check, finds it in the client's library and downloads a print-ready PDF or PNG. Realises UJ-1, UJ-2 and UJ-4.

## Outcome

A team member makes a code that is on brand and proven to scan, and sends the printer a file, without styling anything by hand.

## Requirements

- R1 (CAP-3): A team member creates and renames clients. Success: A name that matches an existing client, ignoring case, is refused. Every client has a preset before any code is made for it. Clients can't be deleted.
- R2 (CAP-4): A team member edits a client's preset, and the change applies to all of that client's codes, old and new. Success: Saving re-checks every code of the client that isn't archived. If any code fails, the save is refused and the failing codes are listed. Every save is added to the preset history, and restoring an older version goes through the same re-check.
- R3 (CAP-5): A team member adds an optional logo to a preset. Success: Only PNG and SVG files are accepted. A logo covering more than 30% of the code shows a warning but doesn't block saving. The logo is embedded in every export.
- R4 (CAP-6): A team member creates a code from a client, a destination URL and a name. Success: A destination that isn't an `http`/`https` URL is refused, and so is a missing name. The code gets a random slug and is saved only after it passes the scan check. A failing code is retried with fresh slugs. If every attempt fails, nothing is saved.
- R5 (CAP-12): The system proves that a drawn code reads back as its own short link whenever something about it changes. Success: A code passes only if it decodes exactly at both 2000 px and 160 px. The check runs only when a code is created, when a preset is saved, and when a code leaves the archive. There is no override.
- R6 (CAP-13): A team member finds a client's code by name. Success: The list shows each code's name, preview, destination, status, scan count, creator and creation date. Search matches part of a name, ignoring case. Archived codes are hidden unless the team member asks to see them.
- R7 (CAP-14): A team member downloads a print-ready PDF or PNG of a code. Success: The PDF is an A4 page with the vector code centred on it. The PNG is at least 2000 px wide. Both have a quiet zone of 4 modules and use the current preset with its logo embedded. A download is offered only when the code's stored pass matches the current preset and library versions.

## Constraints

- Only `packages/render` draws, checks and exports codes. (AD-2)
- A code that fails the scan check can never be saved or downloaded. There is no override.
- Creating and checking a code takes under 10 s. Re-checking a preset takes under 30 s at about a dozen codes. (NFR-4)
- Every new dependency is named and justified in the architecture. (NFR-6)
- The data model allows several presets per client and v2 client users without a migration. (NFR-7)

## Done when

- A team member creates a client, sets its style and logo with a live preview, and makes a code from only a destination and a name.
- Every saved code decodes to exactly its own short link at 2000 px and 160 px.
- Saving a preset re-checks all the client's codes that are not archived. If any fails, nothing is saved and the failing codes are listed. An older version can be restored.
- A team member finds a code by part of its name and downloads an A4 vector PDF or a PNG at least 2000 px wide, with the logo embedded.
- A code whose check is out of date cannot be downloaded until it is re-checked.

## Boundaries

- Non-goal: Style overrides on a single code, or more than one preset per client.
- Non-goal: Export formats other than PDF and PNG.
- Non-goal: Custom slugs, and deleting codes or clients.

## References

- parent — _bmad-output/initiative-chhaap/initiative-chhaap.md, Requirements
- story criteria — _bmad-output/initiative-chhaap/tickets/epic-make-on-brand-print-ready-codes/acceptance-criteria.md
- capability rules — _bmad-output/initiative-chhaap/capability-details.md
- architecture — _bmad-output/initiative-chhaap/architecture-Chhaap-2026-11-10/architecture-Chhaap-2026-11-10.md

## Notes

- Assumption: stories are built in number order.
