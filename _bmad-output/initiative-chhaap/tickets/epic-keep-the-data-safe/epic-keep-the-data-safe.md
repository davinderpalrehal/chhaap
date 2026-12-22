---
type: epic
title: Keep the data safe
parent: initiative-chhaap
covers: ["CAP-16"]
sources:
  - _bmad-output/initiative-chhaap/archive-v6/epics.md
  - _bmad-output/initiative-chhaap/archive-v6/SPEC.md
companions:
  - _bmad-output/initiative-chhaap/tickets/epic-keep-the-data-safe/acceptance-criteria.md
after:
  - epic-team-sign-in-and-a-working-app-shell
  - epic-make-on-brand-print-ready-codes
risk: low
---

# Keep the data safe

## Description

Clients, presets, codes, logs and logos are backed up weekly to separate storage, and a restore has been demonstrated.

## Outcome

Data deleted by mistake can be brought back.

## Requirements

- R1 (CAP-16): Clients, presets, codes, logs and logos are exported weekly to separate storage.
- R2 (CAP-16): A restore from that export has been demonstrated.

## Constraints

- Backups are in the same region, and the app's users and rules cannot read or write them.
- Backup cost stays within NFR-5.
- A restore is never tested on production.

## Done when

- Every week, all Chhaap data and logos are copied to separate storage without anyone starting it.
- The owner is told when a backup fails.
- The owner has followed the written runbook to restore a real backup outside production, then signed in, opened a library and downloaded a code from it.

## Boundaries

- Non-goal: Restoring over production as a test.

## References

- parent — _bmad-output/initiative-chhaap/initiative-chhaap.md, Requirements
- story criteria — _bmad-output/initiative-chhaap/tickets/epic-keep-the-data-safe/acceptance-criteria.md
- capability rules — _bmad-output/initiative-chhaap/capability-details.md
- architecture — _bmad-output/initiative-chhaap/architecture-Chhaap-2026-11-10/architecture-Chhaap-2026-11-10.md

## Notes

- Open question: which backup mechanism to use. Story 1 decides and records it; the default is a weekly scheduled export.
