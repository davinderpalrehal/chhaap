# Story acceptance criteria: Keep the data safe

The agreed criteria for each story, word for word from the v6 epics file. Tickets link here.

### Story 5.1: Weekly backup of data and logos

As the owner,
I want everything in Chhaap copied to separate storage every week,
So that data deleted by mistake can be brought back.

**Acceptance Criteria:**

**Given** the backup mechanism the spine deferred (Firestore scheduled backups vs a scheduled managed export, plus a copy of the logos bucket)
**When** this story starts
**Then** the choice and the reason are recorded in the architecture spine's Deferred section; the default is a weekly scheduled function in `africa-south1` that runs a Firestore managed export and copies new logo files into a separate backup bucket, because Firestore's own backups don't live in separate storage (OPS-4)

**Given** the weekly schedule fires
**When** the backup runs
**Then** `allowlist`, `clientNames`, `clients` with their presets and versions, `codes` with their `changes`, and `system` are exported, and every file under `logos/` is present in the backup bucket

**Given** the backup bucket
**When** its settings are checked
**Then** it is in the same region, is not readable or writable by the app's users or rules, keeps backups for a set retention period, and its cost stays within NFR-5

**Given** a backup run fails
**When** it finishes
**Then** the failure is logged in a way the owner is told about (an alert or the existing budget and uptime emails), and `AGENTS.md` says where to look

**And** the function is tested against the emulators where possible, and the IAM roles it needs are listed as an owner setup task

### Story 5.2: Prove a restore works

As the owner,
I want a written, tested restore procedure,
So that I know the backups are usable before I ever need them.

**Acceptance Criteria:**

**Given** a real weekly backup
**When** the owner follows the restore runbook into a scratch target (a separate Firebase project or the emulators), never production
**Then** clients, presets with all versions, codes with their change logs, and logos come back, and the app can sign in, show a library and download a code from the restored data

**Given** the runbook in the repo
**When** someone reads it
**Then** it covers restoring everything, restoring a single client and its codes, and restoring a single logo, with the exact commands

**And** the date and result of the demonstrated restore are recorded in `AGENTS.md` or the runbook
