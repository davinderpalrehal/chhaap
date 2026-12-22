# Story acceptance criteria: Short links that work when scanned

The agreed criteria for each story, word for word from the v6 epics file. Tickets link here.

### Story 3.1: Redirect short links

As someone scanning a printed code,
I want the short link to take me to the right place, or tell me plainly that it can't,
So that every printed Chhaap code works without me signing in to anything.

**Acceptance Criteria:**

**Given** `firebase.json`
**When** the `link` Hosting site is configured
**Then** it rewrites `/**` to one 2nd-gen function `redirect` in `africa-south1` that allows unauthenticated invocation, with `minInstances: 0` (AD-9, AD-10)

**Given** a path that isn't `/_up` and doesn't match `SLUG_REGEX` from `packages/shared`
**When** it is requested
**Then** the function returns the plain not-found page without reading Firestore

**Given** a slug matching `SLUG_REGEX`
**When** it is requested
**Then** an active code returns a 302 to its current destination; a paused or archived code returns the inactive-code page, which never names the client; a slug with no code returns the not-found page (FR-10)
**And** all three responses carry `Cache-Control: public, max-age=0, s-maxage=3600`, and nothing purges the cache

**Given** the redirect bundle
**When** its imports are checked
**Then** it imports only `firebase-admin/firestore` and `packages/shared`, initialises lazily, and depends on no third-party QR or link service (NFR-2)

**And** tests against the emulators cover every case above, including an uppercase or too-long slug, a destination with a query string, and a request from a signed-out client

### Story 3.2: Count scans

As a team member,
I want each code to show roughly how often it's been scanned,
So that I can tell which printed codes are still in use.

**Acceptance Criteria:**

**Given** a request for a slug that has a code (active, paused or archived)
**When** the function handles it
**Then** it runs `update({scanCount: FieldValue.increment(1)})` and waits at most about 200 ms for it before responding; it never uses `set()` (AD-9, AD-12, FR-11)

**Given** the increment fails or takes longer than the limit
**When** the function responds
**Then** the redirect or page is still served, and the failure is logged

**Given** a slug with no code, or a path that fails `SLUG_REGEX`
**When** it is requested
**Then** no document is created or changed

**And** emulator tests prove the count goes up by one per handled request, including for paused and archived codes, and that a forced Firestore failure still returns the 302; the library (Story 2.6) shows the total as "at least N"

### Story 3.3: Uptime monitor path

As the owner,
I want an external check to hit a dedicated path on `chhaap.link` and email me if it fails,
So that I hear about a broken redirect before a client does.

**Acceptance Criteria:**

**Given** `system/monitor` exists in Firestore
**When** `/_up` is requested
**Then** the function reads `system/monitor`, returns a success response with `Cache-Control: no-store`, and counts nothing (AD-9, OPS-2)

**Given** Firestore can't be read
**When** `/_up` is requested
**Then** it returns an error status, so the monitor sees the failure

**Given** the production setup
**When** the owner sets up a free external uptime check
**Then** it requests `https://chhaap.link/_up` every 5 minutes and emails the owner on failure, and `AGENTS.md` records the service used and how `system/monitor` is seeded

**And** `/_up` is never a client's code, so pausing or archiving any code can't break the monitor

### Story 3.4: Go live on chhaap.link and measure it

As the owner,
I want the redirect live on `chhaap.link` with its caching and speed confirmed,
So that we know printed codes are fast and that a change reaches scanners within an hour.

**Acceptance Criteria:**

**Given** the owner has pointed `chhaap.link` DNS at the `link` Hosting site
**When** the `link` site and `redirect` function are deployed
**Then** an active code's short link redirects, an unknown slug shows not-found, and `/_up` succeeds over HTTPS

**Given** two requests to the same active short link a few seconds apart
**When** the response headers are inspected
**Then** it is recorded whether the Hosting CDN served the second 302 from cache (spine open question 1); if it doesn't cache 302s, the redirect is still correct and the finding is recorded with any follow-up

**Given** requests from Kenya
**When** a cached redirect and an uncached redirect are timed
**Then** the cached one responds in under 500 ms (NFR-3), and the uncached time is recorded against spine open question 2, with a follow-up raised if it is unacceptable

**And** the findings are written into the architecture spine's Open Questions (resolved or carried forward). Proving a destination change reaches scanners within an hour belongs to Epic 4, which adds destination changes
