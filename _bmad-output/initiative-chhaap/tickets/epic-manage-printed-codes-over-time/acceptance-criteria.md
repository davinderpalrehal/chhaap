# Story acceptance criteria: Manage printed codes over time

The agreed criteria for each story, word for word from the v6 epics file. Tickets link here.

### Story 4.1: Open a code and rename it

As a team member,
I want a page for each code where I can see its details and history and rename it,
So that I have one place to manage a printed code.

**Acceptance Criteria:**

**Given** a code in a client's library
**When** the team member opens it
**Then** a code page shows its preview, name, short link, destination, status, scan count ("at least N"), creator, creation date, download buttons gated by `isExportable` (Story 2.7), and its change log, newest first, with who, when, field, old and new values (FR-7)

**Given** the code page
**When** the team member renames the code to a non-empty name
**Then** `renameCode` (after `assertTeamMember()`) updates only `name`, writes no change-log entry, and the new name shows in the library (FR-8, AD-7, AD-12)

**Given** an empty or whitespace-only name, or a slug with no code
**When** `renameCode` runs
**Then** it throws `invalid-argument` or `not-found`

**And** rules tests prove team members can read `codes/{slug}/changes` and no one can write, update or delete it from the client

### Story 4.2: Point a code at a new destination

As a team member,
I want to change where a printed code goes,
So that a client's campaign can move without reprinting anything.

**Acceptance Criteria:**

**Given** the code page
**When** the team member saves a new valid `http`/`https` destination
**Then** `setDestination` updates `destination` and writes `codes/{slug}/changes/{autoId}` `{by, at, field: "destination", old, new}` in the same transaction (AD-7, FR-7)
**And** the page says scans will reach the new destination within an hour, and the scan check doesn't re-run

**Given** an invalid URL
**When** the team member saves
**Then** the shared validator refuses it in the browser and `setDestination` throws `invalid-argument`

**Given** the destination is unchanged
**When** the team member saves
**Then** nothing is written and no log entry is added

**And** command tests prove the change and its log entry are written together or not at all; in production, a changed destination is shown to reach a scanner within an hour (the check carried over from Story 3.4)

### Story 4.3: Pause and reactivate a code

As a team member,
I want to pause a code and set it active again,
So that I can stop a printed code redirecting for a while without losing it.

**Acceptance Criteria:**

**Given** an active code
**When** the team member chooses "pause"
**Then** they are first warned that every printed copy will stop redirecting, and on confirming, `setStatus` sets `status: paused` and logs `{by, at, field: "status", old: "active", new: "paused"}` in the same transaction (FR-9, AD-7)
**And** the page says the short link will show the inactive-code page within an hour

**Given** a paused code
**When** the team member sets it active
**Then** `setStatus` sets `status: active` with a log entry, without a scan check, and the page says redirects resume within an hour

**Given** a status of anything other than `active`, `paused` or `archived`, or the same status the code already has
**When** `setStatus` runs
**Then** it throws `invalid-argument` or writes nothing

**And** command tests cover each transition and its log entry

### Story 4.4: Archive and unarchive a code

As a team member,
I want to archive codes no longer in use and bring them back if needed,
So that old codes stay out of my way and out of preset re-checks, without ever being deleted.

**Acceptance Criteria:**

**Given** an active or paused code
**When** the team member archives it
**Then** they are warned that every printed copy will stop redirecting; on confirming, `setStatus` sets `status: archived` with a log entry; the code drops out of the default library view and out of future preset re-checks (FR-9)

**Given** an archived code
**When** the team member sets it active or paused
**Then** the browser scan-checks it against the client's current preset, and `setStatus` applies AD-5 (active preset read in the transaction, `baseVersion == currentVersion`, a passing result with the current `RENDERER_VERSION`), writes the new status, `scanResult` and log entry in one transaction

**Given** the scan check fails when leaving the archive
**When** the team member tries
**Then** the code stays archived, and they see "didn't read" or "read a different link" with the contrast and logo-size hint

**Given** a preset save that landed after the browser checked
**When** `setStatus` runs
**Then** it rejects with `failed-precondition`, and the UI asks the team member to try again

**And** there is no delete for codes anywhere, so a slug is never reused; command tests cover archive, unarchive pass, unarchive fail and stale version
