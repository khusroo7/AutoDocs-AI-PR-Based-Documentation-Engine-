# AutoDocs — PR-Based Documentation Engine (v2)

An n8n system that turns merged Bitbucket pull requests into finished, customer-friendly help-centre guides, with screenshots, and leaves them as **unpublished drafts** for a person to review.

It finds new features by itself every morning, asks in Slack whether a guide should be written, reads every line of code in the feature's PRs, tries the feature on a test store like a real customer would, writes the guide in plain language, fact-checks it against the code, takes the screenshots, and saves the draft in the help centre. Nothing is ever published automatically.

> Version 1 (a 19-node workflow that wrote a Google Doc with Claude) is kept in [`archive/v1/`](archive/v1/).

---

## How it works

```
6 am every day                                   or   /createguide <PR links> [note]  in Slack
Feature Radar reads PRs merged to master                         │
  → groups them into features (by branch name)                   │
  → DeepSeek Flash decides: new guide / update / no guide        │
  → one Slack summary with Create / Skip links                   │
            │ Create                                             │
            └──────────────────────────────┬─────────────────────┘
                                           ▼
                                   Guide Builder (107 nodes)
  1. Fetch every PR in full: diff, changed files, commits (up to 40 PRs),
     then stop here if the DeepSeek balance is too low for a guide of this size
  2. Analyse each PR with DeepSeek, in ~150 KB parts, then merge all findings
  3. Explore: a feature checklist is tried on the test store by a GitHub runner
  4. Write the guide in house style (large features are written in parts from an outline)
  5. Fact-check every section against only its own code, plus one "what's missing" check
  6. Save an unpublished draft in the help centre straight away, with short reviewer notes at the end
  7. Slack: draft link, cost, time, anything that needs a human look
  8. Pictures after that: the runner walks through the feature and captures each step;
     Add pictures puts them in the draft and Slack says "Pictures finished"
                                           │
       any failure → Error Alerts → Slack        silent crash → Watch a run → Slack
```

### What makes the guides good

- **Customer language only.** No code, field names or technical words, not even in the reviewer notes.
- **Every section says why it is useful**, with a short "Example:" line from a real store situation.
- **Growth features** (marketing, loyalty, campaigns) get ideas to try and results to expect. **Operational features** get task-first steps.
- **What connected apps can do is always covered.** For integrations and AI connectors, the guide lists what an outside app is allowed to do, even when there is no screen for it.
- **Update mode** (`update: <article-slug>`) rewrites only the sections that changed. It keeps the published pictures and adds a "When to use it" line for each new option.
- **The guide is safe before any screenshot is taken.** Every picture starts as a "Screenshot needed" note in the saved draft. If the screenshots fail, you still have the guide.
- **No half-paid guides.** Before the first paid step, the DeepSeek balance is compared with an estimate for this guide. If it is too low, nothing is spent and Slack says how much is needed.
- **Problems in the data never stop a run.** A PR that can't be read, or an AI answer that comes back broken, is retried or left out and named in the reviewer notes. The guide still arrives.

---

## What's in this repo

| File | Workflow | What it does |
|---|---|---|
| [`workflows/guide-builder-createguide.json`](workflows/guide-builder-createguide.json) | **Guide Builder** — /createguide → Help Centre Draft | The main pipeline (steps 1–8 above). |
| [`workflows/guide-builder-add-pictures.json`](workflows/guide-builder-add-pictures.json) | **Guide Builder — Add pictures** | Called by the screenshot runner. Uploads each picture, swaps only the "Screenshot needed" notes in the draft, reads the draft again to confirm it, and posts "Pictures finished". Other edits stay as they are, and published articles are never touched. |
| [`workflows/guide-builder-watch-run.json`](workflows/guide-builder-watch-run.json) | **Guide Builder — Watch a run** | Started with every guide. Checks its progress every 30 minutes and tells Slack when a run died without an error or the pictures never came. |
| [`workflows/guide-builder-error-alerts.json`](workflows/guide-builder-error-alerts.json) | **Guide Builder — Error Alerts** | Error workflow: posts the failed step to Slack (or "Guide not started" when the DeepSeek balance is too low, and says so when an empty balance is the likely cause of another failure), frees the run lock and sets the Radar feature back to `ready`. |
| [`workflows/feature-radar-daily.json`](workflows/feature-radar-daily.json) | **Feature Radar — Daily 6 am** | Finds shipped features and posts the morning summary. |
| [`workflows/feature-radar-slack-links.json`](workflows/feature-radar-slack-links.json) | **Feature Radar — Slack links** | Handles the Create / Skip links. Each link carries its own secret token. A second click within 3 hours does not start a second guide. |
| [`workflows/guide-draft-helper.json`](workflows/guide-draft-helper.json) | **Guide Draft Helper** (optional) | A small protected webhook that lists drafts, shows a draft's numbered blocks and adds a picture after a chosen block. It refuses published articles. |

The **test-store runner** (explore + screenshots) lives in a separate private repository. It is a Python + Playwright job on GitHub Actions, started by the Guide Builder with a `repository_dispatch` event. Each run gets a one-time token, which it must send back with its results. See [Screenshot runner](#screenshot-runner) below.

---

## Setup

### 1. Accounts and credentials

Create these credentials in n8n. The workflows refer to them by name, so after importing, open each node that shows a credential warning and pick yours.

| Credential name in the files | Type | Used for |
|---|---|---|
| `Bitbucket OAuth2` | OAuth2 API | Reading PRs, diffs and commits (`repository` read scope) |
| `Deep Seek Key (Header Auth)` | Header Auth (`Authorization: Bearer …`) | All AI calls (DeepSeek V4 Pro for analysis/writing, Flash for Radar) and reading the DeepSeek balance |
| `Hyperzod Guide Editor Pilot` | Header Auth | The help-centre (Payload CMS) API: saving drafts, uploading pictures |
| `GitHub - guide shots dispatch` | Header Auth (`Authorization: Bearer <fine-grained token>`) | Starting the runner and checking it really started (Actions read + Contents read/write on the runner repo only) |

No key or token is stored inside the workflow files. All of them live in n8n credentials or in the settings data table.

### 2. Data tables

Create these n8n data tables (all columns are text unless marked):

| Table | Columns | Purpose |
|---|---|---|
| `guide_pilot_settings` | `key`, `value` | Settings rows: `slack_webhook_url`, `run_lock` (one run at a time, 120 min), `draft_helper_token` (only for the helper), plus the test-store login used by the runner |
| `guide_runs` | `execution_id`, `started_at`, `updated_at`, `stage`, `title`, `article_id`, `token`, `slots`, `guide_text`, `reviewer_notes` | One row per guide: how far it got, its draft, where each picture goes, and the written text until the draft is saved |
| `guide_setup_memory` | `key`, `value` | One row `memory`: what the runner already set up on the test store. Clear it if the test store is reset |
| `guide_run_usage` | `run_at`, `guide`, `kind`, `execution_id`, `details`, `writing_tokens` (number), `screenshot_tokens` (number), `est_cost_usd` (number), `setup_minutes`, `screenshot_run_minutes`, `total_minutes` (numbers) | Cost and time of every run |
| `panel_map` | `panel`, `path`, `menu_path`, `opens`, `contents`, `map_version` | Map of the admin, merchant, theme and Autozod screens. The newest `map_version` per panel is used |
| `feature_radar_features` | `feature_id`, `name`, `about`, `status`, `decision`, `article`, `pr_urls`, `repos`, `branch_groups`, `first_seen`, `last_change`, `notified_on`, `wait_until`, `waiting_for`, `action_token`, `guide_started_at` | Every feature the Radar follows |
| `feature_radar_catalog` | `slug`, `title`, `location`, `about`, `sections` | The existing help-centre articles, so the Radar can say "update" instead of "new" |
| `feature_radar_state` | `key`, `value` | When the Radar last ran |

### 3. Replace the placeholders

Search each file for `YOUR_` and replace:

| Placeholder | What to put |
|---|---|
| `YOUR_N8N_HOST` | Your n8n host, e.g. `yourname.app.n8n.cloud` |
| `YOUR_BITBUCKET_WORKSPACE` | Your Bitbucket workspace slug |
| `YOUR_SLACK_TEAM_ID` | Your Slack team ID (only requests from this team are accepted) |
| `YOUR_HELP_CENTRE_HOST` | Your help-centre host. The code saves drafts to help-centre **workspace 39**; change that number to your own workspace ID |
| `YOUR_GITHUB_OWNER/YOUR_SHOTS_REPO` | The GitHub repository that runs the screenshot job |
| `YOUR_TABLE_…` | The ID of the matching data table from step 2 |
| `YOUR_WORKFLOW_ID_…` | The ID n8n gives each workflow after import (the Error Alerts ID goes in the other workflows' settings; the Watch a run ID goes in the Guide Builder's `Watch this run` node) |
| `guide-pictures-YOUR_SECRET` | A private webhook path of your own, the same in Add pictures and in the Guide Builder's `Shots: start GitHub run` node. Keep the `guide-pictures-` start |
| `YOUR_CREDENTIAL_ID` | Leave it. Selecting the credential in the node fills it in |

Prompts and screen names in the Code nodes are written for the Hyperzod product (store areas, panels, repo names). For another product, edit those texts.

### 4. Slack

- Slash command `/createguide` → Request URL `https://YOUR_N8N_HOST/webhook/slack-createguide`, method POST.
- Put a Slack incoming-webhook address for your guides channel in `guide_pilot_settings` (key `slack_webhook_url`).

### 5. Import and turn on

1. Import the seven JSON files (**Workflows → Import from file**).
2. Set **Guide Builder — Error Alerts** as the error workflow of the Guide Builder, Add pictures, Watch a run and both Radar workflows.
3. Run one `/createguide` with a single small PR as a test, then turn the workflows on.

---

## Usage

```
/createguide https://bitbucket.org/YOUR_BITBUCKET_WORKSPACE/repo-a/pull-requests/45
             https://bitbucket.org/YOUR_BITBUCKET_WORKSPACE/repo-b/pull-requests/67
             Note: the feature is called Automations in the admin panel. Cover triggers, actions and retries.
```

- Up to **40 PR links**. Any other text is passed to the writer as a note.
- `update: <article-slug>` updates an existing guide instead of writing a new one.
- You get a private "started" reply at once and private progress notes after the first steps. The finished summary with the draft link goes to the guides channel.
- Only one guide runs at a time. A second request while one is running is told to wait.

---

## Cost and time

Real runs (DeepSeek prices per 1M tokens: V4 Pro $1.32 input / $0.132 cached / $3.96 output; Flash $0.44 / $0.044 / $1.32):

| Guide | Size | Cost | Time |
|---|---|---|---|
| Task Cancellation (small) | 1 PR | $0.39 | — |
| OAuth Apps (medium) | 2.55 MB of code | $2.86 | 28 min |
| North (update of a large guide) | — | $4.14 | — |

A large new feature (30 to 40 PRs) is estimated at $3–5; that is an estimate, not a measured run.

The test-store explore step adds about **$0.55 and ~25 minutes**. The Radar costs a few cents a day. GitHub Actions minutes for the runner are on top. Every run's cost is written to `guide_run_usage` and shown in the Slack summary.

A guide starts only when the balance covers its estimate: $0.90 plus $3 per MB of code, at least $1 and at most $5. This is an estimate, so a very large guide can still cost more. If DeepSeek does not answer the balance question, the guide goes ahead.

---

## Screenshot runner

A separate GitHub repository runs the test-store work, so n8n never has to run a browser:

- **explore**: follows a checklist built from the PRs and reports what is on screen, what worked and what could not be tried. The writer and the fact-check use these notes.
- **shots**: walks through the feature step by step in guide order (fills forms, presses the feature's own buttons, sends messages only to the test customer) and captures tight screenshots: no arrows, no blank space, personal data blurred.
- Screens it visits that are not in `panel_map` are sent back and added to the map.
- Every picture is saved the moment it is accepted and kept on GitHub for up to 7 days. Sending them is a separate job: it keeps trying for about 8 minutes, and if n8n was down longer, re-running only that job sends the same pictures again, free. GitHub deletes its copy once every picture is confirmed in the draft.
- If the DeepSeek credit runs out, it stops at once, keeps the pictures already taken and says so in Slack. After a top-up, "Re-run all jobs" on GitHub takes the pictures again for the same draft, without paying for the guide again.
- It first switches the feature on and creates any test data the guide needs, using the guide's own steps. Nothing is hard-coded per feature.

It needs these GitHub secrets: the test-store login and address, and a DeepSeek key. None of them are in this repo.

---

## Safety rules built in

- Drafts only. Nothing is ever published by the system.
- One run at a time (lock in `guide_pilot_settings`, freed when the pictures are finished, or by Error Alerts or Watch a run).
- Slack requests are accepted only from your own Slack team. Radar links carry a per-feature secret token. The runner's results are accepted only with that run's one-time token.
- Test code, snapshots, mocks and other-language files are never sent to the AI.

See [DEVELOPMENT.md](DEVELOPMENT.md) for how it was built and the problems solved along the way.
