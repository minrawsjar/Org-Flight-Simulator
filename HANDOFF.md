# Handoff: Org Flight Simulator (Atlassian Codegeist 2026)

Status as of **2026-12-16 (Wed)**. The design is done and nothing has been built yet. The submission is due **Tue 2026-12-22, 12:00 PT** (2026-12-23 01:30 IST), and the 2026-12-18 gate is 2 days away.

- **Name: not final.** "Org Flight Simulator" is a working title. The favourite is **Wind Tunnel**: the design doc's pitch is already "a wind tunnel for plans", and no Marketplace app uses that name. **Glidepath** is the alternative. Ask the user before naming the app, the listing or the Rovo tag.
- **Full design doc:** https://claude.ai/artifact/PJJja2GvJTZgF6xhop972p (Claude Docs). This file condenses it. If the two disagree, the doc wins on product and this file wins on environment and status.

---

## 1. Mission

Build a Forge app that turns an org's own Jira, service desk, code review and team data into a **Monte Carlo simulation of how its teams actually deliver**. With it, a manager can test a decision before making it.

The app answers *"Will we hit the date, and what's the cheapest change that gets us there?"* with a probability, not a guess.

- **For:** EMs, program managers and heads of support who commit to dates, staffing and scope.
- **Hard to copy:** existing apps forecast from past throughput. This one simulates the mechanism (people, WIP, ramp-up, review queues, incidents, dependencies, scope growth). It is fitted to the org's history and checked by backtesting against past releases, so it can answer questions about named people and process, such as "move Priya from Mobile to Platform".
- **Entry:**
  - Category: *Apps for Software Teams*.
  - Bonus prizes: also submit to **Rovo agents**, **MCP** and **Teamwork Graph**. A project can win at most one grand prize and one bonus, so entering all three costs nothing.
  - Marketplace bonus: decide on Dec 20.

## 2. Current state

| Thing | State |
|---|---|
| Design doc | Done (10 sections, architecture diagram, build timeline, video script) |
| Forge dev site | **https://one-atlas-fieu.atlassian.net**, active until 2027-03-13. The user is signed in there. |
| Forge CLI login | Done by the user (`forge login`); the token is held by the CLI. Never ask for it or handle it. |
| Proof-of-life app | `precedent-demo` (app id `ari:cloud:ecosystem::app/4e074cee-fe6a-4ac1-bc87-a345e129dd2a`). It is a UI Kit issue panel plus a resolver calling `requestJira`, deployed to `development` and installed in Jira on the dev site. Throwaway; uninstall it once the real app exists. |
| Real app | **Not created.** No repo, no manifest, no code. |
| Seeded site data | Software projects PLAT, MOBL, MSD; service desks ITO, ENGS, ITS; others: CLSD, CX, DESIGN, EO, FAC, HAM, HR, INV, LEO, MC, MOB, MP, MPLAT, MS. JQL search returned nothing on the fresh site (indexing), but direct GETs like `PLAT-1` work. |

## 3. Environment gotchas (read before running anything)

1. **`forge` is two different tools on this Mac.** `~/.foundry/bin/forge` is Foundry (Ethereum), which the user needs for another project.
   - Install the Atlassian CLI **per project** and run it as **`npx forge ...`**.
   - **Never** `npm i -g @forge/cli`: it lands in `/opt/homebrew/bin` and shadows Foundry.
2. **Node is 22.21.1** (Homebrew `node@22`), so the CLI is pinned to **`@forge/cli@14.2.0`**. Versions 15 and later need Node `^22.23.4 || ^24.22.1 || >=26.12.1`.
   - Do not change the system Node.
   - If 14.2.0 rejects newer modules (`rovo:mcp`, `graph:connector`, `app.rovo`), run a newer Node **inside the project only**. One option, untested: `npm i -D node@24`, so `npx` puts its binary first on PATH.
   - The user may instead choose to `brew upgrade node@22`. Ask them; don't do it yourself.
3. **Interactive commands need a TTY**: `forge login`, `forge create`, `forge register`, `forge tunnel`. Open a terminal tab for the user, or ask them to run these.
   - Non-interactive forms that work:
     - `npx forge deploy -e development --non-interactive`
     - `npx forge install -e development -s one-atlas-fieu.atlassian.net -p Jira --confirm-scopes --non-interactive` (repeat with `-p Confluence`)
     - `npx forge lint`
4. **`$HOME` is itself a git repo** (branch `master`). Create the project in its own folder and `git init` there, so commits never land in the home repo.
5. **Git identity and attribution** follow the user's global `~/.claude/CLAUDE.md`.
   - Set `user.name`/`user.email` per repo.
   - No `Co-authored-by` trailers and no AI attribution anywhere.
6. macOS has no `timeout`. Run long commands in the background.
7. Devpost blocks scripted fetches (403). Read devpost pages in the built-in browser.
8. For outside services (web search, scraping), the user prefers **o11** tools first (see global CLAUDE.md).

## 4. Hackathon rules that shape the build

- It must be a **Forge app** that judges install themselves **via a share link**, onto **their own fresh test site**. Assume an empty site: see the sample-org plan in section 9.
- Submit a **YouTube demo under 5 minutes** and a Devpost write-up. Judging runs Jan 5 – Feb 3, 2027.
- Prizes per category are $15k / $8k / $5k. Bonuses are $1,500 each.
- Five criteria at 20% each:
  - **Technological Implementation:** explicitly penalises *shallow wrappers and hardcoded demo paths*.
  - **Design**
  - **Potential Impact**
  - **Innovation**
  - **Presentation**
- Everything must run on Forge, with nothing hosted outside, to stay eligible for **Runs on Atlassian**.

## 5. Product: seven surfaces, one model

A scenario saved in one surface shows up in all the others.

1. **Jira: Flight Deck** (`jira:globalPage`). Pick a target (fix version or epic) and see:
   - the delivery-date distribution
   - P(hit target date)
   - a **backtest accuracy badge**

   Sliders change staffing, scope, WIP limit and incident load. The new forecast draws beside the baseline.
2. **Jira: epic panel** (`jira:issuePanel`). Shows the epic's forecast, its riskiest items ranked by **critical-path share** across runs, and a link to open it in the Flight Deck.
3. **JSM: queue page** (`jiraServiceManagement:queuePage`). Shows SLA-breach forecasts for the next 4 weeks, at current staffing and with one more agent, plus the incident load the model expects to pull from each engineering team.
4. **Bitbucket: review stage.** PR wait-for-review, reviewer concentration and bounce-back rate feed the model's review stage. *Stretch:* a card on each PR saying whether its issue is on a release's critical path.
5. **Confluence: live macro + scenario briefs.** The macro always shows the current forecast. "Publish scenario" writes a brief page: baseline vs chosen plan, assumptions, chart, approver.
6. **Rovo: Flight Director agent + MCP.** Example questions: "Cheapest way to hit March 1?" and "What if we move one engineer from Mobile to Platform?". The agent runs simulations through our `action`s and answers with numbers and links. The **same actions are exposed over `rovo:mcp`** to Claude Code, Cursor and others.
7. **Teamwork Graph: goals at risk.** Forecasts roll up to the goals linked to each epic. Published forecasts are pushed into the graph via `graph:connector`, so Rovo search finds them.

## 6. How each product feeds the model

Each product supplies a part of the simulation that would be wrong without it. Remove one and the backtest gets worse.

| Product | Part of the model | Data read | Shows / writes | Forge pieces |
|---|---|---|---|---|
| Jira | Flight plan: work, stages, people, dependencies | Issues, status changelog, assignees, fix versions + due dates, "blocks" links, story points, sprints | Flight Deck, epic panel, JQL-searchable forecast entity property on epics ("confidence < 50%") | `jira:globalPage`, `jira:issuePanel`, issue event triggers, entity properties |
| JSM | Turbulence: unplanned work stealing capacity | Incidents and requests, SLA records, who worked them, linked eng issues | SLA-breach forecast, incident load per team | `jiraServiceManagement:queuePage`, `/rest/servicedeskapi` |
| Bitbucket | Taxi time: code review | PRs created/reviewed per person, open→merge time, reviewers | Review-bottleneck view; stretch PR card | TWG `atlassianUserPullRequests`; stretch: separate Bitbucket app with `avi:bitbucket:*` events |
| Teamwork Graph | Org chart + destination | Team membership, goals linked to work, people's PRs | Goals-at-risk roll-up; forecasts pushed into graph | `requestTeamworkGraph` curated queries, `graph:connector` |
| Confluence | Flight log: plans and decisions | Macro config (which target) | Live forecast macro; scenario brief pages | `macro`, Confluence REST (`write:page:confluence`) |
| Rovo | Co-pilot: plain language + optimizer | Nothing new; it calls our actions | Agent answers; same tools over MCP | `rovo:agent`, `action`, `rovo:mcp`, `rovo:skill` |

## 7. Simulation engine (the core: build it first, test it hardest)

**What it is:**
- A day-by-day **Monte Carlo discrete-event simulation**. It plays the remaining work forward **2,000 times** (500 for quick previews) and draws every delay from the team's own history.
- **No LLM in the loop.** Use a seeded PRNG so results are reproducible. This also avoids Forge LLM credits, which the hackathon doesn't provide.
- **Keep the engine a pure JS module with no Forge imports.** Then it can be unit-tested with plain `node` and reused by resolvers, async consumers and actions.

| Factor | Fitted from | How it's simulated | Scenario knob |
|---|---|---|---|
| Stage durations | Changelog: days in each status, per team × issue type | Each item draws its time per stage from matching past items | None (baseline) |
| Person capacity | Assignee history: concurrent WIP, items finished per week | A person works at most their usual WIP; the rest wait | Add / remove / move a person; WIP limit |
| New-hire ramp-up | Adjustable default curve | Starts at partial speed and reaches full over several weeks; costs mentor time | Hire N from a date |
| Code review | PRs: wait for review, reviewers, rework | Review stage with a limited reviewer pool; PRs can loop back | Spread reviews; add a reviewer; change required approvals |
| Interruptions | JSM incidents/requests by team | Poisson arrivals at each team's historical rate; each pulls a person off planned work | Incident volume ×N; add an on-call/support person |
| Dependencies | "blocks" links, cross-team handoff times | An item starts only when its blockers finish; a cross-team handoff adds a drawn delay | Remove / re-plan a dependency |
| Scope growth | Items added to epics after work began | New items arrive at the historical rate | Freeze scope; cut the lowest-priority items |

**Outputs:**
- P50 and P85 finish dates
- P(hit target)
- per-item critical-path share
- sensitivity: which knob moves the date most

**Backtest.** For each past release:
1. Rebuild the state as of an earlier date from the changelog.
2. Simulate forward.
3. Compare with what actually happened.

Show the score, e.g. "7 of 9 past releases landed inside the predicted range".

**Optimizer.** Search combinations of interventions, each with a cost (hire > move a person > cut scope). Simulate each candidate and return the **cheapest plan that reaches the requested confidence**, with the trade-off spelled out.

**Compute budget:**
- Quick previews (500 runs) run in a resolver, within **55 s**.
- Full runs, backtests and the optimizer run as **async events (≤900 s)**, with progress streamed to the page via **Forge Realtime**.
- History lives in **Forge SQL**. Fitted parameters are cached, so a preview never re-reads Jira.

**Minimum check to leave behind:** a `node`-runnable test that seeds a tiny org with known parameters and asserts:
- P50 lands within tolerance of the analytic or expected value
- adding a reviewer to a review-bound team moves P50 earlier
- the same seed gives the same output

## 8. Architecture

**One Forge app**, installed in **Jira (required) and Confluence (optional)** via `app.compatibility`.

```
Sources ──► Ingest ──► Model ──────────────────────────► Surfaces
Jira                   History store (Forge SQL)          Jira: Flight Deck page, epic panel, entity props
JSM                    Calibrate (fit params, cached)     JSM: queue page
Bitbucket (via TWG)    Simulation engine (pure JS)        Confluence: macro, brief pages
Teamwork Graph         Backtest + optimizer (async)       Rovo agent + actions
                                                          MCP tools (same actions)
                                                          Graph connector (publish forecasts)
```

- **Ingest:**
  - a backfill as async events: paginate Jira and JSM, query TWG
  - then issue event triggers for incremental updates
- **Suggested SQL tables** (keep it small):
  - `issues`
  - `transitions` (issue, from, to, at)
  - `assignments`
  - `links`
  - `prs`
  - `incidents`
  - `params` (fitted, per team)
  - `scenarios`
  - `runs` (results)

  Add an `org_source` column (`live` | `sample`) so sample data is clearly separate.
- **UI:**
  - Custom UI (React) is recommended for the Flight Deck, which needs a fan chart and sliders; Design is 20% of the score.
  - UI Kit is fine for the panels and the queue page.
  - Custom UI rules: same-origin static assets only; inline styles need `permissions.content.styles: ["unsafe-inline"]`.

## 9. Demo data plan

1. **Generate.** A local script produces one year of history for 3 teams. Bake in these effects so the model has to *find* them:
   - realistic stage times
   - a review queue
   - two incident spikes
   - cross-team dependencies
   - one late release
2. **Load into the dev site.** Use Jira's JSON importer, which can carry past timestamps and status history, into PLAT/MOBL/MSD and ITO/ENGS/ITS.
   - **Check first:** does the importer keep status history? If not, the demo also uses step 3.
3. **"Load sample organization" button** in the app. It writes the same history into the app's own tables, labelled as sample data. A judge on an empty site gets the full experience in one click; live mode reads their real Jira.
4. **Live proof on camera.** Edit a real issue (add a blocker, reassign) and show the forecast move. This proves there is no canned path.

## 10. Platform facts (verified Dec 13–14; recheck if something misbehaves)

**Multi-product apps**
- `app.compatibility` supports **only Jira + Confluence**.
- Bitbucket **cannot** join; PR data must come through Teamwork Graph. A Bitbucket install would be a separate app, and is a stretch goal only.

**Teamwork Graph** (Preview since 2026-10-15)
- Call it with `api.asUser().requestTeamworkGraph(query, variables)`.
- Curated queries:
  - `atlassianTeamMembers(teamAri)`
  - `atlassianUserInTeams`
  - `atlassianUserAssignedJiraWorkItems(userId)`
  - `jiraWorkItemGoals(id)`
  - `atlassianUserPullRequests(userId, roles, since)`
- Page size `first` ≤ 25. Raw Cypher is not available to new apps.
- Scopes look like `read:graph:team:atlassian`. **A missing scope returns empty results with no error**, so test each query against a known answer.
- Installing needs an **org admin**; put this in the judge instructions.
- Wrap every graph call with a Jira-only fallback.

**Graph connector**
- Module `graph:connector`.
- `graph.setObjects` takes ≤100 objects per call, from a fixed list of object types.
- Scope `write:object:jira`. Jira-only.

**`rovo:mcp`**
- ≤50 tools, one MCP module per app. Preview.
- **`app.rovo` metadata** (tag ≤8 chars, description ≤100 chars, keywords) is **mandatory for `rovo:mcp`/`rovo:skill` deployments from 2027-01-05**, the first day of judging. Include it from the first deploy.

**`action`**
- `actionVerb` is one of GET / CREATE / UPDATE / DELETE / TRIGGER.
- 55 s limit, so actions start async jobs and return or poll results.

**Other products**
- JSM: `/rest/servicedeskapi`.
- Bitbucket: `requestBitbucket` needs a `workspaceId`; events are `avi:bitbucket:created|fulfilled:pullrequest`.
- Confluence: `macro` module; writing pages needs `write:page:confluence`.

**Limits**
- Resolvers: 55 s.
- Async events and scheduled triggers: ≤900 s.
- Forge SQL: dev cap 128 MiB; a SELECT times out at 5 s, so precompute aggregate tables.
- Forge LLMs cost credits, so we don't use them.

## 11. Build plan (re-based to Dec 16; the design's Dec 13–14 foundations slipped)

| When | Work | Done when |
|---|---|---|
| Dec 16 (morning) | **Foundations:** new folder + `git init`, local CLI, `forge create` (user's TTY). Manifest with every module stubbed, including `app.rovo`. Deploy and install in Jira + Confluence. Run one TWG query against a known answer. Check the JSON importer keeps status history. Create the SQL schema. | `npx forge lint` clean; app visible in Jira, Confluence and Rovo on the dev site |
| Dec 16–17 | **Engine + backtest** (pure JS + test), **sample-org generator** | Section 7 check passes; the backtest catches the planted late release |
| Dec 17 | **Jira ingest** (backfill + triggers) + **Load sample organization** | Live dev-site data and sample data both produce forecasts |
| Dec 17–18 | **Flight Deck + epic panel**; **Rovo agent + actions** for one what-if and the optimizer | Sliders move the forecast; Rovo answers "cheapest way to hit <date>" |
| **Dec 18 EOD** | **GATE:** Jira + engine + Flight Deck + Rovo solid | If missed, cut in order: Bitbucket PR card → JSM queue page → Marketplace listing |
| Dec 19 | `rovo:mcp` tools, Confluence macro + "Publish scenario" briefs | Claude Code calls the MCP tool; a brief page is created |
| Dec 19–20 | JSM queue page + incident factor; TWG goals-at-risk + `graph:connector`; PR review factor via TWG | Each factor visibly changes the backtest |
| Dec 20 | Polish, judge install path (share link, admin steps, sample-org button), **Marketplace decision** | A fresh-site install works end to end |
| Dec 21–22 | Video (≤5 min) + Devpost write-up | **Submitted before Dec 22 12:00 PT** |

## 12. Demo video script (4:50)

| Time | On screen | Point |
|---|---|---|
| 0:00–0:20 | Jira release with a due date | "Will we make the date?" is answered by a guess today |
| 0:20–1:00 | Flight Deck: forecast curve, P(hit), backtest score | Our history played forward 2,000×, and how accurate it was on past releases |
| 1:00–1:50 | Sliders: hire 2, move 1 engineer, freeze scope, double incidents | Hiring helps less than you'd think (ramp-up); moving the right person helps more |
| 1:50–2:30 | Epic panel critical path; review bottleneck; JSM SLA forecast | Time goes to waiting for review and incidents, not coding |
| 2:30–3:20 | Rovo: "cheapest way to hit March 1?" → "Publish it" → Confluence brief with live macro | The agent runs the simulations and writes the decision down |
| 3:20–3:50 | Claude Code asks via MCP whether a new feature puts the release at risk | The same engine answers coding agents |
| 3:50–4:20 | Goals at risk via TWG; Rovo search finds the published forecast | Forecasts roll up to company goals |
| 4:20–4:50 | Architecture picture, who it's for, close | Built entirely on Forge, using every product |

## 13. Competition (Marketplace check, 2026-12-15)

Throughput-based Monte Carlo forecasting already exists. Examples:
- "Monte Carlo Simulations & Capacity Planning for Scrum/Kanban"
- "Monte Carlo simulations for Jira (Agile Charts Reports KPIs)"
- "ActionableAgile Analytics"
- "Bunlings: Sprint Forecast, Monte Carlo & Capacity Planning"
- "Task Flow Simulator"

The write-up and video must say plainly what they can't do:
- **mechanism-level what-ifs** (named people, reviewers, incidents, dependencies, ramp-up)
- the **optimizer**
- the **backtest score**
- **cross-product inputs** (JSM, PRs, goals)

Name check: no Marketplace app is called Wind Tunnel, Glidepath or Headwind. "Preflight" is used by two apps.

## 14. Open decisions (the user's, not yours)

- Final product name (see top).
- Team members, and who records the voice-over.
- Who creates the free Bitbucket workspace and connects it to the dev site, so PRs reach the graph.
- Node approach for CLI 15+: project-local Node vs `brew upgrade node@22`.
- Marketplace listing: yes or no, decided Dec 20.

## 15. Don'ts

- Don't enter or ask for passwords or API tokens. Sign-ins are the user's.
- Don't install `@forge/cli` globally, and don't change the system Node.
- Don't commit into `$HOME`'s repo. Don't add AI attribution or co-author trailers.
- No hardcoded demo paths: judges penalise them, and every number on screen must come from the engine.
- Don't trade depth for breadth. Hold the Dec 18 gate and cut in the stated order.
