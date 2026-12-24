# Development Notes — from v1 to v2

The whole system was designed, built, debugged and deployed from VS Code with **Claude Code** and the **n8n MCP server** (`n8n-mcp`). Claude reads node documentation, validates every change, deploys with small partial updates, reads failed runs and fixes them, without anyone building nodes by hand in the n8n editor. The original v1 notes, including the MCP setup steps, are in [`archive/v1/DEVELOPMENT.md`](archive/v1/DEVELOPMENT.md).

---

## How it grew

| Stage | What changed |
|---|---|
| **v1** (May 2026) | 19 nodes. Claude read a few PRs and wrote a Google Doc after a Slack approval click. Guides were thin and sometimes wrong. |
| **Pilot** (Nov 2026) | 82 nodes. Full-diff evidence, a fact-check of every section against its code, screenshots on a test store, drafts saved straight into the help centre. |
| **Guide Builder** (Dec 2026) | 111 nodes. Explore-before-writing, walk-through screenshots, large-feature writing in parts, update mode, cost logging, one-run lock. |
| **Feature Radar** | Finds shipped features every morning so nobody has to remember to ask for a guide. |
| **Draft first** (23 Dec 2026) | 105 nodes. The draft is saved before any screenshot is taken; pictures are kept on GitHub and added by a separate small workflow. Tested offline and on GitHub with sample pictures. |
| **First real run** (24 Dec 2026) | 107 nodes. It showed two checks that were too strict and a DeepSeek balance that ran out halfway. All three are fixed; see below. |

---

## Key decisions and why

### Read all the code, in parts
Early guides missed options because only part of the diff was sent. Now every PR is read in full, in parts of about 150 KB. One 450 KB part once overflowed the AI's 32K-token answer, so an answer that gets cut off is re-read as two halves. Findings from all PRs are merged before writing.

### Fact-check against only the linked code
Each guide section is checked against only the code it came from, so the check can't be "convinced" by other sections. A separate check asks what customer-facing things are missing. The reviewer notes keep only what a person must look at: at most 5 customer-facing omissions, newest PR wins on conflicts.

### Try the feature before writing about it
A checklist built from the PRs is followed on a test store by a GitHub runner (Playwright). What it saw, and what it couldn't reach, goes to the writer and the fact-check. Guides describe real labels and real defaults, not guesses from code. A failure here only skips exploring; it never stops the guide.

### Screenshots by walking through the feature
Instead of loading each screen cold, the runner uses the feature step by step in guide order and keeps the page between shots. It sets the feature up first (switches it on, creates test data) using the guide's own steps, and sends messages only to the test customer. Framing rules: no arrows, tight crops, list pages show menu + title + rows, personal data blurred.

### Very large features
Features with more than about 1.2 MB of code are written in parts from an outline, and parts that get cut off are continued. When the writer's input is still too big, the largest interface files are cut first, then finding details. Test snapshots, mocks and other-language files are never sent. Test files are left out above 600 KB.

### The guide first, the pictures after
Two very large guides were lost although they were completely written. They existed only inside an n8n run that was waiting for screenshots, and that run had grown to 51 and 68 MB. n8n has to load the whole run again to continue, and both runs crashed at that point, most likely because n8n ran out of memory. A crash like that sends no error alert either.

So the order changed: save the draft, tell Slack, end the big run, and only then add pictures through a small workflow that carries no code or guide data. GitHub keeps the pictures until they are confirmed in the draft, so a failed delivery can be repeated without taking them again. Replaying saved runs of real guides through the changed steps, with failures added on purpose, made it possible to test this without paying for new guides.

### Checks stop only what is unsafe
The first real run after "draft first" stopped twice on harmless things. The list of existing articles contained blank pages without an address, and the help centre builds a heading's link name in its own way when the heading has an apostrophe. Now the run stops after saving only when something is unsafe: the wrong article, another workspace, or an article that is already published. Any other difference is named in the Slack message, and the draft link still arrives.

The offline tests had missed both because the pretend help centre was too tidy. It now has blank pages and builds link names like the real one, so the old version fails those tests.

A failed run does not have to be paid for again. n8n can retry it from the failed step with the fixed workflow (`POST /executions/{id}/retry` with `loadWorkflow: true`). That is how the first guide was finished.

### Check the balance before spending
In that same run, writing the guide used up the last DeepSeek credit, and every screenshot step was refused. The runner treated that like any other AI error, kept trying for 15 minutes and reported "could not find the screen".

Reading Bitbucket is free, so the balance check sits between reading the code and the first AI call, when the size of the guide is already known. The estimate comes from the cost of earlier guides. In the runner, "no credit" is now its own kind of error that no retry loop can swallow.

### Never let a messy run die
Bad findings, an unreadable PR answer or a broken AI answer are retried (3 times for analysis and writing), cleaned up, or left out and named in the reviewer notes. The guide still arrives. Real failures go to **Error Alerts**, which also frees the run lock and resets the Radar feature so its Create link works again.

### Capabilities are customer-facing
For AI connectors and integrations, what an outside app is allowed to do matters to the store owner even without a screen. The analysis reports it per store area, the outline never drops it and the writer gives it its own section.

### One run at a time, safe links
A lock row in the settings table (120 minutes) stops two runs from clashing on the test store. Radar Create links carry a per-feature secret token, and a repeat click within 3 hours is ignored. The runner's results are accepted only with the run's one-time token.

### DeepSeek instead of Claude for the bulk work
v2 reads every line of code and makes many more AI calls than v1, which only read a short diff summary. Using DeepSeek V4 Pro for analysis and writing (and Flash for Radar decisions) keeps even a large guide at roughly $3–4. Every run's real token use and cost is logged to `guide_run_usage` and shown in Slack.

---

## How changes are made

1. Read the live workflow first (`n8n_get_workflow`); the files here are snapshots.
2. Change it with small `n8n_update_partial_workflow` operations and validate before saving.
3. Test with a real `/createguide` run, read the execution, fix, repeat.
4. Never publish, never turn a workflow on without a person saying so, never put a key in a node.

---

## Updating this repo

The JSON files are exported from n8n and cleaned before commit: hosts, workspace names, Slack team ID, credential IDs, data-table IDs, workflow IDs and webhook paths are replaced with `YOUR_…` placeholders, n8n metadata (owner, versions, saved data) is removed, and the result is scanned for keys, tokens, emails and private addresses. Do the same on every update.
