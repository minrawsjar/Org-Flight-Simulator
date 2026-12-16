# Architecture

This is the build-level architecture for the app described in [HANDOFF.md](HANDOFF.md) and the design doc. HANDOFF.md says *what* and *why*. This file says *how*: files, data contracts, algorithms, storage, jobs, modules and scopes.

The name is still a working title (Wind Tunnel or Glidepath). Code, module keys and tables use neutral names (`flight-deck`, `sim`), so renaming touches only display strings.

---

## 0. Rules the whole design follows

1. **One engine, many doors.** Every surface (Flight Deck, panels, macro, Rovo, MCP) calls the same `service` functions. No surface computes a number itself.
2. **The engine is pure.** `src/engine/` and `src/calibrate/` import nothing from Forge. They take plain JSON and return plain JSON. `node --test` runs them on a laptop.
3. **Same inputs, same output.** A seeded PRNG with common random numbers (section 4.6). The seed comes from the data version and the target, never from `Math.random()` or the clock.
4. **No canned paths.** The sample org is *history*, not results. Every number on screen comes out of `calibrate → simulate` on whatever history is loaded, live or sample.
5. **Each product removes a known error.** Each factor can be turned off (ablation). The backtest shows the score getting worse without it (section 6).

---

## 1. System at a glance

```
             ┌──────────────── INGEST (async events + triggers) ────────────────┐
 Jira ───────┤ jira.js   issues, changelog → transitions/assignments, links,    │
 JSM  ───────┤ jsm.js    requests/incidents, SLA, workers                        │
 TWG  ───────┤ twg.js    teams + members, goals per epic, (PRs, see §9.4)        │
 Bitbucket ──┤ prs.js    PRs: created, first review, merged, reviewers, rework   │
 Sample ─────┤ sample/generate.js  same row shapes, org_source='sample'          │
             └───────────────────────────────┬──────────────────────────────────┘
                                             ▼
                               Forge SQL  (history tables, §8)
                                             │  loadHistory / loadState
                                             ▼
                  calibrate(history, asOf) ──► Params   (cached in `params`)
                                             │
     Scenario (interventions) ──► simulate(params, state, scenario, {runs, seed})
                                             │
                                             ▼
                                         Forecast  (cached in `runs`)
                                             │
             ┌──────────────────────── SERVICE (src/service.js) ─────────────────┐
             │ forecast · preview · startRun · getRun · optimize · backtest ·    │
             │ slaForecast · goalsAtRisk · scenarios · publish · loadSampleOrg   │
             └──┬────────────┬─────────────┬───────────┬───────────┬────────────┘
                ▼            ▼             ▼           ▼           ▼
          Custom UI      UI Kit         Rovo agent   rovo:mcp   Writers
          Flight Deck    epic panel     + actions    (same      entity property,
          (React)        JSM queue page              actions)   Confluence page,
                         Confluence macro                       graph:connector
```

Heavy work (full runs, backtest, optimizer, backfill) runs on an `@forge/events` queue. Progress goes out over `@forge/realtime` and into the `runs` row, so pages can subscribe and agents can poll.

---

## 2. Repository layout

One Forge app at the repo root. There are few files: split a file only when it has a second reason to change.

```
manifest.yml
package.json                 # @forge/cli pinned 14.2.0 as devDependency; run as `npx forge`
src/
  engine/                    # PURE. no Forge imports
    rng.js                   # seeded PRNG + stream splitting (§4.6)
    simulate.js              # day-by-day discrete-event Monte Carlo (§4)
    queue.js                 # JSM service-queue simulation for SLA forecasts (§4.9)
    summarize.js             # percentiles, P(hit), histogram, critical path, time breakdown
    optimize.js              # plan search over interventions (§7)
    scenario.js              # intervention types, validation, text DSL parser (§3.4)
    engine.test.js           # the required check, plus regressions
  calibrate/                 # PURE
    fit.js                   # History + asOf → Params (§5)
    state.js                 # History + target + asOf → State (remaining work)
    backtest.js              # past releases → scores, ablations (§6)
    calibrate.test.js
  sample/
    generate.js              # PURE, seeded. one year, 3 teams, planted effects (§9.5)
  store.js                   # the ONLY file importing @forge/sql. schema migrations + queries
  ingest/
    jira.js  jsm.js  twg.js  prs.js
  service.js                 # every operation any surface or agent can call (§10)
  jobs.js                    # queue push, consumer dispatch, realtime progress
  writers.js                 # entity property, Confluence brief page, graph:connector objects
  index.js                   # Forge handlers: resolver, actions, consumers, triggers (thin)
  frontend/                  # UI Kit (@forge/react)
    epic-panel.jsx  queue-page.jsx  macro.jsx  macro-config.jsx
  rovo/
    prompt.md                # Flight Director agent instructions
static/
  flight-deck/               # Custom UI: React + Vite → static/flight-deck/build
    src/App.jsx  src/Chart.jsx  src/Knobs.jsx  ...
scripts/
  gen-sample.js              # node CLI: writes sample history JSON (and Jira-import JSON if §9.5 step 2 holds)
```

`index.js` holds no logic. Each handler unpacks its payload and calls `service`. So a Rovo action, an MCP tool and a Flight Deck button reach the same code.

---

## 3. Data contracts (the seams)

These five shapes are the whole interface between layers. They're defined once with JSDoc in `src/engine/scenario.js`, and a test fixture for each one lives in `engine.test.js`.

### 3.1 History: what ingest writes and calibrate reads

Row arrays that mirror the SQL tables in section 8. Times are ISO strings in SQL and epoch-ms in memory.

```js
History = {
  teams:       [{ id, name }],
  members:     [{ teamId, personId, name, from, to }],          // to=null → current
  issues:      [{ id, key, project, teamId, type, priority, points,
                  createdAt, resolvedAt, epicId, fixVersions: [id] }],
  transitions: [{ issueId, from, to, at }],                     // status names
  assignments: [{ issueId, personId, from, to }],               // from changelog
  links:       [{ blockerId, blockedId }],                      // "blocks" only
  prs:         [{ id, issueKey, authorId, createdAt, firstReviewAt, mergedAt,
                  reviewers: [personId], reworkCount }],
  incidents:   [{ id, deskId, teamId, workerId, createdAt, resolvedAt,
                  slaTargetH, slaBreached, linkedIssueId }],
  targets:     [{ id, kind: 'version'|'epic'|'goal', name, dueDate,
                  releasedAt, issueIds? }]
}
```

### 3.2 Params: fitted, per org, as of a date

```js
Params = {
  asOf, dataVersion,
  stageMap: { [statusName]: 'backlog'|'dev'|'review'|'test'|'done' },
  stages:   { [teamId]: { [type|'*']: { dev: [days], test: [days] } } },  // empirical samples, ≤200 each
  people:   { [personId]: { teamId, wip } },                 // usual concurrent items, ≥1
  review:   { [teamId]: { reviewers: { [personId]: slots },
                          service: [days], reworkP, rework: [days], approvals } },
  incidents:{ [teamId]: { perDay, effort: [personDays], workers: { [personId]: weight } } },
  handoff:  [days],                                          // cross-team blocker → start
  scope:    { [teamId]: { perOpenItemPerDay, types: { [type]: weight } } },
  ramp:     { start: 0.3, days: 40, mentorLoad: 0.2 },      // default knob, not fitted
  focusCap: 1.5,                                             // max speed-up from lower WIP (§4.3)
  ablate:   []                                               // factor names switched off (§6)
}
```

### 3.3 State: the remaining work for one target at `asOf`

```js
State = {
  asOf, target: { id, kind, name, dueDate },
  items: [{ id, key, teamId, type, priority, points,
            stage: 'backlog'|'dev'|'review'|'test',
            elapsed,                   // workdays already spent in current stage
            assignee,                  // personId | null
            blockers: [itemId|externalId] }],
  external: { [issueId]: { teamId, stage, elapsed } }   // blockers outside the target
}
```

A target's item set: a version is its issues; an epic is its children; a goal is the union of its epics' children (via TWG `jiraWorkItemGoals`). The engine never knows which kind it got.

### 3.4 Scenario: a list of interventions

```js
Intervention =
  | { kind: 'hire',          teamId, count, from }        // ramp-up + mentor load
  | { kind: 'move',          personId, toTeamId, from }
  | { kind: 'remove',        personId, from }
  | { kind: 'wipLimit',      teamId, limit }
  | { kind: 'addReviewer',   teamId, personId }           // person joins team's review pool
  | { kind: 'spreadReviews', teamId }                     // reviews assigned least-loaded, not by history weight
  | { kind: 'approvals',     teamId, count }
  | { kind: 'incidentScale', teamId|null, factor }
  | { kind: 'onCall',        teamId, personId|null }      // one person absorbs incidents; null = new hire
  | { kind: 'dropDependency',blockerId, blockedId }
  | { kind: 'freezeScope' }
  | { kind: 'cutScope',      itemIds }                    // optimizer picks lowest-priority
  | { kind: 'addItems',      teamId, type, count, blocks? } // "does this feature put the release at risk?"
Scenario = { id?, name?, targetId, interventions: [Intervention] }
```

`scenario.js` also parses a one-line text form for Rovo and MCP inputs, which are flat strings:
`hire 2 PLAT from 2027-01-11; move Priya to PLAT; incidents x2 MOBL; freeze scope`.
People and teams are matched against `members` case-insensitively. An unknown name returns an error that lists the valid ones, so the agent can retry.

### 3.5 Forecast

```js
Forecast = {
  targetId, scenarioHash, dataVersion, seed, runs, asOf,
  finish: { p10, p50, p85, p90 },          // ISO dates
  pHit,                                    // share of runs done by target.dueDate
  unfinished,                              // share of runs past horizon (§4.2)
  histogram: [{ date, n }],                // weekly bins, feeds the fan/CDF chart
  critical: [{ itemId, key, share }],      // top 20 by critical-path share
  timeOnCriticalPath: { dev, waitCapacity, waitBlocker, waitReview, review, rework, incidents, test },
  teamLoad: { [teamId]: { incidentPersonDays, utilization } }
}
```

---

## 4. Simulation engine (`src/engine/simulate.js`)

### 4.1 Time

Time is counted in **working days** (Mon–Fri) from `asOf`. Day `d` maps to a date with `addWorkdays(asOf, d)`. Holidays are skipped *(ponytail: no holiday calendar; add one per team if backtests miss around Dec/Jan)*.

### 4.2 One run

```
init: people (with WIP slots, speed=1), reviewer pools, items (with residual durations, §4.4)
apply scenario: modify people/pools/items/rates; schedule dated interventions as events
for d = 0 .. horizon:                        # horizon = max(2 × due-in-days, 260)
  fire dated events (hire starts, move, remove)
  arrivals: scope items (Poisson), incidents (Poisson → person.incidentDebt += effort draw)
  for each person:
    cap = ramp(person,d) × (1 − mentorLoad(person,d))
    cap -= min(cap, incidentDebt); incidentDebt -= that
    rate = cap × min(focusCap, usualWip / max(1, active))   # §4.3
    each active item: remaining -= rate
  review pools: each free reviewer slot takes the oldest PR; a PR needs `approvals` slots
  stage completions:
    dev → review (enqueue)            review → done | rework(p) → dev with rework draw
    dev/review → test (if team has a test stage) → done
  starts: ready = backlog items with all blockers done (+ handoff delay if cross-team),
          in priority order → assignee's free slot, or the least-loaded team member's slot
  stop when every item is done
record: finish day, per-item start/finish/cause, time buckets on the critical chain
```

A run with work left at the horizon counts as unfinished. It still counts for P(hit) (as a miss) and is shown as "> horizon".

### 4.3 Why capacity and history don't double-count

Historic time-in-status already includes working at the person's *usual* WIP. So a person at their usual WIP moves each item at rate 1 (the historic pace). Items beyond usual WIP wait, and that queue is the only new delay the model adds. A WIP limit below usual raises the per-item rate (focus), capped at `focusCap` *(ponytail: linear focus model; replace with a fitted context-switch curve if WIP-limit backtests disagree)*.

### 4.4 Durations

- **Stage time:** bootstrap a draw from `stages[team][type][stage]`. If a bucket has fewer than 8 samples, fall back to `team['*']`, then to the global pool.
- **Items already in progress:** the residual life is a draw from samples greater than `elapsed`, minus `elapsed`. If no sample is that long, use `elapsed × 0.5`.
- **Review:** the queue wait is *emergent* (reviewer slots × FIFO). Only the service time and rework time are drawn. This is what lets "add a reviewer" move the date.

### 4.5 Factors and their switches

| Factor | State in the run | Off (ablation) means |
|---|---|---|
| capacity | per-person WIP slots | unlimited slots |
| ramp | `ramp(person,d)` and mentor load | new hires at full speed |
| review | reviewer pools with slots | review = drawn service time, no queue |
| incidents | Poisson arrivals → `incidentDebt` | rate 0 |
| dependencies | blockers + handoff draws | blockers ignored |
| scope | Poisson new items ∝ open items | rate 0 |

Scope growth is `perOpenItemPerDay × openItems`, so it dies out as work finishes *(ponytail: proportional decay; fit a time-since-start curve if backtests under-predict late scope)*.

### 4.6 Randomness: seeded and common across scenarios

- `rng.js` uses splitmix32 to derive stream seeds and mulberry32 to generate.
- `seed = hash(dataVersion, targetId)` unless one is given.
- Each run `r` gets **independent named streams**: `stream(seed, r, 'item:'+id)` for that item's durations, `stream(seed, r, 'inc:'+team)`, `stream(seed, r, 'scope:'+team)`.
- So in run `r`, item X draws the *same* durations in the baseline and in every scenario. A scenario's difference from the baseline is its mechanism, not sampling noise.

This common-random-numbers design is what makes the slider diffs, sensitivity, the optimizer's comparisons and the test "adding a reviewer moves P50 earlier" stable at 300–500 runs.

### 4.7 Critical path share

When an item starts, it records its `cause`:
- the blocker that finished last, if it waited on a blocker;
- else the item that freed its slot, if it waited for capacity or a reviewer;
- else nothing.

At the end of a run, walk `cause` back from the last item to finish. Every item on that chain gets +1. Share = count / runs. Each item's time buckets along that chain feed `timeOnCriticalPath`: *where the date actually went*.

### 4.8 Sensitivity

Run the baseline plus one unit change per knob, all with common random numbers at 300 runs:
- +1 person per team
- +1 reviewer per team
- incidents ×0.5
- freeze scope
- the top critical dependency dropped

Rank them by ΔP50. This runs inside a full run and costs about 6 × 300 extra runs.

### 4.9 SLA queue simulation (`queue.js`)

This is a separate small simulation per service desk:
- arrivals: Poisson by weekday-hour rate from history
- handling time: drawn from history
- `agents` servers
- breach: resolution time > `slaTargetH`

It reports P(breach) per week for the next 4 weeks at current staffing and at +1 agent. It shares `rng.js` and `summarize.js`.

### 4.10 Performance budget

- Target: **500 runs × 300 items in < 5 s** and **2,000 runs in < 20 s** on a laptop.
- `engine.test.js` prints the timing.
- Use typed arrays for per-item state; no per-day object allocation.
- If the Forge runtime is slower, raise `app.runtime.memoryMB`. It exists in the schema, and Lambda CPU scales with memory.

---

## 5. Calibration (`src/calibrate/fit.js`)

`fit(history, asOf)` uses **only events before `asOf`**. That is the leakage guard the backtest depends on.

| Param | Rule |
|---|---|
| `stageMap` | Jira status category, then name regex: `/review\|pr\b\|code review/i`→review, `/test\|qa\|verif/i`→test, other in-progress→dev, done-category→done, to-do-category→backlog. Override in `settings`. |
| `stages` | Per issue, days spent in each stage (summed over re-entries), bucketed by team × type. Keep the latest 200 per bucket. |
| `people.wip` | Median number of items the person held in `dev` at once over the last 90 days, sampled daily. Minimum 1. |
| `review.reviewers` | From PRs: the team's reviewers in the last 90 days. Slots = median concurrent open reviews. No PR data → all team members, 1 slot each, and `service` taken from Jira review-stage time. |
| `review.service`, `reworkP` | `mergedAt − firstReviewAt`; `reworkCount > 0` share. Fallback: Jira review→dev transitions. |
| `incidents` | Per team: incidents per workday, last 90 days. `effort` = `min(resolved − created, 1 workday) × touch factor 0.5` *(ponytail: no worklogs; use worklogs if a site has them)*. `workers` = share of incidents each person handled. |
| `handoff` | Days from a cross-team blocker's done to the blocked item's dev start. |
| `scope` | Items added to a target after its first item started, divided by open item-days. |

Team assignment:
- An issue's team comes from TWG membership of its assignee at that time.
- Fallback: team = Jira project.
- An incident's team: its linked engineering issue's team, then the worker's team.

---

## 6. Backtest (`src/calibrate/backtest.js`)

For each target with `kind=version`, a `releasedAt` and at least 5 issues:

1. `start` = the first dev transition among its issues. `asOf = start + 0.5 × (releasedAt − start)`.
2. `params = fit(history, asOf)` and `state = buildState(history, target, asOf)`. Only issues created by `asOf` count; later additions are scope growth the model must predict.
3. `simulate` 1,000 runs. Record `inside = p10 ≤ releasedAt ≤ p90` and `err = p50 − releasedAt` in workdays.

Outputs:
- **Score:** "7 of 9 releases landed inside the 80% range", plus the median |err|.
- **Ablation table:** rerun with each factor in `ablate` and compare scores. This is the evidence for "every product feeds the model": e.g. without JSM incidents the score drops to 4 of 9.

The result is cached in `runs` with `kind='backtest'` and is invalidated when `dataVersion` changes. The Flight Deck badge reads the cache.

---

## 7. Optimizer (`src/engine/optimize.js`)

Input: target, `dueDate`, `confidence` (e.g. 0.8), and optional allowed kinds and budget.

1. **Catalogue** of candidate interventions, generated from the model:
   - `cutScope` of the lowest-priority 10% / 20% of points
   - `freezeScope`
   - `dropDependency` for the top 3 critical cross-team links
   - `spreadReviews`
   - `addReviewer`: one person from another team per review-bound team
   - `move`: people from teams with the lowest critical share into the team with the highest
   - `onCall`
   - `hire` 1–2 per team
2. **Costs:** defaults in `settings`, editable. cut 10% = 1, freeze = 2, spread = 1, drop dep = 2, addReviewer = 2, move = 3, onCall = 4, hire = 8 per person.
3. **Search:**
   - Evaluate every single intervention at 300 runs with common random numbers.
   - Beam search (width 4, depth 3) over combinations, skipping any plan that costs at least as much as the cheapest feasible plan found so far.
4. **Confirm** the 3 cheapest feasible plans at 2,000 runs. Return the cheapest that still meets the confidence, with its P(hit), ΔP50 and the runner-up.
5. **Explanation:** template text built from the numbers ("Moving Priya to Platform: 82% vs 47% today; hiring would take 2 people because of ramp-up"). No LLM.

Budget: about 200 evaluations × 300 runs fits in one 900 s async event. Progress is published after each evaluation.

---

## 8. Storage (Forge SQL, `src/store.js`)

`store.js` is the only file that touches SQL:
- `migrationRunner` with numbered, idempotent migrations
- runs once per warm container, via `ensureSchema()`

Every history table carries `org_source` (`'live' | 'sample'`). The active source is a row in `settings`.

```sql
CREATE TABLE IF NOT EXISTS teams       (org_source VARCHAR(8), id VARCHAR(64), name VARCHAR(255), PRIMARY KEY (org_source, id));
CREATE TABLE IF NOT EXISTS members     (org_source VARCHAR(8), team_id VARCHAR(64), person_id VARCHAR(128), name VARCHAR(255),
                                        from_at DATETIME, to_at DATETIME NULL, PRIMARY KEY (org_source, team_id, person_id, from_at));
CREATE TABLE IF NOT EXISTS issues      (org_source VARCHAR(8), id VARCHAR(32), issue_key VARCHAR(32), project VARCHAR(32),
                                        team_id VARCHAR(64), type VARCHAR(64), priority INT, points DOUBLE,
                                        created_at DATETIME, resolved_at DATETIME NULL, epic_id VARCHAR(32) NULL,
                                        fix_versions JSON, status VARCHAR(128), assignee VARCHAR(128) NULL,
                                        PRIMARY KEY (org_source, id), KEY (org_source, epic_id));
CREATE TABLE IF NOT EXISTS transitions (org_source VARCHAR(8), issue_id VARCHAR(32), from_status VARCHAR(128), to_status VARCHAR(128),
                                        at DATETIME, PRIMARY KEY (org_source, issue_id, at, to_status));
CREATE TABLE IF NOT EXISTS assignments (org_source VARCHAR(8), issue_id VARCHAR(32), person_id VARCHAR(128), from_at DATETIME,
                                        to_at DATETIME NULL, PRIMARY KEY (org_source, issue_id, from_at));
CREATE TABLE IF NOT EXISTS links       (org_source VARCHAR(8), blocker_id VARCHAR(32), blocked_id VARCHAR(32),
                                        PRIMARY KEY (org_source, blocker_id, blocked_id));
CREATE TABLE IF NOT EXISTS prs         (org_source VARCHAR(8), id VARCHAR(128), issue_key VARCHAR(32), author_id VARCHAR(128),
                                        created_at DATETIME, first_review_at DATETIME NULL, merged_at DATETIME NULL,
                                        reviewers JSON, rework_count INT, PRIMARY KEY (org_source, id));
CREATE TABLE IF NOT EXISTS incidents   (org_source VARCHAR(8), id VARCHAR(32), desk_id VARCHAR(32), team_id VARCHAR(64) NULL,
                                        worker_id VARCHAR(128) NULL, created_at DATETIME, resolved_at DATETIME NULL,
                                        sla_target_h DOUBLE NULL, sla_breached BOOLEAN NULL, linked_issue_id VARCHAR(32) NULL,
                                        PRIMARY KEY (org_source, id));
CREATE TABLE IF NOT EXISTS targets     (org_source VARCHAR(8), id VARCHAR(64), kind VARCHAR(8), name VARCHAR(255),
                                        due_date DATE NULL, released_at DATETIME NULL, issue_ids JSON NULL,
                                        PRIMARY KEY (org_source, id));
CREATE TABLE IF NOT EXISTS params      (org_source VARCHAR(8), data_version INT, fitted_at DATETIME, body JSON,
                                        PRIMARY KEY (org_source, data_version));
CREATE TABLE IF NOT EXISTS scenarios   (id VARCHAR(36) PRIMARY KEY, org_source VARCHAR(8), target_id VARCHAR(64), name VARCHAR(255),
                                        interventions JSON, created_by VARCHAR(128), created_at DATETIME,
                                        page_id VARCHAR(64) NULL);
CREATE TABLE IF NOT EXISTS runs        (id VARCHAR(36) PRIMARY KEY, cache_key VARCHAR(64), kind VARCHAR(16),
                                        org_source VARCHAR(8), target_id VARCHAR(64) NULL, scenario_id VARCHAR(36) NULL,
                                        status VARCHAR(8), progress DOUBLE, result JSON NULL, error TEXT NULL,
                                        created_at DATETIME, finished_at DATETIME NULL, KEY (cache_key));
CREATE TABLE IF NOT EXISTS settings    (k VARCHAR(64) PRIMARY KEY, v JSON);
```

- **`dataVersion`:** a counter in `settings`, bumped by every ingest write batch. It is part of `params` and of every run's `cache_key = sha256(kind, org_source, target, scenarioHash, runs, dataVersion)`. A repeat request for the same forecast is a SELECT. A changed issue gives a new key, so the next request recomputes.
- **5 s SELECT limit:** previews read `params` (one row) plus the target's open items and links (indexed by `epic_id` / JSON membership). Only `fit` reads whole history, and it runs in async jobs. Cap: about 20k issues per source *(ponytail: full-history reads; add per-team aggregate tables if a real site exceeds the cap)*.
- **Size:** `params.body` holds at most 200 samples per bucket, so it stays in the low hundreds of KB. `runs.result` keeps summaries only (§3.5), never per-run arrays.

---

## 9. Ingest

### 9.1 Backfill (async, resumable)

`service.startBackfill()` pushes `{kind:'backfill', step:'jira', cursor:null}` onto the `sim-jobs` queue. Each event handles one page, writes rows, stores its cursor in `settings`, and pushes the next step. So no event comes near 900 s, and a failure resumes from the last cursor.

Steps, in order:
1. **teams:** TWG `atlassianUserInTeams` / `atlassianTeamMembers` → `teams`, `members`. Fallback: one team per software project; members = assignees in the last 180 days.
2. **jira:** for each software project: `POST /rest/api/3/search/jql` (fields: type, priority, story points, assignee, fixVersions, parent, issuelinks, created, resolutiondate). Then changelogs, via `POST /rest/api/3/changelog/bulkfetch` *(verify)* or else `GET /issue/{id}/changelog` → `transitions`, `assignments`. Fix versions → `targets`.
   - **Indexing fallback:** if JQL returns 0 on a fresh site (seen on the dev site), page through `GET /rest/api/3/project/{key}` and `GET /issue/{KEY-n}` up to the project's last key.
3. **jsm:** `/rest/servicedeskapi/servicedesk` → `request?serviceDeskId=` → `request/{id}/sla` → `incidents`.
4. **prs:** see section 9.4.
5. **goals:** TWG `jiraWorkItemGoals(epicId)` per epic → `targets(kind='goal', issue_ids)`.
6. **fit:** `calibrate.fit` → `params`. Bump `dataVersion`. Write epic entity properties.

### 9.2 Incremental (triggers)

- `avi:jira:created:issue`, `avi:jira:updated:issue`, `avi:jira:deleted:issue`
- `avi:jira:created:issuelink`, `avi:jira:deleted:issuelink`
- `avi:jira:created|updated:version`

The trigger upserts the issue and appends transitions and assignments from the event's changelog, then bumps `dataVersion`.

**Live proof path:** edit an issue → trigger → new `dataVersion` → the Flight Deck's next preview misses the cache and recomputes. `params` are refit hourly by a `scheduledTrigger`, or by "Refit now". State (statuses, assignees, links) is always read fresh, so the forecast moves within seconds.

### 9.3 Teamwork Graph calls

Every call goes through `twg.js` → `api.asUser().requestTeamworkGraph(query, vars)` with `first ≤ 25` paging.

A missing scope returns empty results with no error. So `twg.js` runs a known-answer probe at backfill start (the current user's teams) and records `twg: 'ok'|'empty'|'error'` in `settings`. The UI shows which source fed each factor.

### 9.4 Pull requests: one adapter, decided at the foundations deploy

The `@forge/manifest` schema (13.7.0, bundled with CLI 14.2.0) **accepts `app.compatibility.bitbucket: { required: false }`**. That corrects HANDOFF §10, which says Bitbucket can't join.

- **Preferred, if the deploy and install accept it:** read PRs directly with `requestBitbucket` (reviewers, approvals, change requests), and use `avi:bitbucket:*` PR events for incremental updates and the stretch PR card. It's GA and gives richer data than the graph.
- **Else:** TWG `atlassianUserPullRequests(userId, roles, since)` per member.
- **Neither:** the review factor falls back to Jira review-stage times (§5).

Either way `prs.js` writes the same `prs` rows.

### 9.5 Sample organization

`sample/generate.js(seed)` produces a `History` for one year:
- 3 teams: Platform, Mobile, Support-Eng, about 14 people
- about 1,500 issues, 9 releases, 2 JSM desks

Planted effects, so the model has to *find* them:
1. Platform is review-bound (2 reviewers).
2. Two incident spikes on Mobile.
3. Cross-team dependencies Mobile → Platform.
4. A mid-year hire with real ramp-up.
5. One late release, caused by spike + review queue.

The generator uses its own hour-level process (not `simulate.js`), so the fit isn't circular.

- `scripts/gen-sample.js` writes it to JSON (and to Jira-import JSON if the importer keeps status history; checked at foundations).
- **"Load sample organization"** runs it inside an async event, inserts the rows with `org_source='sample'`, switches the active source, fits, and kicks off the backtest.
- "Switch to live data" flips back. Sample rows are never mixed into live ones.

---

## 10. Service layer and jobs

### 10.1 `service.js` (the only API)

| Function | Sync/async | Used by |
|---|---|---|
| `status()` | sync | all UIs: source, dataVersion, backfill progress, twg/prs health |
| `listTargets({kind?})` | sync | Flight Deck, macro config, Rovo |
| `forecast({targetId, scenario?, quality})` | `preview` (500 runs): sync. `full`: returns the cached run, or a runId | all |
| `startRun({kind, targetId, scenario?, args})` | async → `runId` | full, backtest, optimize, sensitivity |
| `getRun(runId)` | sync | UIs (fallback to realtime), Rovo polling |
| `optimize({targetId, dueDate, confidence, allow?})` | async → `runId` | Flight Deck, Rovo, MCP |
| `backtest()` | cached result, or `runId` | badge, Rovo |
| `slaForecast({deskId, extraAgents})` | sync | JSM queue page |
| `goalsAtRisk()` | sync, from cached goal forecasts | Flight Deck "Goals" tab |
| `saveScenario`, `listScenarios`, `getScenario` | sync | all |
| `publishScenario({scenarioId, spaceKey})` | sync | Flight Deck, Rovo → `writers.js` |
| `loadSampleOrg()`, `useLiveData()`, `startBackfill()`, `refit()` | async | Flight Deck setup screen |

`service` resolves the active `org_source` itself, so no caller passes it.

### 10.2 Jobs (`jobs.js`)

- One `Queue({key: 'sim-jobs'})` and one consumer function with `timeoutSeconds: 900`.
- The payload is `{runId}` or a backfill step, never data, which keeps events far below the payload limit.
- The consumer:
  1. loads the `runs` row and marks it running
  2. dispatches on `kind`
  3. on each progress tick, does `UPDATE runs SET progress` and `publish('run:'+runId, {progress, partial?})` via `@forge/realtime`
  4. finally writes `result`, or `error`
- Clients subscribe to realtime and also poll `getRun` every 3 s, so a realtime outage only slows the UI down.

### 10.3 Writers (`writers.js`)

- **Entity property** `sim-forecast` on epics: `{pHit, p50, p85, updatedAt}`. Indexed by `jira:entityProperty` with `searchAlias: forecastConfidence`, so JQL can do `issue.property[sim-forecast].pHit < 0.5`. Written after fits and full runs.
- **Confluence brief page:** storage-format page with:
  - title, approver
  - baseline vs plan table (P50, P85, P(hit))
  - interventions and assumptions (fitted params summary, backtest score)
  - the **live macro** pinned to the scenario

  `page_id` is saved on the scenario.
- **graph:connector:** after publish, `setObjects` (≤100 per call) with one `atlassian:document` per published brief or forecast (title, URL, P(hit), target), so Rovo search finds it.

---

## 11. Surfaces

| Surface | Module | UI | Reads | Notes |
|---|---|---|---|---|
| Flight Deck | `jira:globalPage` | Custom UI (React + Vite, `@atlaskit/tokens` + a few Atlaskit components; **hand-written SVG charts**, no chart lib) | `forecast`, `startRun`, `optimize`, `backtest`, scenarios, `status` | Knob change → 400 ms debounce → `preview` → baseline and scenario CDFs overlaid. Tabs: Forecast · Critical path · Where time goes · Sensitivity · Optimizer · Goals · Data. First run with no data shows the setup screen (Load sample / Backfill live). |
| Epic panel | `jira:issuePanel` (shown on epics only) | UI Kit | `forecast(epic, preview)` | P(hit), P50/P85, top 5 critical items, "Open in Flight Deck" deep link `?target=` |
| JSM queue page | `jiraServiceManagement:queuePage` | UI Kit (`BarChart`) | `slaForecast`, `teamLoad` | Current vs +1 agent, 4 weeks |
| Confluence macro | `macro` + config | UI Kit | latest full forecast for `{targetId, scenarioId?}` | Read-only, never computes beyond a preview |
| Rovo agent | `rovo:agent` "Flight Director" | — | actions | prompt in `src/rovo/prompt.md` |
| MCP | `rovo:mcp` | — | same actions | `tools:` lists action keys |
| PR card (stretch) | Bitbucket PR module, only if §9.4 direct works | UI Kit | `critical` membership of the PR's issue | cut first at the Dec 18 gate |

Custom UI CSP: all assets come from the build, and inline styles need `permissions.content.styles: ['unsafe-inline']`.

---

## 12. Rovo actions = MCP tools

Rovo and MCP inputs are flat typed fields, so interventions travel as the §3.4 text form.

| Key | Verb | Inputs | Returns |
|---|---|---|---|
| `list-targets` | GET | `kind?` | targets with due dates |
| `get-forecast` | GET | `target` (key/name) | Forecast summary + Flight Deck link |
| `run-what-if` | GET | `target`, `changes` (text) | baseline vs scenario, ΔP50, ΔP(hit); saves the scenario and returns its id |
| `find-cheapest-plan` | TRIGGER | `target`, `date`, `confidence` | starts the optimizer, waits ≤45 s, then returns the result or `runId` |
| `get-run` | GET | `runId` | progress or result |
| `check-change-risk` | GET | `target`, `team`, `items`, `blocks?` | ΔP(hit) from `addItems` (the Claude Code demo) |
| `get-backtest` | GET | — | score + ablation table |
| `get-sla-forecast` | GET | `desk`, `extraAgents?` | weekly breach probabilities |
| `publish-scenario` | CREATE | `scenarioId`, `space` | Confluence page URL |

The agent prompt says: always quote numbers from action results, poll `get-run` for TRIGGER results, and never estimate dates itself.

---

## 13. Manifest sketch

```yaml
app:
  id: ari:cloud:ecosystem::app/<from forge create>
  runtime: { name: nodejs22.x, memoryMB: 1024 }
  compatibility:
    jira: { required: true }
    confluence: { required: false }
    bitbucket: { required: false }        # only if §9.4 direct is chosen
  # rovo: { tag, description, keywords }  # see §15 item 2
modules:
  sql: [{ key: main, engine: mysql }]
  function:
    - { key: resolver,  handler: index.resolver }
    - { key: actions,   handler: index.action }
    - { key: consumer,  handler: index.consumer, timeoutSeconds: 900 }
    - { key: onIssue,   handler: index.onIssue }
    - { key: hourly,    handler: index.hourly }
  consumer: [{ key: sim-consumer, queue: sim-jobs, function: consumer }]
  trigger:
    - { key: issue-events, function: onIssue, events: [avi:jira:created:issue, avi:jira:updated:issue,
        avi:jira:deleted:issue, avi:jira:created:issuelink, avi:jira:deleted:issuelink,
        avi:jira:created:version, avi:jira:updated:version] }
  scheduledTrigger: [{ key: refit, function: hourly, interval: hour }]
  jira:globalPage:   [{ key: flight-deck, resource: deck, resolver: { function: resolver }, title: Flight Deck }]
  jira:issuePanel:   [{ key: epic-panel, resource: epic-panel, render: native, resolver: { function: resolver }, title: Forecast }]
  jiraServiceManagement:queuePage: [{ key: sla, resource: queue-page, render: native, resolver: { function: resolver }, title: SLA forecast }]
  jira:entityProperty: [{ key: forecast-index, entityType: issue, propertyKey: sim-forecast,
                          values: [{ path: pHit, type: number, searchAlias: forecastConfidence }] }]
  macro: [{ key: forecast-macro, resource: macro, render: native, resolver: { function: resolver },
            title: Delivery forecast, config: true }]
  action: [ ...§12, each { key, function: actions, actionVerb, description, inputs } ]
  rovo:agent: [{ key: flight-director, name: Flight Director, prompt: resource:rovo;prompt.md, actions: [...§12 keys] }]
  rovo:mcp:   [{ key: sim-mcp, name: Delivery simulator, tools: [...§12 keys] }]
  graph:connector: [{ key: forecasts, name: Delivery forecasts, icons: {...}, objectTypes: [atlassian:document], ... }]
resources:
  - { key: deck, path: static/flight-deck/build }
  - { key: epic-panel, path: src/frontend/epic-panel.jsx }
  - { key: queue-page, path: src/frontend/queue-page.jsx }
  - { key: macro, path: src/frontend/macro.jsx }
  - { key: rovo, path: src/rovo }
permissions:
  scopes:
    - read:jira-work
    - write:jira-work            # entity properties
    - read:jira-user
    - read:servicedesk-request
    - read:page:confluence
    - write:page:confluence
    - read:space:confluence
    - write:object:jira          # graph:connector
    - read:graph:team:atlassian  # + goal / pull-request graph scopes: exact names per TWG scopes page
    # bitbucket: read:pullrequest:bitbucket, read:repository:bitbucket (only if §9.4 direct)
  content: { styles: [unsafe-inline] }
```

`npx forge lint` is the judge of exact field names. The sketch fixes the shape; lint fixes the spelling.

---

## 14. Limits → design

| Limit | Where it bites | Answer |
|---|---|---|
| Resolver 55 s | previews, actions | 500 runs on cached params; heavy work → queue |
| Async event 900 s | backtest, optimizer, backfill | paged backfill events; optimizer budget §7; backtest one event *(ponytail: fan out one event per release if it nears 600 s)* |
| SQL SELECT 5 s, 128 MiB dev | history reads | previews never read full history; samples capped; summaries only in `runs` |
| Action 55 s | `find-cheapest-plan` | TRIGGER + `get-run` polling |
| TWG preview, silent empties | teams, goals, PRs | probe + Jira fallbacks (§9.3) |
| Payload limits | events, realtime | ids only; realtime sends progress + small partials |

---

## 15. Corrections and checks found while writing this (2026-12-16)

Checked against the published `@forge/manifest` packages, not memory:

1. **Bitbucket can be an optional product:** `Compatibility.bitbucket: { required: false }` is in 13.7.0 and 13.10.0. HANDOFF §10 predates this. Confirm it at the foundations deploy (§9.4).
2. **`app.rovo` is not in the schema** of 13.7.0 or 13.10.0. Lint may reject it today. Our last deploy is before the Jan 5 cut-over, so add it when the CLI knows it, and don't block on it.
3. **CLI 14.2.0 already knows every module we need:** `rovo:mcp`, `rovo:agent`, `action`, `graph:connector`, `jira:entityProperty`, `jiraServiceManagement:queuePage`, `sql`. That makes the Node-upgrade decision unnecessary unless something else fails.
4. SDKs: `@forge/realtime` exports `publish`; `@forge/sql` exports `sql` + `migrationRunner`; `@forge/events` exports `Queue`.
5. Still unverified, so check at first use:
   - `changelog/bulkfetch` availability
   - exact TWG scope names
   - whether Forge SQL is shared between the Jira and Confluence contexts of one multi-product install. The macro depends on this. Fallback: the macro reads the epic's `sim-forecast` entity property via `requestJira`.

---

## 16. Tests (minimum that must stay green)

`node --test src/` runs all of these with no Forge:
- **engine.test.js:** the HANDOFF §7 checks:
  - a tiny org with known stage times and no other factors has P50 within ±10% of the analytic sum
  - adding a reviewer to a review-bound team moves P50 earlier
  - same seed → identical Forecast
  - plus: a blocker delays its dependent; P(hit) is monotone in the due date; the scenario DSL round-trips
- **calibrate.test.js:**
  - on `generate(seed)`, `fit` recovers the planted review-bound team (Platform has the highest `waitReview` share)
  - the backtest flags the planted late release outside P50 and inside P90
  - the ablation without incidents scores worse

---

## 17. Build order mapped to files

| HANDOFF slot | Files |
|---|---|
| Dec 16 foundations | `manifest.yml` (every module stubbed), `package.json`, `store.js` migrations, `index.js` stubs, TWG probe in `twg.js` |
| Dec 16–17 engine | `engine/*`, `calibrate/*`, `sample/generate.js`, tests green |
| Dec 17 ingest | `ingest/jira.js`, `jsm.js`, `jobs.js`, `service.loadSampleOrg/startBackfill` |
| Dec 17–18 | `static/flight-deck`, `frontend/epic-panel.jsx`, actions + `rovo/prompt.md` |
| **Dec 18 gate** | Flight Deck + Rovo working on sample and live data |
| Dec 19 | `rovo:mcp`, `frontend/macro.jsx`, `writers.publish` |
| Dec 19–20 | `frontend/queue-page.jsx` + `engine/queue.js`, goals + `graph:connector`, `ingest/prs.js` |
