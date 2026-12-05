# Action Inbox

Action Inbox is a browser-first, source-linked connected planner. Consented Gmail imports remain readable and feed an internal calendar/agenda with evidence-backed proposals when extraction is available. Proposals, approved/manual tasks, and existing external Calendar events remain distinct; an internal suggestion is not permission to create a task or external event. Reminders are persistent in-app metadata, not delivered notifications.

## Contributors: start here

Read the **[Contributor guide](CONTRIBUTING.md)** for local setup, a credential-free synthetic workspace, development/review steps, course deliverables, and troubleshooting.

Choose your role: [Developer](skills/developer/SKILL.md) · [UI Designer](skills/ui-designer/SKILL.md) · [QA](skills/qa/SKILL.md) · [PM](skills/pm/SKILL.md). For agent work, start with [AGENTS.md](AGENTS.md) and the [task/handoff template](docs/templates/agent-task.md). Role assignments are separate from repository permissions.

Development references: **[SRS v2.0](docs/requirements/srs-v2.0.md)** · **[CDR architecture, class/sequence diagrams and data model](docs/architecture/cdr/README.md)** · **[Human-approval ADR](docs/adr/course-0001-human-approval-boundary.md)**. These are developer-facing text and diagrams synchronized from Drive, not presentation or submission archives.

The [canonical branch and PR workflow](CONTRIBUTING.md#4-implement-review-and-prove-a-change) requires short-lived `feature/*`, `fix/*`, `docs/*`, or `chore/*` branches and PRs to `main`, with **zero required approvals**. Authors may self-review and squash-merge once `CI` / `Quality gate` succeeds on the latest commit integrated with current `main`, conflicts are resolved, and conversations are resolved; delete merged branches. Synchronize through `git fetch origin` and `git merge origin/main`, coordinate overlapping changes, and never directly push/force-push `main` or rewrite shared branches. Independent course-document review remains a separate requirement.

**Enforced protection:** Public-repository `main` protection requires PRs, an up-to-date branch, the GitHub Actions **`Quality gate`** check, resolved conversations, and linear history, including for administrators. Force pushes and branch deletion are disabled. Required approvals remain **zero**; code-owner and last-push approval are not required.

Configured GitHub settings permit squash merges only, delete merged branches automatically, and enable branch updates and Actions. Only authorized writers can push repository branches or merge PRs; public readers can clone, fork, and propose PRs. See the contributor guide's enforcement status.

## Status

The repository is hosted publicly at [kim-913/action-inbox-mscs2101](https://github.com/kim-913/action-inbox-mscs2101) with the project owner's explicit approval. Public source access is not app deployment or access to user data. Keep credentials, local data, and handoff notes out of Git. The browser/API implementation includes cookie-based Google login, bounded durable Gmail import, source review, tasks, an internal planner, a separate read-only Sofia Canvas calendar subscription, explicit external Calendar approval, and retention controls. The user reported successful real Google sign-in/import and, after the identified-client fix, successful real Canvas import. This is not all-user provider or paid-model acceptance. Paid extraction remains disabled. See `docs/architecture/api-contract.md`, `docs/architecture/deployment.md`, `docs/testing/p0-evidence.md`, and `docs/testing/canvas-subscription-evidence.md` for observed checks and limits.

### Approved Phase 2 direction

The user approved incremental Outlook and Canvas connectors, a first-class internal calendar rather than requiring an external calendar, and optional reminders one or two days before assignments plus immediate/time-sensitive work such as flights. Broader OAuth integrations and notification delivery remain roadmap goals. The separately approved Canvas calendar-only subscription below is narrower than full course/grade/submission access. Official API setup/consent is still required for future full integrations; Canvas assignment due dates can be native data, while event times are not automatically deadlines.

Under the user's November 22 delegated finalization decisions, P0 AC-09 covers creation, editing and cancellation of owned approved/manual task reminder metadata, persisted and clearly labelled as having no delivery. This aligns with SRS v2.0 FR17 and the submitted STP. Notification delivery is outside this release; any future channel or SMS option needs separate permission, mechanism, cost approval and observed end-to-end delivery. No message send or fake enabled delivery control is authorized. See `EXECUTION_PLAN.md` and the future roadmap in `docs/requirements/phase-2.md`.

### Shared display window and source views

Use **Display window → Change** at the top of the signed-in workspace: choose **7 days**, **30 days**, or **Custom** (1–365), then **Apply**. The saved window remains visible while its controls are collapsed. The account-owned setting survives reload and new sessions. Gmail lists show messages received in the last N local calendar days, including today; tasks, Canvas and Calendar show due dates or overlapping events from today through the next N−1 days. Each surface states its exact dates and browser timezone. Undated work is separately labelled, not counted as dated matches.

Planner source controls separate **All**, **Gmail**, **Canvas**, **Google Calendar**, and **Manual tasks**. Gmail remains readable without AI extraction. An upcoming proposal or approved task can still link to an older source email; receipt time is not its deadline. Tasks also have their own source selector. Source selection resets when the signed-in workspace is replaced; the saved day count does not.

This filters displayed data, not retention or ingestion. Gmail imports remain bounded to the latest 14 days and 100 messages; selecting 30 days does not backfill older mail. Canvas remains its limited imported feed, and Calendar remains a provider-bounded snapshot of at most 100 events. Matching pages must be loaded explicitly. Failed preference saves retain the previous active window, and changing a task's date outside the window does not remove access to its selected detail.

### Canvas calendar-only connection

In Canvas, open **Calendar → Calendar Feed**, then paste the private subscription link **only into this app's Connections → Canvas secure input**. Do not paste it into chat, screenshots, issue reports, or source control: the link grants read access. The app accepts only the Sofia institution's HTTPS user-calendar feed, encrypts the credential on the server, clears the input, and never returns the saved URL.

Initial connect reads the feed; later updates require **Refresh**. The planner preserves Canvas assignment due dates separately from event start/end. A date-only assignment does not reveal an exact due clock time. The feed is a limited window (typically 30 days past and 366 days ahead), not complete coursework; this app rejects imports above 1,000 items instead of silently truncating. Failed refresh retains the last successful snapshot. Grades, submissions, completion state, undated assignments, and To Do coverage are not supplied or guaranteed by this integration.

Canvas disconnect deletes this app's saved feed and imported items only; it does not revoke or change anything in Canvas. Google disconnect leaves Canvas intact; deleting the app account removes both local sources. There are no automatic external calendar writes, delivered notifications, or AI calls for Canvas dates. Full Canvas OAuth still needs institution application credentials. The user reported their real feed import working after the transport identification fix; private items were not inspected by an agent. Imported Canvas entries do not currently have a local completion control or authoritative Canvas submission/completion state; app-owned manual/approved tasks remain separately completable.

## Try it (instructors and reviewers)

There are two ways to see the app. Option 2 needs no account or approval.

### Option 1: hosted app

The team-operated deployment is at **https://mscs2101.kerr-d.com**.

Sign-in is limited to approved Google accounts. The app reads Gmail, which Google treats as a restricted scope, so the OAuth app stays in **Testing** mode until it passes Google verification. Only listed accounts can sign in. To get access:

1. Email the team the Google address you want to use.
2. We add it to **both** allowlists: the Google Cloud consent screen's Test users and the deployment's `GOOGLE_ALLOWED_EMAILS`. Missing either one blocks sign-in.
3. Sign in. Google will show "Google hasn't verified this app". Choose **Advanced → Continue**.

After sign-in the app imports, read-only, at most 100 messages from the last 14 days of that mailbox. If you would rather not connect your own mailbox, ask us for the approved test account, which holds only synthetic practice emails. Known issue: the deployment also answers on plain HTTP (test T34); use the `https://` address.

### Option 2: run it locally with synthetic data

No Google, Canvas or OpenAI credentials are needed. Gmail, Calendar, Canvas and the model are replaced by local synthetic providers, so this shows the full workflow but is not real-provider evidence. You need Node.js 22.12+, npm 11+ and Docker.

```bash
git clone https://github.com/kim-913/action-inbox-mscs2101.git
cd action-inbox-mscs2101
npm ci
docker run --name action-inbox-contributor-db \
  -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=local-only \
  -e POSTGRES_DB=action_inbox_smoke \
  -p 127.0.0.1:55433:5432 -d postgres:16
```

When `docker exec action-inbox-contributor-db pg_isready -U postgres -d action_inbox_smoke` reports `accepting connections`, start two terminals:

```bash
# Terminal 1: API with synthetic providers (SMOKE_EXTRACTION=synthetic shows AI suggestions)
SMOKE_EXTRACTION=synthetic \
TEST_DATABASE_URL=postgresql://postgres:local-only@127.0.0.1:55433/action_inbox_smoke \
  npm run smoke:local-providers

# Terminal 2: web app
VITE_API_URL=http://127.0.0.1:3002 \
  npm run dev --workspace @action-inbox/web -- --host 127.0.0.1 --port 5174 --strictPort
```

Open **http://127.0.0.1:3002/__smoke/start** in a private or separate browser window. It signs in a synthetic user and imports six synthetic emails. Ports 55433, 3002 and 5174 must be free. Full details, Canvas fixtures and reset steps are in [CONTRIBUTING.md, Mode A](CONTRIBUTING.md#mode-a--authenticated-synthetic-workspace-recommended).

## Structure

- `apps/web` — React and Vite browser client
- `services/api` — Fastify API and integration boundary
- `packages/contracts` — runtime-validated shared API contracts
- `database/migrations` — reviewable PostgreSQL migrations
- `docs` — engineering and course evidence as it is produced
- `EXECUTION_PLAN.md` — scope, architecture, milestones, and acceptance criteria

## Prerequisites

- Node.js 22.12 or newer
- npm 11 or newer
- PostgreSQL 16 or a compatible managed PostgreSQL database for database-backed milestones
- A current browser for local web testing

## Local setup

Use the **[Contributor guide setup](CONTRIBUTING.md#3-local-setup-choose-a-mode)** as the canonical onboarding procedure. It provides an authenticated synthetic workspace without real provider credentials, separate database-test setup, and the approved real-provider path.

The owner's persistent preview uses web 5173 / API 3000 / database 55432 and serves a production build, not HMR. Do not reuse those services or overwrite `apps/web/dist`. Contributor development uses separate services, a disposable database, and an isolated browser profile. Deployment remains a separate action governed by [deployment configuration](docs/architecture/deployment.md).

The browser supports login/logout/session rotation, inbox/source evidence, edit/approve/reject, manual task creation and status updates, retained last-success error states, explicit calendar creation/upcoming events, and disconnect/delete. Create intents live only in memory and private drafts/cache are cleared when authentication ends. Reminder controls store labelled in-app due metadata only, not delivered notifications.

## Quality checks

```bash
npm ci
npm run typecheck
npm run lint
npm run format:check
TEST_DATABASE_URL=postgresql://postgres:local-only@127.0.0.1:55433/action_inbox_test npm test
VITE_API_URL=http://127.0.0.1:3002 npm run build --workspace @action-inbox/web -- --outDir ../../.local-preview/ci-dist
```

Create the disposable PostgreSQL 16 test database using [CONTRIBUTING.md](CONTRIBUTING.md) first. Without `TEST_DATABASE_URL`, database tests explicitly skip; that is not a full merge-gate pass.

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) defines workflow `CI` and stable check **`Quality gate`** on pull requests, pushes to `main`, and manual dispatch. Using Node.js 22/npm 11 and disposable PostgreSQL 16, it runs the gates above including all database suites without skips and an isolated production build. No real secrets/providers or deployments are involved. Protected `main` requires this GitHub Actions check and an up-to-date branch while retaining zero approvals.

The security gate is `python3 scripts/security-gate.py`: pinned Semgrep 1.186.0 with seven local rules, checksum-pinned Gitleaks 8.30.1, and npm audit with zero vulnerabilities at every severity. Positive controls and scanner/report errors fail closed. The JSX parser issue is resolved without suppression; two exact public-prose secret false positives expire on 2026-12-31. See [security review](docs/security/local-review.md).

The finalization run passed **381 tests** (102 web, 261 API, 18 contracts), with zero skips, on Node 22.23.5/PostgreSQL 16. Typechecking, lint and the isolated production build passed. [P0 evidence](docs/testing/p0-evidence.md) records synthetic workflow results, screenshots, timings, and all 50 requirement mappings. This is not blanket release acceptance: approved real-model evaluation, four-user Google acceptance, hosted HTTPS acceptance and a non-developer rehearsal remain separate evidence gaps.

The versioned 50-message anonymized evaluation set is `test-data/anonymized/v1/cases.json`. `npm run evaluate -- saved-predictions.json` evaluates saved outputs offline and records provenance; it does not call a model and passing deterministic fixtures does not establish real model accuracy.

For reproducible local-only browser workflow smoke, use a separate disposable loopback `action_inbox_smoke` database (never the live preview on 55432) and run `TEST_DATABASE_URL=… npm run smoke:local-providers`. The harness API uses 3002 and expects a web app on 5174 built/configured with `VITE_API_URL=http://127.0.0.1:3002`. Extraction is disabled by default; `SMOKE_EXTRACTION=synthetic` uses only the loopback synthetic HTTP response provider. This explicit **test harness** exercises actual API/database paths and must not be used as a deployment or claimed as live provider evidence.

In the separate profile, open **http://127.0.0.1:3002/__smoke/start** to bootstrap the real synthetic OAuth state/callback flow and return to 5174; production auth guards are unchanged. Optional `SMOKE_MESSAGE_COUNT=100` supports performance rehearsal (default: six delayed messages). Harness Gmail deadlines, Calendar and Canvas dates are current-relative; committed test fixtures stay static. Follow the [production-build rehearsal and reset guide](CONTRIBUTING.md#production-build-demo-rehearsal-and-reset).

No real OAuth credentials, tokens, raw private emails, or non-anonymized test data belong in this repository or the shared Drive folder.

## Local commit discipline

Commit one coherent working feature with its tests and documentation after centralized checks. Small logical commits are preferred to a giant eventual-publication commit, but tightly coupled navigation/styles/models must not be split into broken intermediate states. Stage explicit owned paths, exclude secrets/private profiles and unrelated user files, and preserve existing history. Feature-branch publication and PRs to the authorized repository follow [CONTRIBUTING.md](CONTRIBUTING.md); do not amend/rebase shared commits or push directly to `main`. Public contributors may fork and propose PRs; this does not authorize publishing private data or deploying the app.
