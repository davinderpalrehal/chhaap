# Story acceptance criteria: Team sign-in and a working app shell

The agreed criteria for each story, word for word from the v6 epics file. Tickets link here.

### Story 1.1: Set up the project skeleton

As a developer on Chhaap,
I want the monorepo, Firebase emulators, locked-down rules, test harness and CI in place,
So that every later story starts from a working, tested base that never touches production.

**Acceptance Criteria:**

**Given** a fresh clone with Node 24
**When** I install dependencies and start the dev setup
**Then** the repo has the spine's layout: `apps/web` (scaffolded with create-vue: Vue 3.5, Vite 8, TypeScript ~6.0, Vue Router 5, Pinia 4), `packages/shared`, `packages/render` (empty placeholder), `functions/src/{commands,redirect}` and `functions/src/auth.ts`, at the versions pinned in the spine's Stack table
**And** the web app, functions and Emulator Suite (Auth, Firestore, Storage, Functions, Hosting) start with one documented command

**Given** `firebase.json`
**When** I read it
**Then** it declares two Hosting sites (`app` and `link`), the Functions runtime `nodejs24`, and the `africa-south1` region for functions (AD-10)

**Given** `firestore.rules` and `storage.rules`
**When** the rules tests run against the emulators
**Then** every client read and write to Firestore and Storage is denied, and the tests prove it with `@firebase/rules-unit-testing` (NFR-1)

**Given** `packages/shared`
**When** another package imports it
**Then** it exports zod (4.6.7) schemas as the home for command inputs, and the layer import rules from the spine are enforced by a lint rule or test (`functions` and `packages/render` may import only `shared`; only `apps/web` imports `render`)

**Given** a pull request
**When** CI runs
**Then** type-check, lint, unit tests and rules tests run against the emulators and must pass, and no job has production credentials

**Given** the dependencies installed
**When** they are reviewed
**Then** they are the packages named in the spine's Stack table and no others; any new dependency is named and justified in the architecture before it is added (NFR-6)

**Given** the Playwright setup
**When** browser tests run
**Then** they run in Chromium, Firefox and WebKit at a desktop viewport; no mobile layout is required (NFR-8)

**Given** there is no UX design contract and the spine defers the UI component library and styling
**When** this story sets up `apps/web`
**Then** it picks one styling approach (for example plain CSS with a few shared components, or one named Vue component library), records the choice and reason in the architecture spine's Deferred section and in `AGENTS.md`, and justifies any new dependency (NFR-6)
**And** the app shell (sign-in screen and home layout) uses that approach, so every later UI story follows it

> **Superseded (2026-11-12, #23):** the plain-CSS choice made here is replaced by Vuetify 4. Story 1.5 moves the app shell onto it.

**And** the repo's `AGENTS.md` (or README) documents the install, dev, test and lint commands

### Story 1.5: Adopt Vuetify 4 in apps/web

> Build order: right after Story 1.1 and before Story 1.2, so every later UI story builds with Vuetify. Tracked as #24.

As a developer on Chhaap,
I want Vuetify 4 installed in `apps/web` and the app shell moved onto it,
So that every later UI story builds from ready-made, accessible components instead of hand-written ones.

**Acceptance Criteria:**

**Given** the spine's Stack table names `vuetify`, `@mdi/js`, `vite-plugin-vuetify` and `@axe-core/playwright` with their versions
**When** they are installed
**Then** they are added to `apps/web` only, pinned exactly, and no other dependency is added (NFR-6)

**Given** `apps/web`
**When** Vuetify is registered
**Then** it uses `createVuetify` with tree-shaking through `vite-plugin-vuetify`, and nothing imports the whole component set

**Given** `apps/web/src/styles/tokens.css`
**When** the Vuetify theme is built
**Then** brand colours, font, radius and spacing come from the tokens, `defaultTheme` is `light`, and Vuetify's CSS layers are declared so the app's own styles win without `!important`

**Given** any icon in the app
**When** the built app runs
**Then** it is an `@mdi/js` SVG bundled with the app, and no icon font, web font or other asset is fetched from a CDN or third party

**Given** the app shell
**When** this story is done
**Then** `SignInView`, `HomeView` and the layout use Vuetify components (for example `VApp`, `VAppBar`, `VMain`, `VBtn`, `VCard`), and `AppButton` and `AppLayout` are removed

**Given** `tests/layers.ts`
**When** the unit tests run
**Then** they fail if anything outside `apps/web` imports `vuetify` or `@mdi/js`; `functions/src/redirect` (AD-9) and `packages/*` never import them

**Given** the test suites
**When** they run
**Then** Vitest component tests mount with Vuetify installed (jsdom), and the Playwright shell tests pass in Chromium, Firefox and WebKit at a desktop viewport (NFR-8)

**Given** the production build
**When** it is compared with the build before this story
**Then** the gzipped JS and CSS size of `apps/web/dist` before and after is recorded in the PR, and only the components in use are bundled

**Given** the sign-in screen and the app shell
**When** an `@axe-core/playwright` check runs
**Then** it reports no serious or critical violations

**And** `AGENTS.md`'s Styling section matches what was built, and type-check, lint, unit, rules and e2e tests pass on CI

### Story 1.2: Sign in with Google, limited to the team allowlist

As a team member,
I want to sign in with my Google account and be let in only if my email is on the allowlist,
So that only Davi Codes staff can see or change anything in Chhaap.

**Acceptance Criteria:**

**Given** the Firestore emulator
**When** the owner bootstrap script runs with an email
**Then** it writes `allowlist/{lowercased email}` with `role: owner` using the Admin SDK, and refuses to run if an owner already exists (AD-8: exactly one owner)

**Given** a signed-out visitor to the app site
**When** they open any route
**Then** they see only the sign-in screen, which offers Google sign-in and no other provider (FR-1)

**Given** a Google account whose verified email is on the allowlist (in any letter case)
**When** they sign in
**Then** they reach the app home screen, which shows their email and a sign-out button

**Given** a Google account whose email is not on the allowlist
**When** they sign in
**Then** they see a "not authorised" screen with a sign-out button, and the rules tests prove they can read no data

**Given** `firestore.rules`
**When** the rules tests run
**Then** access is enforced by the server-side rules, not only the app (NFR-1): `isTeam()` is true only when `request.auth` is set, `email_verified` is true and `allowlist/<token email lowercased>` exists; any read outside the allowlist requires `isTeam()`; a user can read their own allowlist document; only the owner can read other allowlist documents; all client writes stay denied

**Given** `functions/src/auth.ts`
**When** its unit tests run against the emulators
**Then** `assertTeamMember()` throws `permission-denied` for a missing, unverified or non-allowlisted caller, and `assertOwner()` also throws `permission-denied` for a member who isn't the owner. Neither uses custom claims, so each check reads the allowlist on every call

### Story 1.3: Owner manages the team allowlist

As the owner,
I want to add and remove team members' emails,
So that I control who can use Chhaap without touching the database.

**Acceptance Criteria:**

**Given** the owner is signed in
**When** they open the Team screen
**Then** they see every allowlisted email with its role, and a form to add an email

**Given** a signed-in member who isn't the owner
**When** they try to open the Team screen
**Then** it isn't offered in navigation, the route shows "not authorised", and the rules deny them reading other allowlist documents (FR-2)

**Given** the owner enters a valid email
**When** they add it
**Then** the `addTeamMember` command (after `assertTeamMember()` and `assertOwner()`) writes `allowlist/{lowercased email}` with `role: member`, and that person can sign in straight away

**Given** the owner enters an invalid email or one already on the list
**When** they add it
**Then** the command throws `invalid-argument` or `already-exists`, and the screen shows a matching message

**Given** a member who is signed in with an open session
**When** the owner removes their email with `removeTeamMember`
**Then** that member's next Firestore read and next command call are refused, and the app shows "not authorised"

**Given** the owner
**When** they try to remove their own email
**Then** the command throws `failed-precondition`, the UI offers no remove button on the owner's own row, and the allowlist is unchanged

**And** both commands validate input with zod schemas from `packages/shared` that the web app also uses, and command tests cover every case above against the emulators

### Story 1.4: First production deploy

As the owner,
I want the app, rules and functions deployed to the production Firebase project,
So that the team can sign in to the real Chhaap and later epics ship by the same route.

**Acceptance Criteria:**

**Given** the owner has finished the setup tasks (Blaze plan, a budget alert of about $5 a month, Firestore and Storage created in `africa-south1`)
**When** the deploy runs
**Then** the `app` Hosting site, Firestore and Storage rules, and the functions deploy to that one project, with functions in `africa-south1` (AD-10, NFR-5)

**Given** the deploy
**When** the Functions runtime is set
**Then** `nodejs24` is confirmed to deploy; if Firebase rejects it, the runtime falls back to `nodejs22` and the reason is recorded in the architecture's open questions (spine open question 3)

**Given** the production app URL
**When** the owner (bootstrapped by Story 1.2's script) and a member they added sign in
**Then** both reach the app, and a non-allowlisted Google account sees "not authorised"

**And** the chosen deploy route (GitHub Actions on merge to `main`, or a documented manual `firebase deploy`) is recorded in `AGENTS.md`, and no test or CI job runs against production
