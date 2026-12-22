---
type: epic
title: Manage printed codes over time
parent: initiative-chhaap
covers: ["CAP-7", "CAP-8", "CAP-9", "CAP-13"]
sources:
  - _bmad-output/initiative-chhaap/archive-v6/epics.md
  - _bmad-output/initiative-chhaap/archive-v6/SPEC.md
companions:
  - _bmad-output/initiative-chhaap/tickets/epic-manage-printed-codes-over-time/acceptance-criteria.md
after:
  - epic-make-on-brand-print-ready-codes
risk: low
---

# Manage printed codes over time

## Description

A team member points a printed code at a new destination, renames it, and pauses, archives or reactivates it, with every destination and status change logged and viewable. Realises UJ-3.

## Outcome

A printed code can be redirected, paused or retired without reprinting, and the team can see who changed what.

## Requirements

- R1 (CAP-7): A team member points a printed code at a new destination without reprinting it. Success: Within an hour, scans reach the new destination. The change log records who made the change, when, and the old and new destinations, and the entry can't be edited. The scan check doesn't run again.
- R2 (CAP-8): A team member renames a code. Success: The name changes, and the rename doesn't appear in the change log.
- R3 (CAP-9): A team member pauses, archives or reactivates a code. Success: Within an hour, a paused or archived code's link shows the inactive-code page. The team member is warned before pausing or archiving. Taking a code out of the archive re-checks it, and it stays archived if it fails. Every status change is logged.
- R4 (CAP-13, archived filter and change log): Archived codes leave the default library view, and each code shows its change log.

## Constraints

- A change and its log entry are written together or not at all, and log entries are never edited or deleted. (AD-7)
- Codes are never deleted, so a slug is never reused.
- A code leaves the archive only after passing the scan check.

## Done when

- In production, a changed destination reaches a scanner within an hour, without a reprint.
- A code can be renamed, paused, reactivated, archived and unarchived, with a warning before anything that stops printed copies redirecting.
- Every destination and status change shows on the code's page with who, when, old and new values, and cannot be edited or deleted. Renames are not logged.
- Archived codes are hidden from the library by default and skipped by preset re-checks. One that fails the scan check stays archived.

## Boundaries

- Non-goal: Deleting codes.
- Non-goal: Style changes to a single code.

## References

- parent — _bmad-output/initiative-chhaap/initiative-chhaap.md, Requirements
- story criteria — _bmad-output/initiative-chhaap/tickets/epic-manage-printed-codes-over-time/acceptance-criteria.md
- capability rules — _bmad-output/initiative-chhaap/capability-details.md
- architecture — _bmad-output/initiative-chhaap/architecture-Chhaap-2026-11-10/architecture-Chhaap-2026-11-10.md

## Notes

- Assumption: stories are built in number order.
