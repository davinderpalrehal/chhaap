---
type: epic
title: Short links that work when scanned
parent: initiative-chhaap
covers: ["CAP-10", "CAP-11", "CAP-15"]
sources:
  - _bmad-output/initiative-chhaap/archive-v6/epics.md
  - _bmad-output/initiative-chhaap/archive-v6/SPEC.md
companions:
  - _bmad-output/initiative-chhaap/tickets/epic-short-links-that-work-when-scanned/acceptance-criteria.md
after:
  - epic-make-on-brand-print-ready-codes
risk: low
---

# Short links that work when scanned

## Description

Scanning a code on `chhaap.link` lands on its destination. Paused or archived codes show the inactive-code page and unknown slugs show not-found. Scans are counted, and the owner is emailed if the redirect goes down. No code should be printed before this epic ships.

## Outcome

Every printed Chhaap code takes the person scanning it to the right place, and the owner hears first if it stops.

## Requirements

- R1 (CAP-10): Anyone who scans a code reaches its destination while the code is active. Success: An active code redirects to its destination. A paused or archived code shows the inactive-code page, which doesn't name the client. An unknown slug shows a not-found page. Nobody needs to sign in.
- R2 (CAP-11): The team sees roughly how often each code is scanned. Success: The library shows each code's count as "at least N". Requests from the uptime monitor aren't counted. A counting failure never blocks the redirect.
- R3 (CAP-15): The owner learns when the redirect stops working. Success: An external check requests a dedicated monitoring path on `chhaap.link` and emails the owner when it fails. That path is never a client's code and is never counted.
- R4 (NFR-3): The redirect is live on `chhaap.link`. A cached redirect responds in under 500 ms, and the uncached time from Kenya is measured.

## Constraints

- The redirect depends only on Davi Codes' Firebase project and the `chhaap.link` domain. (NFR-2)
- Counting never blocks or breaks a redirect.
- No code is printed before this epic ships.

## Done when

- On `https://chhaap.link`, an active code redirects to its destination, a paused or archived code shows the inactive-code page without naming the client, and an unknown slug shows not-found.
- Each scan that reaches the service adds one to the code's count, shown as "at least N", and a counting failure still redirects.
- When the redirect is broken, the outside monitor emails the owner.
- A cached redirect timed from Kenya responds in under 500 ms, and the uncached time and caching behaviour are written into the architecture.

## Boundaries

- Non-goal: Scan breakdowns by time, place or device, and bot filtering.
- Non-goal: Purging the cache early.

## References

- parent — _bmad-output/initiative-chhaap/initiative-chhaap.md, Requirements
- story criteria — _bmad-output/initiative-chhaap/tickets/epic-short-links-that-work-when-scanned/acceptance-criteria.md
- capability rules — _bmad-output/initiative-chhaap/capability-details.md
- architecture — _bmad-output/initiative-chhaap/architecture-Chhaap-2026-11-10/architecture-Chhaap-2026-11-10.md

## Notes

- Open question: does the Hosting CDN cache the redirects? Story 4 answers it.
- Open question: how fast is an uncached redirect from Kenya? Story 4 measures it.
