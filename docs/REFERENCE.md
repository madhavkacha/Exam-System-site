# Offline Exam System

**New to this project? Start with [INSTALL_GUIDE.md](./INSTALL_GUIDE.md)** —
a plain-language, step-by-step walkthrough for setting up a fresh VM. A
polished, printable HTML version of the same guide is at
[docs/INSTALL_GUIDE.html](./INSTALL_GUIDE.html), and the project site is
[docs/index.html](./index.html). This file is the technical reference;
for the product overview see the [root README](../README.md).

## Layout
```
app/                   FastAPI backend (auth, RBAC, CSV upload, exam flow, live dashboard)
deploy/
  setup.sh                 The ONLY script you need. Detects automatically
                            whether this is a fresh VM or an already-installed
                            one, and does the right thing either way -- full
                            provisioning + admin account creation on first
                            run, or a fast file-sync + safe restart on every
                            run after that. Shows live progress (%, elapsed/
                            remaining time) and prints login URLs + admin
                            password at the end of a fresh install.
  nginx_exam.conf          Reverse proxy + login-stampede rate limiting
  exam-system.service      systemd unit (uvicorn, 4 workers)
schema.sql              Postgres schema (users, RBAC, questions, exams, sessions, answers,
                        student_profiles, semester/class scope)
scripts/
  import_master.py        Imports STUDENTS + SUBJECTS from the master workbook
data/                   Put the master workbook here on the server
                        (master_data.xlsx)
sample_csvs/             Ready-to-upload sample question sets (10 MCQs each)
                          and an image-question demo zip
static/                 Full web GUI: student.html, admin.html, professor.html,
                          index.html (student login), staff-login.html (admin/professor login)
requirements.txt
```

## Fresh install (brand-new VM, first time only)

```bash
cd ~
unzip -o exam-system.zip
cd exam-system
sudo bash deploy/setup.sh <your-LAN-subnet>
```

Full walkthrough with screenshots-in-words: [INSTALL_GUIDE.md](./INSTALL_GUIDE.md).

This installs Postgres + PgBouncer + Nginx + chrony + the app as a systemd
service, applies `schema.sql`, configures the firewall to your LAN subnet
only, **creates the admin account automatically**, and shows live progress
the whole way through:

```
[########------------] 40%  |  Step 7/17  |  Elapsed: 42s  |  Est. remaining: ~118s
>>> Creating database and application role
```

At the end it prints everything you need, no manual steps required:

```
============================================================
 INSTALL COMPLETE — verified working end-to-end
============================================================

  Student login:   http://<your-VM-IP>/
  Staff login:      http://<your-VM-IP>/staff-login.html

  Admin username:  admin
  Admin password:  <generated-password>

  (Change this password from Admin -> Account once logged in.)
============================================================
```

The "verified working end-to-end" line means the script itself logged in
with the generated password over HTTP before declaring success — if that
check fails, it says so plainly and points at `systemctl status
exam-system` instead of claiming a false success.

## Pushing updates (same VM, already installed once)

Same script, same command, **no subnet argument**:

```bash
cd ~
unzip -o exam-system.zip
cd exam-system
sudo bash deploy/setup.sh
```

`setup.sh` detects the prior install (via the root-only environment file it
creates on first install) and automatically switches to update mode: syncs `app/`,
`static/`, `requirements.txt`, `schema.sql`, and `version.json` (safe to
re-apply on live data), then does a **full stop → force-kill → start** cycle rather than a
plain `systemctl restart` — a plain restart was repeatedly observed, during
real-world testing, to leave a stale worker process still bound to the app's local port and silently serving old code even after systemd reported success.
Finally it compares an md5 hash of the file on disk against what the
**running server actually returns over HTTP**, and refuses to declare
success on a mismatch — this is the single check that caught every "looks
deployed but isn't" issue during development.

If it ever reports a mismatch, a stray process is still holding the port:
```bash
check which process is holding the app's local port
```

## Version numbers, feature history and the About page

The single source of truth for the system version is the tracked
`version.json` file at the project root:

```json
{
  "version": "1.1.2",
  "released_at": "2026-12-18",
  "title": "Short release title",
  "releases": [
    { "version": "1.1.2", "date": "2026-12-18", "title": "...", "features": ["..."] },
    { "version": "1.0.0", "date": "2026-12-18", "title": "...", "features": ["..."] }
  ]
}
```

- **Version scheme**: semantic `MAJOR.MINOR.PATCH`. `MAJOR` = breaking
  workflow/DB change, `MINOR` = new feature(s) (this is what every normal
  update bumps), `PATCH` = small fix with no new feature. The newest release
  entry is the first item in `releases` and matches the top-level `version`.
- **Every update must** bump `version` and add a new entry to `releases`
  with a short title and a bullet list of the features/fixes in that update.
- **Admin → About** (sidebar) shows the installed version, its feature list,
  the full release history, Git branch status, the live-exam guard state and
  the last update result. It also has **Check for updates** and **Update now**
  buttons (admin only).
- **Popup after an update**: when a browser sees a version different from the
  one it last acknowledged, Admin and Faculty consoles show a "What's new"
  popup listing that version's features. The popup has **Got it**, **Update
  later** (hides it for the rest of the browser session) and **Skip this
  version** (never shows that version's popup again). When a newer version is
  available, the same popup shows **Update now** (admin only), **Update
  later** and **Skip this version**. The popup never blocks the console for
  long and never appears on a student exam screen.

The server exposes these endpoints (all require a logged-in staff session
except that any logged-in user may read the version):

| Endpoint | Who | Purpose |
|---|---|---|
| `GET /api/system/about` | any logged-in user | Version, feature history, update + guard status |
| `POST /api/system/update/check` | admin | Fetch the Git branch now and refresh update status |
| `POST /api/admin/update/apply` | admin | Queue an update request for the root updater |

## Live-exam deploy guard (no restarts during an exam)

`deploy/live_guard.sh` checks the database before any deploy touches the
server and refuses while any of these is true:

1. an exam has `status = 'live'`;
2. a student `exam_sessions` row is `in_progress` and its end time has not
   passed or it sent a heartbeat in the last 2 minutes (stale/abandoned rows
   never block forever);
3. a scheduled (`draft`) exam is inside its scheduled window or starts within
   the next 10 minutes.

If the database cannot be queried, the guard treats the deploy as **unsafe**
(fail-safe). When blocked, `setup.sh` changes nothing and writes
`a deploy-pending marker on the VM`; the root `exam-system-updater.timer`
(retries every 30 s) finishes the deploy automatically once no exam is
running. Manual override (only if you are certain no student is affected):

```bash
sudo EXAM_FORCE_RESTART=1 bash deploy/setup.sh
```

## Automatic updates from a private GitHub branch

The repository branch used for deployments is **`production`**. Nothing is
pushed to GitHub until you explicitly ask for it; the local repository and
branch are maintained on the build machine first.

### Required GitHub token rights

Create a **fine-grained personal access token** limited to the single
private repository:

- **Repository access**: Only select repositories → that one repo.
- **Contents: Read and write** — fetch the branch and push commits.
- **Metadata: Read** — mandatory for any fine-grained token.
- **Administration: Read and write** — only needed if you later want the
  assistant to create the repo/branches via API; you can omit it if you
  create the repo/branch in the GitHub UI yourself.
- **Workflows: Read and write** — only if GitHub Actions workflow files are
  ever added.

Alternatively a **classic PAT** with the `repo` scope (full control of private
repositories) is sufficient. A read-only token would let the server **check**
for updates, but not the build machine push; the server token only needs
read access to the repo if you prefer least privilege there.

### Mounting the private repo on the server

Put the settings in the root-only environment file created by `setup.sh`
(owned by the service account, `chmod 600`; the required keys are documented there as
comments):

```dotenv
EXAM_GIT_REPO=https://github.com/OWNER/REPO.git
EXAM_GIT_BRANCH=production
EXAM_GIT_TOKEN=<your-token>
EXAM_UPDATE_POLL_SECONDS=300   # 0 disables background polling
EXAM_AUTO_UPDATE=1             # 0 = notify only (Update now remains manual)
```

Then `sudo systemctl restart exam-system`. The serving process never writes
the token to disk: it is injected only into the URL of the one `git fetch`
command and is redacted from every error message and log line. The repo must
be private and the token must have read access to it.

### How an update flows

1. Someone pushes a commit to `production` that bumps `version.json`
   (e.g. `1.1.2` → `1.2.0`).
2. Every `EXAM_UPDATE_POLL_SECONDS` (default 5 min), the app fetches the
   branch into a local working copy, reads the remote
   `version.json`, and compares semver against the installed version.
3. If the remote version is newer and `EXAM_AUTO_UPDATE=1`, the app writes
   an apply-request file in the app's data directory. (Admins can also click
   **Update now** in the popup or Admin → About.)
4. A root-side updater timer runs a privileged updater script
   every 30 s as root. It checks the live-exam guard, backs up the database
   to a root-owned backup directory (keeps last 5), fetches/extracts the
   branch commit into a staging directory, and runs the normal
   `deploy/setup.sh`.
5. If an exam is live (or about to start), `setup.sh` defers: nothing is
   changed, `deploy_pending` is written, and the timer retries after the exam
   ends. The update is not lost.
6. After the restart the server reports the new version; staff browsers see
   the "What's new" popup on their next poll/reload and Admin → About shows
   the new release in the history. A failed apply is recorded in the
   `Last update` row and is **not** retried automatically in a loop; the
   admin clicks **Retry update** after fixing the cause.

### Student resilience during a brief restart

`static/js/common.js` wraps every API call (`api()`/`apiForm()`). GET requests
retry automatically on `408/425/429/502/503/504` and network errors with a
short backoff (0.4 s, 0.8 s, 1.6 s, 2.4 s, 3.2 s — six attempts). Mutating
requests do **not** retry by default; the student exam flow opts in
(`retry: true`) on `POST /api/exam/save-answer` and
`POST /api/exam/{id}/submit` because both are idempotent server-side, and
`start`/`time-remaining` are GETs. Real application errors (400/403/409/422)
are never retried and surface immediately. The live-exam guard means student
traffic should not normally see a restart at all; the retry is the second
layer of protection for the occasional blip.

## Security

Real vulnerabilities found and fixed during a security pass (not just
theoretical -- each was exploited with a real crafted payload against a
running instance to confirm the fix actually closes it):

- **Stored XSS via `onclick` argument injection**: several admin/professor
  console buttons (remove student, delete exam, download marksheet)
  embedded a student/exam name directly inside a single-quoted JavaScript
  string within an `onclick="..."` attribute. A name containing a quote
  character could break out of that string and inject arbitrary
  JavaScript. HTML-escaping alone does NOT fix this class of bug (entity
  decoding happens before the browser parses the attribute as JS, so an
  escaped quote can still reappear). Fixed by switching these buttons to
  `data-*` attributes read via `.dataset` at click time, which are decoded
  as plain strings and never re-parsed as code. Verified with a quote-based payload
  carrying a fake `alert('xss')` string round-tripping safely.
- **Zip-slip path traversal** in the image-question zip upload: a crafted
  archive entry with a traversal path could make `extractall()`
  write files outside the intended temp directory. Fixed by validating
  every entry's resolved path stays inside the temp directory before
  extracting anything, rejecting the whole upload otherwise. Verified with
  a malicious archive against a running server.
- **`escapeHtml()` was incomplete**: relied on the browser's
  `textContent`/`innerHTML` round-trip, which does not reliably escape
  quote characters. Replaced with explicit character-class escaping
  (`& < > " '`).

Also verified (no issues found):
- Every SQL query goes through the ORM or parameterized queries; the only
  raw-SQL f-strings in the codebase interpolate a database-sourced integer
  ID and a hardcoded table name from a fixed Python list, never
  user-supplied text — not exploitable.
- Every student-facing endpoint that takes a session ID (`save-answer`,
  `submit`, `time-remaining`, `flag-event`) verifies `session.user_id ==
  current_user.id` before allowing access -- confirmed a student cannot
  read or modify another student's exam session by guessing/changing an ID.
- The exam-start API payload never includes `correct_options` -- scoring
  happens entirely server-side; confirmed by inspecting the raw JSON
  response text, not just the code that builds it.
- Passwords are hashed with bcrypt (passlib); the exam timer is
  server-authoritative and cannot be extended by manipulating the client.

**Known, accepted trade-off**: student login is roll-number-as-both-username-
and-password by design (see the login page's own copy). This is
intentionally weak in isolation, but the actual security boundary for this
deployment is physical invigilation on an isolated LAN, not credential
strength -- documented here so it's a deliberate choice, not an oversight.

## Create/reset the admin account manually (only if you need to, outside setup.sh)
```bash
<app-dir>/venv/bin/python -c \
  "from app.auth import hash_password; print(hash_password('yourpassword','admin'))"
sudo -u postgres psql -d <app-database> -c \
  "INSERT INTO users (role, username, name, password_hash) VALUES ('admin','admin','Admin','<paste hash>');"
```
Note: if you're updating an *existing* admin's password this way, use a
`<< 'SQL' ... SQL` heredoc instead of `-c "..."` — a bcrypt hash contains
literal `$` characters that bash silently corrupts inside a double-quoted
`-c` string (this bit us repeatedly during testing). `setup.sh` and its
admin-account step avoid this entirely by using parameterized queries via
psycopg2 instead of shell-quoted SQL.

## Import the master workbook (students + subjects)

Student logins are no longer created by uploading a CSV. Importing the master
workbook creates a login for every roster student who does not yet have one
(password = Application Id). Class enrollment, exam scheduling and the
**Create logins for all students** button can create/re-enable accounts later;
an existing password or disabled flag is never overwritten.

The old `POST /api/admin/users/bulk-upload` endpoint is retired and returns
HTTP 410 with these instructions.

### Where the workbook lives on the server

Put the master workbook at:

```
<project root>/data/master_data.xlsx
```

On a typical install this is inside the app's `data/` directory.
Keep it in `data/`, not under `app/`, so it survives code updates and is
picked up by your normal `data/` backup.

**Admin → Account → Master workbook (admin only)** has the upload button.
Pick an `.xlsx` and use:

- **Upload workbook** — validates the file and saves it under the fixed name
  inside the app's `data/` directory under a fixed name (the uploaded filename is ignored).
- **Upload & import** — the same, then immediately applies it to the database.
- **Import current file** — re-imports the workbook already on the server.

The upload is crash-proof: the file is checked in memory (`.xlsx`, ≤10 MB,
sheets `STUDENTS` + `SUBJECTS`) before anything is replaced, written to a
temp file in the same directory, fsynced, then moved into place atomically.
The previous copy is kept as `master_data.xlsx.bak`. A bad upload leaves the
live workbook untouched. The card also shows the current path, size, sheet
row counts, and how many profiles/subjects are in the database.

Faculty and examiners cannot see or call these endpoints.

**`deploy/setup.sh` handles this automatically.** On every run it:

1. seeds the workbook in the app's `data/` directory
   from the deployed package (only when the package copy is newer, so a
   workbook updated directly on the server is never reverted), and
2. runs the importer against the new schema, printing the inserted/updated
   counts.

So the normal workflow is just:

```bash
unzip -o exam-system.zip
cd exam-system
sudo bash deploy/setup.sh
```

To refresh the roster without redeploying, replace the workbook in
the app's `data/` directory and run:

```bash
cd <app-dir>
sudo -u <service-user> <app-dir>/venv/bin/python <app-dir>/scripts/import_master.py
```

Or simply re-run `sudo bash deploy/setup.sh` after replacing it — the
import step is idempotent. The workbook can be the simplified two-sheet
format (`STUDENTS`: Application Id, Course Code, Course Name, Semester,
Division, Student Name; `SUBJECTS`: Sr. No., Semester, Subject Code, Subject Name,
Course Code) or the older five-sheet format. `Division` is optional: blank,
missing or unrecognised values become **ALL**; otherwise it is normalised to
**A** or **B**. The shipped workbook was regenerated with `csv-to-master-xlsx.html`
from the source files in `master data/`. Columns are matched **by header name**; `SEM-VI`, `VI` and `6` all convert to a semester number, rows
with a non-empty `Notes` are skipped, and Batch / Class Code / Academic Year
are derived when the sheet does not carry them (Batch = first two digits of
the Application Id; Class Code = course + stream + semester). Subjects are
matched by the university's long numeric code — the `Subject Code` value in
the simplified format — so a re-published list re-codes rows instead of
duplicating them, and question sets that pointed at the old code follow the
new one. The importer never deletes anything, creates missing
student logins and leaves existing accounts alone.

### Adding a student and enrolling a class

Admin → **Students** filters on a cascade of three dropdowns: **Course code**,
**Semester** and **Division** (`A`, `B`, `ALL`). Each offers an **All**
option, and each semester/division label carries its student count — e.g.
**Semester IV (108 students)**, **Division A (62 students)** — summed across
batches. Division letters are only offered when someone in that course +
semester has them; **ALL Divisions** is always available. A student with a
blank or unknown Division belongs to **ALL**; filtering by **A** or **B**
includes students explicitly in that division plus **ALL** students, while
**ALL Divisions** shows everyone. Changing the course or semester resets the
division filter. Each course option already reads `CODE — course name`, so
there is no separate
course-name dropdown. There is no subject selector here either; subjects belong
to the paper-upload card. Leave everything on All to see the complete roster.

The table shows each student's Application Id, name, course name, semester,
division and login status; course code, email and password are no longer
columns (the course-code filter already identifies the programme). The search
box matches roll no, name, course name and semester. CSV export still includes
the full credential fields.

**Create / enable logins** and **Disable all** act on the selected course +
semester (both must be chosen); **Export CSV** exports the rows currently
visible.

**Add or modify a student** is a collapsible card ? click its header to
expand or hide it (it starts collapsed). It takes an Application Id, name,
Course Code and Semester (auto-filled from the Id prefix: 26?II, 25?IV, 24?VI,
23?VIII), derives the class code, and creates the profile and login immediately.
Typing an Application Id that already exists switches the card into edit mode:
the student's details are loaded, the Id becomes read-only (it can never be
changed), and **Save changes** / **Cancel edit** replace the add button. The
login, password, disabled state and admission batch stay as they are ? only
name, course and semester move.

**Aggregate Students** (Admin only) is the promotion tab. Pick **Course code →
From semester** and the **academic year**, then **Build preview**. Nothing is
written to student records at this point: the preview lists only the essentials
— **# / Roll No / Name / Division / Promote**. **Division** comes from the
student's master-data record (A, B or ALL) and stays editable per student; the
**Promote** dropdown defaults to **Yes** for every student and can be switched
to **No** (the student stays in the current semester). Tick the confirmation
box, then **Apply migration**. Students with Promote = Yes move to the next
semester (half-yearly I→II … VII→VIII; Semester VIII graduates have their login
disabled), any changed Division is saved to the student profile/login/enrollment
snapshots, and the previous semester is written to the three-year enrollment
history. Every run is listed with its status and a **Roll back** button; rollback
restores semester, class and Division, and is refused while a newer run for the
same course is still applied. The exam pass rule (30% default, per-subject
override) and the suggested rule outcome still feed the audit trail but no
longer require inputs on the page. **Year history** in Student Records shows the
retained rows.

**Create exam** (Admin and Faculty) now asks only for **Course code → Semester →
Division**, then shows the papers available for that cohort. Batch, Course name
and Class code were removed: the server derives `class_code` and `batch` from
the master roster, and the same picker is used when editing a draft. The exam's
Division scopes its candidate roster and paper eligibility: an **ALL** exam
admits every division but only **ALL** papers; an **A** or **B** exam admits
that division's students (plus **ALL** students) and papers tagged with that
division or **ALL**. **Question pools are
never offered as exam papers** — only uploaded/generated paper sets appear as
chips, and the server rejects a raw pool id sent directly to `/api/exams`.
The exam start gate follows the same rule: an exam scoped **ALL** admits every
student; an exam scoped **A** or **B** admits that division's students and
**ALL** students. Frozen `exam_candidates`, paper-set assignments and reports
all carry the student's Division, and `_sync_division_snapshots()` backfills
existing snapshots after a workbook import without overwriting a real A/B
value.

**Student Records** (Admin and Faculty) is a fast-search report: type a roll no,
student name, subject code or course code, optionally choose a course, batch year
(current / last / 2 years back) and Division, and see every exam attempt with
subjects given, marks obtained / total marks, Absent entries and the date/time
the student attended. Division is also a column in the records table, the
per-student PDF and the consolidated report. Switch to **Course-wise consolidated** for a row-wise list of every exam with its name, status and per-exam marks, then
**Download PDF** for a university-headed ReportLab report (logo + university name).
Admin grants the dedicated `view_student_records` permission in **Staff & Permissions** to show or hide this panel for any faculty/examiner; add `view_all_reports` to let them see every exam (otherwise only exams they created).

**Print Attendance Sheet** (Live Dashboard / Reports) is scoped to the exam
selected in the dropdown: it prints only that exam's scheduled students whose
student login is **enabled**, together with the subjects its papers cover. The
sheet header is just **Attendance Sheet** with a second line such as
**BCA-Sem II** or **BCA-Sem IV** (programme stream + selected semester); there
is no `Class: CI201-...` line and no exam name in the title (the exam name
stays in the Exam field). The title/footer flow with the table, so printed
pages have no overlapping footer text.

Click **Create / enable logins** (or **Create logins for all students**):

- missing accounts are created with `roll_no` = Application Id,
  `name` = Student Name, `email` = `N/A`, and password = the Roll No;
- disabled accounts for that class are re-enabled;
- every other class is untouched.

The **Question Sets** panel (Admin, and the same panel in the Faculty/Examiner
console) has an **Upload a subject paper** card in the order **Course code →
Semester → Division → Subject code** (no Batch, Class code or duplicate
course-name field; the course dropdown shows `CODE — name`). Division defaults
to **ALL** and only gains A/B options when that course + semester has a split
cohort. The one
Subject code dropdown stays disabled until a course + semester are chosen, then
lists each subject as `<university code> <subject name>` on a single line. A
**Students who will receive this paper** table below the card re-renders from
`/api/students/preview` on every change — **# / roll number / name / division**
(the count line carries the course, semester and division) — so the uploader
can confirm the audience before uploading. Enter a paper name, choose a
`.csv`/`.zip`, and click
**Upload paper**; the set is saved for that course + semester + division +
subject. Paper-set families are keyed by course + semester + subject +
division, so Division A, Division B and ALL papers of the same subject stay
separate families (`_paper_set_key`). Admin
controls faculty access with the `upload_questions` grant in **Staff &
Permissions**. The **Existing question sets** table has an admin-only
**Delete** action on every row: a wrong or obsolete pool/paper set and its
questions are removed, generated sets are detached from a deleted pool, and a
set already scheduled in an exam is refused until that exam is edited or
removed (`DELETE /api/question-sets/{id}`). The **Difficulty** column shows
`low/medium/high` as `remaining/total` for every row when the CSV carried
difficulty tags (so a question bank and a generated paper set can be told
apart at a glance), and a dash (`—`) when a set's CSV had no `difficulty`
values, instead of a misleading `0/0 • 0/0 • 0/0`.

### Additional labelled paper sets (SET A / B / C / D)
A single paper uses **Upload paper** in the card above: it is saved directly for
that course + semester + division + subject (as an ordinary paper), is
selectable in Exams, and keeps the existing per-student question and option
randomization at exam start. Adding a non-blank `difficulty` column turns that
upload into a **Pool** instead, usable by **Generate random paper sets from a
pool**.

When one subject needs two to four labelled versions, use the **Upload paper
sets (SET A / B / C / D)** card below: choose 2-4 files in SET A, SET B, SET C,
SET D order in its multi-file picker and click **Upload paper sets**. Labels
are assigned automatically in file order, a label can never be reused, a
family can have at most four sets, and a failed file rolls the whole batch
back so no half family is left behind. A `difficulty` column in a labelled
set's CSV is stored per question for the Difficulty column but never turns the
labelled set into a pool. Each student is frozen to one labelled set, and at
exam start that student's own **question order and option lettering are
shuffled per student** (seeded from exam + roll number + set/question, within
each subject tab) and persisted on the session, exactly like a single paper.
Two students who receive the same SET B therefore see different question and
option sequences; refresh/resume keeps the persisted layout, scoring always
translates back to the real option labels, and the individual PDF report
replays the student's own question and option order. Uploads
start with the sequential default (1st student gets SET A, 2nd SET B, 3rd
SET C, 4th SET D, then repeat). A lone labelled set behaves like an ordinary
paper until its sibling arrives. In **Create exam** the paper chips show
`Set A`, `Set B`, ...; selecting two or more sets of the same subject opens
the visual **Paper set sequence for students** picker. Every possible order is
listed as a clickable card — with **N** sets there are **N!** patterns (2 sets
= 2, 3 sets = 6, 4 sets = 24) — and the selected card updates a live preview
showing which set the 1st, 2nd, 3rd... student receives, repeating down the
roll list. The chosen sequence is stored on the exam (`round_robin` for the
natural A→B→C→D order, `order:ACB` etc. for any other permutation), restored
when editing a draft exam, and applied once to the frozen roster (each student
is pinned to one set for that subject), so a resume, a different PC or a later
promotion never changes a student's paper. Each student's exam screen serves
only their own set, while the attendance sheet still lists the whole class and
reports count one paper per subject rather than one per uploaded set.

Once the exam is scheduled, the assigned **SET A / SET B** badge is visible in
**Student Progress** (under each student's exam tick), in the **Live Student
Status** table's *Paper Set* column, on the student's landing-page exam card,
and during the exam on the subject tab (one badge only). Before
scheduling there is no assignment, so these views show no badge. The individual
**student PDF report** likewise lists `Paper Set: SET A` once in the header and
contains only that student's own questions — sibling sets and any redundant
`SET A Q1:` prefixes in stored question text are never printed. The **Exam
Name** row sits in the same left column as `Roll Number` / `Division` / `Paper
Set` / `Exam Date` / `Duration`, with the same label/value start points; a long
name wraps inside its own value cell so it never overlaps the right column.
The student landing page shows the signed-in name together with the roll number (also
carried into the rules and exam screens) so a shared lab PC is unambiguous.

**Disable all** disables exactly that class. Faculty/exam scheduling does not
need a separate step: creating or scheduling an exam for a class
automatically enables that class's logins, and closing the exam (manually or
by the scheduler when its window ends) disables them again — while skipping
any student still mid-attempt on another live exam.

## Upload a subject paper (admin and faculty)
`POST /api/questions/upload`. A paper belongs to one master subject and is
uploaded against `course_code + semester_no + subject_code + subject_name`
(the console fills these from the **Course code → Semester → Subject code**
picker; there is no batch/class step). The subject must exist in that
semester; both Regular and `· Research` tracks are listed and a paper from a
different semester is rejected. `GET /api/students/preview` returns the roll
numbers and names the paper will reach.

The card sits at the top of **Question Sets** in both the Admin console and
the Faculty/Examiner console. Admin can grant or revoke it per staff account
under **Staff & Permissions → `upload_questions`**; without that permission
the faculty panel is hidden.

The file is either:

**Plain CSV** (no images) — same as before, one of the CSVs in `sample_csvs/`.

**ZIP with diagram/option images** — package one CSV together with its image
files. The CSV gets 5 extra *optional* columns, each holding just the image's
filename (leave blank for no image):
```
question_image,option_a_image,option_b_image,option_c_image,option_d_image
```
Example row (diagram on the question, plain-text options):
```csv
question_text,question_image,option_a,option_a_image,option_b,option_b_image,option_c,option_c_image,option_d,option_d_image,correct_options,question_type,marks,negative_marks
"Look at the diagram. Which layer sits directly below Transport?",osi_layers.png,Session,,Network,,Data Link,,Application,,B,single,2,0.5
```
Each image file just needs to be **somewhere in the zip** (flat or in a
subfolder — filenames are matched by basename) and under 3MB. This also works
for the chemistry-reaction-diagram style questions where the *options
themselves* are images (e.g. structural formulas) — just point
`option_a_image`/`option_b_image`/etc. at the relevant diagram and leave the
option text blank or as a short label like "(a)".

See `sample_csvs/networking_with_images.zip` for a working example (2
questions, 1 shared diagram). Images are stored under
`static/uploads/qimg/<question_set_id>/` and served at
`/uploads/qimg/<question_set_id>/<filename>` — already wired into the student
exam screen (`static/js/student.js` renders `question_image` above the
question text and `option_images[key]` under each option).

If a CSV references an image that isn't in the zip, or is uploaded plain
without any zip, the upload is rejected with a row-numbered error rather than
partially importing.

## LaTeX math in questions
Question text and options may contain LaTeX. MathJax 3.2.2 is vendored at
`static/vendor/mathjax/tex-svg.js` and loaded only by the student client, so
rendering works with no internet access at exam time and needs no Python
package.

Supported delimiters:
- inline `\( ... \)` and `$ ... $`
- display `\[ ... \]` and `$$ ... $$`

`student.js` calls `typesetMath()` after rebuilding the question stem, the
options, the pre-submit review table, and the post-submit response table. Do
not truncate question or option text in those tables — a cut delimiter leaves
the rest of the page unrendered.

The bundle is ~2.2 MB raw. `tex-svg.js.gz` is shipped beside it and
`deploy/nginx_exam.conf` serves `/vendor/` directly with `gzip_static on`, so
500 students fetching it at exam start do not load the Python workers.

## LaTeX math in PDF reports
The post-exam PDFs render the same LaTeX as real mathematics. A browser is not
available server-side, so `app/pdf_math.py` renders each formula with
**matplotlib's mathtext** (Computer Modern fontset, 300 dpi, transparent PNG)
and embeds it inline in the ReportLab paragraph. Images are aligned on their
own TeX baseline, so fractions, integrals and limits sit correctly next to the
surrounding text and option letters. Everything is local — no LaTeX
installation, no CDN, no network access.

This one function, `_generate_student_report_pdf()`, is what the individual
student report endpoint, **Create Full Backup**, the yearly backup and bulk
report generation all call, so every PDF in `pdf_reports/` gets the same
treatment. It also replays the student's own persisted `question_order` and
`option_shuffle`, so the question sequence and the option lettering in the PDF
are exactly what that student saw on screen — including for labelled
SET A/B/C/D papers where several students receive the same set. The submitted
**View Responses** review uses the same replay and shows both the selected
option (in the student's displayed lettering) and the correct answer mapped to
those displayed labels.

The detail section is a five-column scorecard — **Q# | Question | Student's
Answer | Correct Answer | Result** — one row per question in the student's own
order. It shows the question as displayed, the option(s) the student actually
picked (with their lettering), the key, and Correct / Wrong / Not Answered.
Nothing is truncated. A formula that fills its own line is emitted as a real
image flowable, because ReportLab 5 sizes a line from the font's ascent and
descent only — a tall integral embedded inline would otherwise draw outside its
row and be clipped. If matplotlib is missing or a formula cannot be parsed,
that snippet falls back to a readable Unicode rendering instead of failing the
report.

`matplotlib` is in `requirements.txt`, so `deploy/setup.sh` (and the update
path) installs it with everything else. First PDF in a worker pays ~0.5 s of
matplotlib start-up; rendered formulas are cached per process, so subsequent
reports are fast. If the VM cannot reach PyPI, pre-stage the `matplotlib` and
`numpy` wheels (`pip download matplotlib numpy -d wheels/`) and install with
`--no-index --find-links wheels/`; without matplotlib the report still builds,
with formulas approximated in Unicode.

Note: on the single **Upload paper** path, a CSV where **any** row has a
non-blank `difficulty` becomes a pool, and pools are intentionally hidden from
the exam builder's question-set picker. Use **Generate sets** first, or leave
the `difficulty` column blank to upload a finished paper as a normal set. The
multi-file **Upload paper sets** path keeps labelled sets as ordinary paper
sets even when their CSV carries difficulty tags.

## If you already deployed before this feature
Re-run `schema.sql` against your existing database — the new image columns
use `ADD COLUMN IF NOT EXISTS`, so it's safe to apply on top of live data:
```bash
Apply `schema.sql` using the app's database role and connection settings from the root-only environment file.
```

## Difficulty pools + random non-overlapping paper sets
Add an optional `difficulty` column (`low`/`medium`/`high`) to a question
CSV — on the single **Upload paper** path any row with a non-blank value marks
the whole upload as a **pool** rather than a ready-to-use paper (e.g. 150
questions, 50 per level). On the multi-file **Upload paper sets** path the
tags are kept on the labelled sets for the Difficulty column without turning
them into pools.

From the pool's row in the admin/professor Question Sets page, use
**"Generate random paper sets from a pool"**: first choose a **Pool**; the
**Semester for generated sets** field stays disabled until a pool is selected,
then unlocks and is filled from the pool (or the uploader's current semester
for an unscoped legacy pool). Then specify how many questions per difficulty
level (e.g. 10 low / 10 medium / 10 high) and how many sets to generate (e.g.
2, for Set A and Set B). The server:
- Validates the request against how many questions are **actually still
  unused** at each level — before creating anything — and rejects with a
  specific "only N remain" message if there isn't enough.
- Randomly selects non-overlapping questions per set, guaranteed zero shared
  questions between Set A and Set B, or against any set generated from this
  same pool in an earlier call (labeling continues correctly, A/B/C/...).
- Each generated set is an ordinary labelled paper set afterward and uses the
  same sequential allocation and per-student question/option shuffle at exam
  start as uploaded labelled sets. It always carries the chosen semester, so
  it appears in the exam builder as soon as you pick that class. Older sets
  generated before this scope was stored are backfilled from their pool when
  `setup.sh` applies `schema.sql`.

## Per-student question and option randomization
Every exam — a single paper or a labelled SET A/B/C/D paper set — gives each
student their own **question order** and **option lettering** (A-D), generated
once on their first `/start` call and persisted on the exam session. Shuffling
is seeded deterministically from the exam, roll number and set/question, so
two students receiving the same paper set get different layouts while a
regenerated layout for the same student stays stable. The persisted layout is
reused on resume (including from a different PC after a crash), never
re-shuffled, and replayed by the student PDF report and submitted-response
review. Shuffling happens automatically for every exam, no configuration
needed. It is scoped within each subject tab (never mixes questions across
subjects) and is purely a display-layer transformation — scoring always
translates a student's selection back to the real option before comparing
against the stored correct answer, verified directly against both a
fully-correct and a fully-wrong submission before shipping this.

## Result export — Google Forms-style answer sheet (CSV / Excel)
`GET /api/reports/{exam_id}/answer-sheet.csv` and `.../answer-sheet.xlsx`
replace the old PDF marksheet features entirely (removed). One row per
student (roll no, name, status), one column per question — using the exam's
canonical question order so the same column means the same question for
every student regardless of their own shuffled view — showing the actual
**answer text** they selected (not a letter, since letters are shuffled per
student and meaningless across a cohort), plus a Total Score column. A
student who hasn't submitted yet shows correctly as blank, not a false
zero. Also downloadable from the Live Dashboard's existing CSV buttons,
which are unchanged.

## Create + go live an exam
`POST /api/exams` with `name`, `duration_minutes`, and comma-separated
`question_set_ids` (defines the subject tab order) → then
`POST /api/exams/{id}/go-live`.

## Grant makeup exam access (one student or many)
On the Exams page, a closed exam shows a roll-number box next to **Grant
makeup**. Enter one ID or a batch separated by commas:

```
2026CS0001, 2026CS0002, 2026CS0003
```

Spaces, semicolons and newlines are also accepted as separators, so a pasted
column works; duplicates collapse and spaces around each ID are ignored. Each
ID is validated on its own:

- unknown roll number → *not granted: no student with this roll number*
- student already submitted → *not granted: already submitted this exam*
- every valid ID in the same request is still granted, so one typo never blocks the batch

The response reports the three groups (`granted`, `already_granted`,
`invalid`) and the UI shows them under the input. A student with a stale
unsubmitted session is reset to a fresh attempt, exactly as the single-ID
flow always did.

## Reliability under load and hardware failure

Two things worth knowing about, both verified with real end-to-end tests
(not just described in comments):

**Login queuing under heavy concurrent load.** bcrypt password verification
is genuinely CPU-bound work -- unlike most of this app's other endpoints,
more server threads don't add real throughput here, since they're all
still competing for the same handful of physical CPU cores. Rather than
letting hundreds of concurrent logins fight over the CPU simultaneously
(which showed up as real failures under load testing), the login endpoint
gates actual password verification through a small admission-control
queue (`EXAM_LOGIN_CONCURRENCY_PER_WORKER`, default 2 per uvicorn worker).
Excess requests wait their turn in order rather than failing outright --
verified with 60 genuinely concurrent login requests all succeeding
cleanly, in a fraction of the time overloading the CPU outright would take.

**A student's PC fails mid-exam -- move them to a different machine.** This
was already built into the session design (`start_or_resume_exam`'s
docstring literally anticipates "a relogin from a different PC after a
crash"), but had a real bug that would have silently defeated it: the app
only ever read the raw TCP connection's source IP, which -- since nginx
proxies every request to the app from the local loopback address -- meant every single
student's request looked like it came from the exact same machine. Fixed
by reading the `X-Real-IP` header nginx actually sets. Verified with a
full real test: student starts on Machine A, saves an answer; a login
attempt from Machine B while Machine A is still active is correctly
**blocked** (`409`, someone else might genuinely still be using that
session); after Machine A goes stale (default 45s with no heartbeat --
`SESSION_STALE_SECONDS`), logging in from Machine B correctly resumes the
**same session**: same session ID, exam end time completely unchanged
(timer keeps counting from the original start, never resets), and the
previously-saved answer is restored exactly as left. An audit log entry
records the takeover with both IPs for accountability.

In practice: if a student's PC dies mid-exam, just move them to any other
free PC and have them log in again with the same roll number -- no admin
action needed, and their progress and remaining time carry over exactly.

## Before exam day — load testing

`testing/load_test.py` simulates 50/400/500+ concurrent students hitting
the real server — login, start exam, answer questions with realistic
think-time between each, submit — while tracking live throughput and
latency, then prints a full benchmark report with a pass/fail verdict.

Run it from a **separate machine** on the same LAN, never from the exam
server VM itself (otherwise you're competing with the server for the same
CPU/network, which gives meaningless numbers):

```bash
pip install aiohttp   # one-time, on the machine you're running FROM

python3 testing/load_test.py --url http://<your-VM-IP> \
  --admin-user admin --admin-password <yours> \
  --students 500 --setup --cleanup
```

`--setup` has the script create its own throwaway test students and a test
exam automatically (against whatever question set already exists on the
server); `--cleanup` removes all of that afterward. Full flag reference is
in the script's own `--help` / module docstring.

Real output looks like this while it runs:
```
[  12.4s] logged in:  380/500  started:  372  submitted:  201  failed:    0  |  req/s:  145.3  total req:   3820  errors:    0 ( 0.0%)
```
and ends with a per-endpoint latency table (avg/p50/p95/p99/max) plus a
plain PASS/ATTENTION verdict against reasonable thresholds. Also watch
`vmstat`/`iostat`/`pg_stat_activity` on the server itself in a second SSH
session while it runs, for the full picture.

Each run also saves its own results as `testing/results/result_<timestamp>_<N>students.json`.

### Turning results into a report for a non-technical decision-maker

Run the test at a few different batch sizes (e.g. 50, 200, 500) to build up
several result files, then combine them into one polished HTML report:

```bash
cd testing
python3 generate_report.py results/*.json -o benchmark_report.html
```

Open `benchmark_report.html` in any browser — no internet connection
needed, every chart is plain SVG built directly into the file. It includes:
- A plain-language executive summary and a concrete recommendation (e.g.
  *"keep simultaneous logins at or below 200 students; issues appeared
  starting at 500"*), derived from where the numbers actually degrade, not
  just whether the biggest run passed.
- Bar charts comparing login response time, error rate, and throughput
  across every batch size tested — red bars mark values past a sensible
  threshold (3s response time, 1% error rate).
- A detailed per-endpoint breakdown for each individual run, for anyone
  who wants to dig deeper.

## Not yet built (flag if you want these next)
- Result/report export (PDF) — CSV export with subject-wise backup already exists (see below)
- Admin panel for editing/deleting individual questions after CSV upload

## Features added since initial build
- **Division (A / B / ALL)** — the master workbook gained a `Division` column right before `Student Name`; blank or unknown values mean **ALL**. The Admin Students panel, paper upload, exam scheduling, Student Progress and Student Records all use the cascade **Course code → Semester → Division**, and each row shows the student's Division. Uploading a paper with a Division tags the set and keeps Division A/B/ALL families separate; scheduling an exam with a Division scopes its candidate roster, paper chips and start gate to that Division (plus ALL students/papers). Division is stored on profiles, users, question sets, exams, frozen exam candidates, enrollment history, set assignments, results/answer-sheet exports and every PDF. Existing snapshot rows are backfilled after a workbook import without overwriting a real A/B value. Both offline tools (`csv-to-master-xlsx.html`, `append-to-master.html`) preserve and emit the `Division` column; `csv-to-master-xlsx.html` also previews the A / B / ALL split per batch + semester.
- **Aggregate Students / promotion** — Admin → Aggregate Students previews a half-yearly promotion (I→II, II→III … VIII→Graduate) for one course + semester. The rules card needs only Course code, From semester and Academic year (no pass-percentage or backlog inputs); the preview table shows **# / Roll No / Name / Division / Promote**, with **Division** loaded from master data (A / B / ALL, editable dropdown) and **Promote** a Yes/No selector that defaults to **Yes** (No → hold in the current semester). On **Apply migration** promoted students move up, graduates are disabled, and any changed Division is persisted to the student profile, login and enrollment snapshots. Nothing moves until the confirmation tick and Apply; applied runs are reversible (rollback restores semester/class/Division), and every run is audited. The last three academic years of semester/class history are kept in Student Records → **Year history**; exam rosters are frozen at scheduling time so old attendance sheets and reports still resolve after promotion. Cache busters `v=20261212z`.
- **Admin/Professor/Student GUI consoles** — full web UI, no more curl needed for day-to-day use
- **Image-question support** — upload a .zip with CSV + diagrams; see the image-question section above
- **Password change** (Account tab, admin/professor)
- **Student database clear/delete** — per-row remove or "Clear All Students" on the Students panel
- **Subject-wise results report + on-disk backup** — Live Dashboard → "Download Results (CSV)". Every download also silently saves a timestamped copy to `report_backups/` on the server, independent of whether the browser download gets kept.
- **Marked-for-review submit warning** — students get a clear list of unresolved marked questions before submitting, with a one-click jump to review them
- **Exam scheduling + auto go-live** — set an optional start date/time when creating an exam; a background task checks every 15s and flips it live automatically. Students see a live "Starts in HH:MM:SS" countdown (TCS iON-style) before it goes live.
- **Stop Exam button** — closes a live exam so it disappears from students who haven't started, without force-ending anyone already mid-exam
- **Student Progress matrix** — per-student × per-exam attempt tracker (✓ submitted, ● in-progress, — not attempted) on both Admin and Professor consoles, with Batch and Semester columns and Course code / Semester filters showing which cohort each student belongs to; faculty see the panel when Admin grants `view_own_reports` or `view_all_reports`
- **Exam lockdown** — fullscreen requested on exam start, right-click/copy/cut/paste/text-selection blocked, common devtools/print shortcuts blocked, and fullscreen-exit is detected, logged, and shown as a flag count on the live dashboard. This is a deterrent, not an unbreakable barrier — see the note in `static/js/student.js` above `enterExamLockdown()`.
- **Tick-type (checkbox/multi-select) MCQ** — already supported via `question_type: multiple`; see `sample_csvs/tick_type_mcq_sample.csv` for the CSV format. Scoring requires an exact match of the full correct set — partial or over-selection scores as fully wrong, not partial credit.
- **Math-rendered PDF reports** — the per-student PDF (and every PDF inside a full backup's `pdf_reports/`) now renders LaTeX as real mathematics via matplotlib mathtext, replays the student's own question and option order, and marks their selected answer against the correct one. See "LaTeX math in PDF reports" above.
- **Bulk makeup exam access** — the closed-exam row accepts one roll number or a comma-separated batch (10+ at once). Duplicates and stray spaces are cleaned up, each ID is validated separately, invalid IDs are reported without blocking the valid ones, and the result is shown under the input. See "Grant makeup exam access" above.
- **Batch/class-driven enrollment** — master students and subjects come from one Excel workbook (`scripts/import_master.py`), students are enrolled a class at a time, and question sets, exams, login enable/disable and the student's exam list are all scoped to that class's semester. See "Import the master workbook" above.
- **Simplified workbook + searchable student directory** — `master_data.xlsx` can now be the two-sheet format (`STUDENTS` + `SUBJECTS`), with batch, class, academic year and university code derived on import. The workbook is kept outside the repository so no roster data is published. Admin → Students shows the whole roster at once and filters it through Course code (options carry the name) and Semester dropdowns (student counts on each semester); login creation, disabling and CSV export act on the selected course + semester. A paper's subject is chosen on the Question Sets upload card, which also previews the students who will receive it.

## Verified working end-to-end (tested against a real Postgres + running server)
Admin login → create professor with permission grants → professor login →
upload all 4 sample CSVs → create exam spanning 2 subjects → go live →
import the master workbook → enroll a class → student roll-number login → list live exams →
start exam (returns merged multi-subject question payload) → autosave answer →
server-authoritative time-remaining → live dashboard shows real-time attempt
count → submit → score computed correctly → dashboard reveals score only
post-submit.

Two real bugs were caught and fixed during this testing (not just theoretical):
1. `schema.sql` must be applied as the application's database role, not as the
   `postgres` superuser — otherwise the app can create the DB but can't read/write its
   own tables. Fixed in `deploy_fresh_server.sh`.
2. `passlib` + newer `bcrypt` (4.1+) are incompatible. Pinned to `bcrypt==4.0.1`
   in `requirements.txt`.
3. A CSV row with an unquoted comma inside the question text silently shifts
   every later column. The upload endpoint now detects this and returns a
   clear, row-numbered error instead of a raw 500.
