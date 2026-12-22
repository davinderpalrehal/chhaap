---
type: epic
title: Team sign-in and a working app shell
parent: initiative-chhaap
covers: ["CAP-1", "CAP-2"]
sources:
  - _bmad-output/initiative-chhaap/archive-v6/epics.md
  - _bmad-output/initiative-chhaap/archive-v6/SPEC.md
companions:
  - _bmad-output/initiative-chhaap/tickets/epic-team-sign-in-and-a-working-app-shell/acceptance-criteria.md
status: in-progress
risk: low
---

# Team sign-in and a working app shell

## Description

Team members sign in with Google and reach the (still empty) app. Anyone not on the allowlist is refused. The owner adds and removes team members. This epic also lays down the monorepo, emulators, rules, tests and CI that every later epic builds on.

## Outcome

Team members reach the real Chhaap with their Google account, nobody else gets in, and the owner controls who is on the team.

## Requirements

- R1 (CAP-1): A team member on the allowlist signs in with Google. Success: An allowlisted account reaches the app. Any other account sees "not authorised" and can read or write no data. No other sign-in provider is offered.
- R2 (CAP-2): The owner adds and removes team emails on the allowlist. Success: An added email can sign in straight away, and a removed one is refused on its next request. Team members who aren't the owner can't see the list. The owner can't remove their own email.
- R3 (v6 Epic 1): The monorepo, emulators, locked-down rules, tests, CI, UI library and production deploy route that every later epic builds on are in place.

## Constraints

- Access is enforced on the server by rules and command checks, not only in the app. (NFR-1)
- Exactly one owner exists. (AD-8)
- No test or CI job runs against production or holds its credentials. (AD-10)
- Running costs stay within Firebase free usage on the Blaze plan, with a budget alert at about $5 a month. (NFR-5)

## Done when

- In production, the owner and a member they added sign in with Google and reach the app; any other account sees "not authorised" and can read or write nothing.
- The owner adds an email and that person can sign in straight away. A removed member is refused on their next read or command, even with a session open.
- Only the owner can see or change the allowlist, and they cannot remove their own email.
- Type-check, lint, unit, rules and browser tests run on every pull request against the emulators, and the deploy route is written in `AGENTS.md`.

## Boundaries

- Non-goal: Sign-in providers other than Google.
- Non-goal: Roles beyond owner and team member.
- Non-goal: Mobile layouts. (NFR-8)

## References

- parent — _bmad-output/initiative-chhaap/initiative-chhaap.md, Requirements
- story criteria — _bmad-output/initiative-chhaap/tickets/epic-team-sign-in-and-a-working-app-shell/acceptance-criteria.md
- capability rules — _bmad-output/initiative-chhaap/capability-details.md
- architecture — _bmad-output/initiative-chhaap/architecture-Chhaap-2026-11-10/architecture-Chhaap-2026-11-10.md

## Notes

- Decision: 2026-11-12, story 5 was added after story 1 and built before story 2.
- Decision: 2026-12-22, story 2 is done: merged, CI passed, and its five review fixes are in the code.
