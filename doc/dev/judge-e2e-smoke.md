# Judge + live-stream data-path e2e smoke

A headless control+preview driver run that certifies the **judge
result-recording** path on both planes against real data: the timer and
scoring consoles **persist** results, and the live stream **reflects** them.

The driver is the `judge-e2e` subcommand of
`.claude/skills/timer-run-speedline-timer/driver.mjs`. `.claude/` is
git-ignored and outside the lint/typecheck/test gates, so this file is the
committed spec of what the run asserts.

## Run it

```bash
# 1. Bring up the whole local stack. Needs Docker; `npm run dev` starts the
#    LocalStack container and provisions the tables + bucket via `dev:api`.
npm run dev            # Vite :5173, relay :3001, HTTP API :3002 (see doc/dev/local-dev.md)

# 2. Drive the e2e (self-seeds an isolated `judge-e2e` comp — no db:seed needed).
cd .claude/skills/timer-run-speedline-timer
npm install            # once: puppeteer-core, system Chrome/Edge
node driver.mjs judge-e2e
```

Each assertion prints `PASS`/`FAIL` with a one-line reason; the run exits
non-zero on any failure. The driver seeds a fresh `judge-e2e` competition (two
female athletes + one `final/female` speed Match, competition window anchored to
now) and clears it on each run, so it is independent of `npm run db:seed` and
repeatable.

## What it certifies

### Speed (timer console, `/speedline/control` + `/speedline/preview`)

- [ ] Selecting the seeded `final/female` **Match fills both lanes** (+ round/gender).
- [ ] The assigned lane **`shortName` mirrors to the preview** over `updateLaneNames`.
- [ ] An **aborted start** (the pre-GO Abort Start button mid-sequence) **records
      nothing** — and, per rule S4, never stops a lane (ADR 0035).
- [ ] A clean heat raises the **saved-chip** and the **success toast**.
- [ ] A **Time is POSTed** for each assigned lane (and only with an athlete — a
      stop on cleared lanes records nothing).
- [ ] A **mid-run reconnect** (a late preview tab opened while lanes are running)
      resyncs via `request_state` / `state_snapshot` — never blank.
- [ ] **Void run** deletes the run's Times **and** decrements the best-of-3 tally.
- [ ] A **hand-timer correction** PUTs the new `timeMs` and **re-derives the match winner**.

### Freestyle (scoring console, `/freestyle/control`)

- [ ] **`overall` computes when blank** (the four components minus the penalty)
      and **honours a typed override**.
- [ ] **Discipline scopes the Match list** — the speed Match is absent from the
      freestyle plane (separate brackets over one athlete pool).
- [ ] Both players' **Scores are POSTed**.
- [ ] Freestyle **rankings sort by `overall` DESC**.
- [ ] A `/stream/rankings?discipline=freestyle&token=…` overlay renders
      **read-only** (read token, no Cognito) and **refreshes live** on `db_update`
      (a Score upsert updates the overlay without a reload).

## On a failure

A `FAIL` is either a stale **driver assertion** (fix it in the driver) or a real
**behaviour gap** on the certified path (file it as its own fix, then re-run
`judge-e2e`).

Driver gotchas:

- Athletes need a `birthDate` (ADR 0016), and the read-token event window must
  cover now.
- The Gender/Round pickers are MUI **menu** selects, not native, and the
  category labels are "Men"/"Women".
- GO comes ~5 s after Start (the T-5s pre-beep): wait on the lane **Stop button**
  enabling, not a fixed delay. A completed heat leaves Start disabled until
  Reset (`reset series` only clears the tally).
