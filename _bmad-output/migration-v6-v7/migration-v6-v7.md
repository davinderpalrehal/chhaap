---
type: migration
title: Move Chhaap's v6 planning files into the v7 ticket tree
status: done
created: 2026-12-22
---

# Migration plan: Chhaap, BMAD v6 to v7

**Status: approved by the user on 2026-12-22**, with every proposed answer accepted.

- Branch: `chore/bmad-v7`, level with `develop`. No pull requests are open, so nothing has to merge first.
- Backup: `.v6-v7-migration-backup-20261222-1059/` holds all of `_bmad-output/`, checked against the originals. Git ignores it.

## Result

One initiative, five epics and 23 stories: 3 done, 20 to do.

```
_bmad-output/
  initiative-chhaap/
    initiative-chhaap.md
    glossary.md  user-journeys.md  capability-details.md
    success-metrics.md  operations-and-risks.md
    brief-Chhaap-2026-11-10/
    prd-Chhaap-2026-11-10/
    architecture-Chhaap-2026-11-10/
    reference/default-preset/
    deferred-work.md
    tickets/
      tickets.toml
      epic-team-sign-in-and-a-working-app-shell/     5 stories: 3 done, 2 to do
      epic-make-on-brand-print-ready-codes/          8 stories: to do
      epic-short-links-that-work-when-scanned/       4 stories: to do
      epic-manage-printed-codes-over-time/           4 stories: to do
      epic-keep-the-data-safe/                       2 stories: to do
    archive-v6/
  backlog/  archive/                                 empty (.gitkeep)
  migration-v6-v7/
```

## Decisions to confirm

| # | Question | Proposed answer | Why |
|---|---|---|---|
| 1 | The board has story 1.2 (Google sign-in) in `review`. Is it done? | Yes | PR 48 is merged with CI passing, issue 27 is closed, its own record says done, and all five review fixes are in the code |
| 2 | Story 1.5 was built between 1.1 and 1.2. Renumber? | No. Keep the v6 numbers and record the order: 1.1, 1.5, 1.2, 1.3, 1.4 | The numbers match the GitHub issues |
| 3 | Must production deploy (1.4) finish before epic 2 starts? | Yes, as v6 recorded it | The epics file says epic 2 follows epic 1. See the side effect below |
| 4 | Mark 1.4 and 3.4 as needing a person? | Yes | 1.4 needs the owner's Firebase billing, budget alert and region set-up. 3.4 needs the `chhaap.link` DNS change and timings from Kenya |
| 5 | The spec covers the whole product. Where does it go? | Its capabilities, constraints and non-goals go into the initiative and epics. Its five companion files move beside the initiative, and `SPEC.md` is archived | v7 has no separate product spec |
| 6 | Where does the approved default preset go? | `initiative-chhaap/reference/default-preset/`, linked from story 2.1 | It is a live design reference, not history |
| 7 | Keep the GitHub issue numbers? | Yes, each story links to its issue. GitHub itself is not changed | Every story already has one |

### Decision 3: epic order

This order comes from the v6 epics file.

| Epic | Starts after | PRD requirements |
|---|---|---|
| 1 Team sign-in and a working app shell | – | FR-1, FR-2 |
| 2 Make on-brand, print-ready codes | 1 | FR-3, FR-4, FR-5, FR-6, FR-12, FR-13, FR-14 |
| 3 Short links that work when scanned | 2 | FR-10, FR-11, OPS-2 |
| 4 Manage printed codes over time | 2 | FR-7, FR-8, FR-9, FR-13 (archived filter) |
| 5 Keep the data safe | 1 and 2 | OPS-4 |

Side effect: v7 enforces this order, so **epic 2 stays blocked until 1.4 is deployed to production**, which waits on the owner's set-up tasks. All tests and local work use the emulators, so epic 2 does not technically need production. To start it sooner, 1.4 could move to the backlog or to epic 3, which goes live anyway.

Within each epic, stories run in number order, except epic 1 as in decision 2.

## Documents

Each folder moves whole and keeps its name. The main files are renamed to match their folder.

| From | To, under `initiative-chhaap/` |
|---|---|
| `planning-artifacts/briefs/brief-Chhaap-2026-11-10/` | `brief-Chhaap-2026-11-10/` |
| `planning-artifacts/prds/prd-Chhaap-2026-11-10/` | `prd-Chhaap-2026-11-10/` |
| `planning-artifacts/architecture/architecture-Chhaap-2026-11-10/` | `architecture-Chhaap-2026-11-10/` |
| `planning-artifacts/reference/default-preset/` | `reference/default-preset/` |
| `specs/spec-Chhaap/` companions and `.memlog.md` | beside the initiative file |
| `implementation-artifacts/deferred-work.md` | `deferred-work.md` |

## Stories

- **Done, 3:** 1.1, 1.5 and 1.2. Each record becomes `story-<slug>-plan.md` in epic 1. All three baseline commits exist in git.
- **To do, 20:** the rest. None has a build record. Each entry takes its text and acceptance criteria from `epics.md`.
- Story 1.4 links to the two deferred items that belong to it: how `functions` ships the shared package, and the production settings for CORS and Hosting.
- The epic retrospectives were optional and never done, so nothing moves.

Each epic's "Done when" lines will be shown to the user before the tree is committed.

## Archived unchanged

To `initiative-chhaap/archive-v6/`: `sprint-status.yaml`, `epics.md`, `epic-1-context.md`, `SPEC.md`, `sprint-change-proposal-2026-11-12.md`.

## Links

- File references between planning files are updated, including the `{project-root}/...` paths in the build records.
- `AGENTS.md` lines 75 to 78 name files that move, so they are updated. The spec line will point at the initiative, and the sprint status line at the ticket tree.
- No application code changes. The lint settings ignore all of `_bmad-output/`, so they still work.

## Settings

- `active_initiative = "initiative-chhaap"` goes in `_bmad/custom/config.user.toml`. That file is personal and not committed, so it must also be set in the main checkout after merging.
- bmad-loop is not configured here. It still needs to be pointed at the ticket tree before it can run.

## Order of work

1. Commit this approved plan.
2. Move the documents. Commit.
3. Write the ticket tree, move the build records and update links.
4. Set the active initiative and run every check below.
5. Show the "Done when" lines, then commit.

Moves use `git mv`. Nothing is deleted or pushed.

## Checks

- [x] Every v6 file is in the initiative or `archive-v6/`.
- [x] Archived files, images and logs match the originals exactly.
- [x] `tickets.py status` exits 0 and shows 23 stories: 3 done, 20 to do.
- [x] Each finished story has one plan with status `done` and its baseline commit.
- [x] Every `covers` id points at a real requirement, and all 14 FRs, OPS-2 and OPS-4 are covered.
- [x] Every planning link resolves, except ones already broken in v6, which are listed.
- [x] `tickets.py next` offers only 1.3.
- [x] Typecheck, lint, unit and rules tests still pass.
- [x] The backup is complete and not in any commit.

## Results (2026-12-22)

All checks above passed. The user confirmed the epics' "Done when" lines on 2026-12-22, unchanged.

- All 32 v6 files are accounted for. Archived files, logs, images and the backup match the originals exactly. Other moved files changed only in their settings block and file references.
- **Different from the plan:** v7 wants tickets kept to one or two sentences. Each epic therefore has an `acceptance-criteria.md` with the v6 criteria word for word, and every ticket links to its section.
- **Different from decision 4:** stories 3.3, 5.1 and 5.2 are also marked as needing a person. Their criteria have the owner set up the uptime monitor, grant access roles, and carry out the restore.
- The initiative lists the spec's CAP ids, each with its FR or OPS number.
- `tickets.py trace` exits 0. Epic 1 is not "clean" only because its finished v6 plans do not cite the new requirement ids.
- `status` lists `archive-v6/SPEC.md` as an unadopted run. It is the archived spec and needs no action.
- Typecheck and lint pass; 78 unit tests pass; 149 rules tests pass and 2 are skipped, the same as before. The browser tests were not run.
