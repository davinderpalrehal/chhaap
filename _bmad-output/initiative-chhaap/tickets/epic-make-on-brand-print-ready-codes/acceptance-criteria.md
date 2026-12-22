# Story acceptance criteria: Make on-brand, print-ready codes

The agreed criteria for each story, word for word from the v6 epics file. Tickets link here.

### Story 2.1: Create and rename clients

As a team member,
I want to create a client and rename it later,
So that each customer has one place for its brand and codes.

**Acceptance Criteria:**

**Given** a signed-in team member on the Clients screen
**When** they create a client with a name
**Then** `createClient` (after `assertTeamMember()`) writes, in one transaction: `clients/{autoId}` with `activePresetId`, `createdAt` and `createdBy`; its first preset at `clients/{id}/presets/{autoId}` with `currentVersion: 1` and default settings with no logo; that preset's `versions/1`; and `clientNames/{lowercased name}` (AD-6, conventions)
**And** the default settings are the approved look in `_bmad-output/initiative-chhaap/reference/default-preset/README.md`: round dots, rounded corner markers, black on white, error correction H and a cleared centre for a logo. They live in one constant in `packages/shared`
**And** the new client appears in the list and opens a simple client page (name, rename, link to its preset) that Story 2.6 later turns into the library

**Given** a client named "Acme"
**When** anyone creates or renames another client to "acme" (any letter case)
**Then** the command throws `already-exists` and the UI says the name is taken (FR-3)

**Given** an existing client
**When** a team member renames it
**Then** `renameClient` swaps the `clientNames` document and updates the client name in one transaction, and the old name becomes free

**Given** any team member
**When** they look for a way to delete a client
**Then** there is none, in the UI or as a command (FR-3)

**And** the preset lives in a `presets` subcollection referenced by `activePresetId`, so more than one preset per client can be added later without a migration (NFR-7)
**And** rules tests prove team members can read `clients`, presets and versions, and no one can write them from the client; command tests cover create, rename, case-insensitive clashes and an empty or whitespace-only name (`invalid-argument`)

### Story 2.2: Draw a code and prove it scans

As a team member,
I want every code drawn by one renderer and checked by decoding it,
So that what I preview, what gets checked and what gets printed are always the same and always scan.

**Acceptance Criteria:**

**Given** `packages/render`
**When** I inspect its imports
**Then** it is the only package importing `qr-code-styling`, `zxing-wasm`, `jspdf` or `svg2pdf.js`, and a lint rule or test fails the build otherwise (AD-2)

**Given** a short link and a *resolved* preset (logo, if any, as a data URI)
**When** `draw()` is called
**Then** it returns the styled code with a quiet zone of 4 modules on every side, using error correction level H whenever the preset has a logo

**Given** a drawn code
**When** `scanCheck(shortLink, preset)` runs
**Then** it rasterises the code at 2000 px and at 160 px, decodes both with `zxing-wasm` using `formats: ['QRCode']`, and passes only if both decode exactly to `https://chhaap.link/<slug>`; otherwise it fails with reason `no-read` or `wrong-link` (AD-3, FR-12)
**And** the result carries the current `RENDERER_VERSION`, exported from `packages/shared`

**Given** the built web app
**When** the scan check runs
**Then** the `zxing-wasm` reader file is served from the app's own origin, never from a CDN

**And** drawing the default preset (Story 2.1's constant) with and without `_bmad-output/initiative-chhaap/reference/default-preset/sumo-computers-logo-bw.png` gives the look of `approved-reference.png` (same style, not identical pixels), and both pass the scan check at 2000 px and 160 px; the exact qr-code-styling type for the rounded corner centre is confirmed and noted in the reference README
**And** Playwright tests in a real browser cover: a default preset passes; a near-zero-contrast preset fails with `no-read`; a mocked decode of another string fails with `wrong-link`. A short note records that `RENDERER_VERSION` must be bumped on any upgrade of the four libraries

### Story 2.3: Edit a client's preset with live preview, history and restore

As a team member,
I want to change a client's brand style, see it live, and roll back if needed,
So that every code for that client stays on brand without anyone styling codes by hand.

**Acceptance Criteria:**

**Given** a client's preset editor
**When** the team member changes dot style, corner style, colours (including the background) or any other setting `qr-code-styling` supports
**Then** a sample code redraws live with `draw()` (FR-4)

**Given** the team member saves
**When** the browser runs `scanCheck` on every non-archived code of the client against the new settings
**Then** it calls `savePreset` with the settings, `baseVersion` and one result per code
**And** `savePreset` (in one transaction) reads the active preset, rejects with `failed-precondition` unless `baseVersion == currentVersion`, every result is `passed: true` with the current `RENDERER_VERSION`, and the results cover exactly the client's non-archived codes as read in the transaction (AD-5)
**And** on success it writes `versions/{baseVersion+1}` with `by`, `at` and the settings, sets `currentVersion = baseVersion + 1`, and writes each code's `scanResult` stamped by the server with `presetId`, `presetVersion` and `checkedAt`

**Given** any code fails the check in the browser
**When** the team member tries to save
**Then** nothing is saved, and the editor lists each failing code by name with "didn't read" or "read a different link", suggests checking contrast and logo size, and suggests archiving codes no longer in use (FR-4, FR-12). There is no override

**Given** another save landed first
**When** this save reaches the server
**Then** it is rejected with `failed-precondition`, and the editor asks the team member to reload and re-check

**Given** the preset history view
**When** the team member opens it
**Then** it lists each version with who saved it and when, and offers "restore" on the previous version; restoring runs the same re-check and calls `restorePreset`, which appends a new version copying the old settings (AD-6)

**And** with no codes yet, a save succeeds with an empty result set; command tests seed codes (including archived ones, which are left out) to cover the pass, fail, stale-version and wrong-set cases; the full re-check of about a dozen codes completes in under 30 s (NFR-4)

### Story 2.4: Add a logo to a client's preset

As a team member,
I want to upload a client's logo into its preset,
So that every code carries the client's mark.

**Acceptance Criteria:**

**Given** the preset editor
**When** the team member uploads a PNG or SVG of 2 MB or less
**Then** it is stored at `logos/{clientId}/{uuid}.{png|svg}` and appears in the live preview (FR-5)

**Given** any other format, or a file over 2 MB
**When** the team member uploads it
**Then** it is refused with a message naming PNG and SVG (and the size limit), and Storage rules refuse it too

**Given** `storage.rules`
**When** the rules tests run
**Then** `logos/{clientId}/{file}` allows `create` only, only for `isTeam()` checked through `firestore.exists`, only for `image/png` or `image/svg+xml` of 2 MB or less; reads require `isTeam()`; there is no update or delete (AD-8)
**And** the bucket's CORS config lives in `storage.cors.json` in the repo

**Given** a preset with a logo
**When** the logo's bounding box covers more than 30% of the code's area
**Then** the editor shows a warning that doesn't block saving; the scan check is the gate

**Given** `savePreset`
**When** the logo path is outside `logos/{thatClientId}/`
**Then** it throws `invalid-argument` (AD-6)

**And** before drawing, the browser resolves the logo to a data URI, so `draw()` never takes a Storage URL; removing a logo is a valid save; old logo files are never overwritten or deleted

### Story 2.5: Make a code for a client

As a team member,
I want to make a code by entering a destination and a name,
So that I get an on-brand, scannable code without choosing any styles.

**Acceptance Criteria:**

**Given** a client's library
**When** the team member enters a destination and a name and creates the code
**Then** the browser proposes a slug from `shared/slug.ts` (5 characters, alphabet without `0 O 1 l I`), draws and scan-checks it in the client's current preset, and calls `createCode` with the slug, destination, name, `baseVersion` and the result (AD-4, FR-6)
**And** `createCode` checks AD-5, creates `codes/{slug}` in a transaction with `clientId`, `name`, `destination`, `status: active`, `scanCount: 0`, `scanResult`, `createdAt` and `createdBy`, and the new code shows with its preview

**Given** a destination that isn't an absolute `http`/`https` URL, or an empty name
**When** the team member submits
**Then** the shared URL validator and zod schema refuse it in the browser and in the command (`invalid-argument`) with a message. Names needn't be unique, and there is no slug field

**Given** a slug whose check fails
**When** the browser retries
**Then** it tries a fresh slug up to 3 more times without telling the team member; if every attempt fails, nothing is saved, and the team member sees the reason, the contrast and logo-size hint, and a link to the client's preset (FR-12)

**Given** a slug that already exists
**When** `createCode` runs
**Then** it throws `already-exists` and the browser retries with a fresh slug

**And** the code is a top-level `codes/{slug}` document carrying `clientId`, so v2 client users can later be limited to their own client's codes without a migration (NFR-7)
**And** creating and checking a code takes under 10 s (NFR-4); command tests cover a stale `baseVersion`, a failing result, a stale `RENDERER_VERSION`, a slug collision and invalid inputs

### Story 2.6: Browse and search a client's library

As a team member,
I want to see all of a client's codes and find one by name,
So that I can answer a printer in under a minute.

**Acceptance Criteria:**

**Given** a client's library
**When** it loads
**Then** each code shows its name, preview (drawn in the current preset), destination, status, scan count as "at least N", creator and creation date (FR-13)

**Given** a search box
**When** the team member types part of a name in any letter case
**Then** only codes whose names contain it are shown

**Given** archived codes exist
**When** the library loads
**Then** they are hidden, and an "include archived" toggle shows them

**And** the library reads Firestore directly under rules (AD-1); it stays usable at about a dozen codes per client

### Story 2.7: Download a print-ready PDF or PNG

As a team member,
I want to download any code that passed its check as a PDF or a PNG,
So that I can send the printer a file that's on brand and scans.

**Acceptance Criteria:**

**Given** `isExportable(code, preset)` in `packages/shared`
**When** it is evaluated
**Then** it is true only if the code isn't archived, `scanResult.passed` is true, `presetId == activePresetId`, `presetVersion == currentVersion` and `rendererVersion == RENDERER_VERSION`; it is the only gate on downloads, and unit tests cover each condition (AD-11)

**Given** an exportable code
**When** the team member downloads a PDF
**Then** `exportPdf` produces a single A4 page with the code centred as vector paths (not a raster image), a quiet zone of at least 4 modules, the current preset, the logo embedded, and no print-size note (FR-14)

**Given** an exportable code
**When** the team member downloads a PNG
**Then** `exportPng` produces an image at least 2000 px wide with the same quiet zone, preset and embedded logo

**Given** either download
**When** the file is saved
**Then** it is named `<client>-<code name>.<pdf|png>`, slugified

**Given** a code that isn't exportable
**When** the library shows it
**Then** no download is offered, and the reason is shown

**And** a Playwright test exports a PDF, rasterises it and runs `scanCheck` on the result (AD-2); viewing and downloading never re-run the check

### Story 2.8: Re-check codes after a renderer upgrade

As a team member,
I want to re-check a client's codes after the drawing libraries are upgraded,
So that downloads come back without anyone guessing whether old codes still scan.

**Acceptance Criteria:**

**Given** `RENDERER_VERSION` has been bumped
**When** a client's library loads
**Then** its codes aren't downloadable, and the library shows a "re-check codes" action explaining why (AD-11)

**Given** the team member chooses "re-check codes"
**When** it runs
**Then** it re-saves the current preset settings through the same flow as Story 2.3 (re-check, `savePreset`, new version), and on success downloads are offered again

**Given** a code fails the re-check
**When** it finishes
**Then** nothing is saved and the failing codes are listed, as in Story 2.3

**And** a note in `AGENTS.md` says a library upgrade must bump `RENDERER_VERSION`, after which each client needs a re-check
