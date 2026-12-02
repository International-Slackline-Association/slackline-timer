# Decision log

Significant, settled decisions, each stated as it holds today. When a choice is
revisited, add a new entry; on the old one, replace the overtaken clause with a
one-line pointer to its successor (section numbers are never reused, because
code and docs cite them) and name the successor in the status line. An entry
whose **every** clause is superseded is **deleted** and its number retired
below. Git history holds the drafts, amendments and as-built narrative. Each
entry records the forces (Context), the call (Decision), and what we accepted
(Consequences). The architectural end-state is described in
[`architecture.md`](./architecture.md).

Format: `NNNN — title` · Status · Date.

> **Retired numbers** (deleted, never reused): `0008` (→ 0023), `0018` (→ 0019)
> — removed 2026-07-20; `0020` (→ 0023 §2) — removed 2026-09-25.

---

## 0001 — Extend the existing AWS serverless backend for persistence

**Accepted · 2026-06-12**

**Context.** The competition data plane (athletes/times/matches) had to land
somewhere. timertimer used a GenServer + SQLite; we have a serverless WS relay.

**Decision.** Add a new HTTP API (API Gateway + Lambda) and a new DynamoDB table
alongside the relay, rather than introducing a new runtime. The WS relay stays
exactly as-is.

**Consequences.** One deploy toolchain, one IAM model. DynamoDB's single-table
constraints (no aggregation, no FKs, immutable SK) become our design problem —
see ADR 0030 and `architecture.md`.

## 0002 — Competitions are explicit

**Accepted · 2026-06-12**

**Context.** The relay accepts any `sessionId` as a room key. Persistent data
needs a stronger identity so writes can't scatter under typos.

**Decision.** A competition is created in the admin UI as a `COMP#<compId>` /
`META` item; write Lambdas reject unknown `compId`s. `compId` doubles as the
relay `sessionId`.

**Consequences.** Writes validate against `META`. The free-form relay room key
still works for live timing, but only registered competitions persist data.

## 0003 — Overlay read auth = event read token

**Accepted · 2026-06-12** · extended by 0026 (revoke closes open reader
sockets) and 0022 (b) (reader reads are broadcast-safe fields only)

**Context.** OBS/H2R streaming overlays (`/stream/*`) can't perform an
interactive Cognito sign-in, but the preview/data surfaces are gated.

**Decision.** Overlays authenticate with a signed (HMAC, secret in SSM),
**read-only, competition-scoped** JWT carried in the URL, `exp ≤ ~10 days`,
accepted by both the HTTP API and the WS `$connect`. Minted by the
`createReadToken` Lambda for an operator — an admin, or a manager granted the
competition (ADR 0045); revoked by bumping `tokenVersion` on the competition.

**Consequences.** A query-param token can leak (logs, screenshots) — accepted for
a read-only, comp-scoped, short-lived, instantly-revocable credential; Lambdas
must not log full query strings. Read-only WS connections are dropped by
`messageHandler` so a leaked token can't inject timer messages.

## 0004 — Custom Lambda authorizer over the native Cognito JWT authorizer

**Accepted · 2026-06-12**

**Context.** Operator access requires the `timeradmin` group, and the API must
also accept the read token (ADR 0003).

**Decision.** One small custom Lambda authorizer for both the HTTP API and WS,
reusing the relay's `aws-jwt-verify` code.

**Consequences.** API Gateway's native Cognito authorizer can only assert
`authorizationScopes` against a `scope` claim (absent on an IdToken) and **cannot
check `cognito:groups`** — so `timeradmin` isn't expressible natively, and a
custom authorizer was needed regardless to accept the second credential type.

## 0005 — Photos: CloudFront signed URLs, bucket never public

**Accepted · 2026-06-12** · relaxed for the local dev container only by 0023 §2

**Context.** Athlete photos exceed practical DynamoDB item size and must not be
publicly enumerable, but overlays need to render them without a login.

**Decision.** Store the blob in S3 under a content-hashed key; lock the bucket to
CloudFront via Origin Access Control + trusted key group; read Lambdas embed a
CloudFront-signed `photoUrl` expiring with the event, at most 12–18 h out.

**Consequences.** No public bucket, no cleanup job — URLs die at the edge after
the event. Chosen over S3 presigned GETs (capped at the Lambda role-session
lifetime) and a token-gated Lambda proxy. Mid-event revocation is coarse
(key-group rotation kills all events' URLs); accepted — `tokenVersion` still
covers data reads. A signed URL can't be revoked, so its lifetime is the leak
window: reads re-mint URLs, which lets them stay short (12–18 h, quantised to
6 h so they cache) instead of living to the event's end; photo-carrying
queries re-fetch every 3 h to stay inside it.

## 0006 — Server-side `db_update` broadcast for live refresh

**Accepted · 2026-06-12**

**Context.** Streaming overlays must refresh when data changes — the analogue of
timertimer's `"db"` PubSub topic.

**Decision.** Every write Lambda broadcasts `db_update` into the relay room via a
`core/broadcast.ts` extracted from `messageHandler`; clients invalidate the
matching React Query keys. Emission is **server-side**, not from the browser.

**Consequences.** The refresh is a server guarantee — a client-fired message
would be lost if the tab died between write and send, leaving overlays stale.

## 0007 — Web sign-in = ISA Hosted UI; operator group = `timeradmin`

**Accepted · 2026-06-12** · the group's meaning narrowed by 0045 (a global
superadmin, not the admission bar) · how the pool, client and group are
configured: 0048

**Context.** Operators already have ISA logins (`isa-users`); maintaining a second
embedded auth form is redundant.

**Decision.** Sign in via the shared ISA Cognito Hosted UI
(`signInWithRedirect`, the shared ISA Hosted-UI domain) instead of an embedded
`<Authenticator>`; the operator group is **`timeradmin`**.

**Consequences.** One ISA login across apps; `@aws-amplify/ui-react` dropped.
The group name is one deploy input (`COGNITO_TIMER_GROUP`, ADR 0048) read by the
client gate and both authorizers; it must match the pool's actual group.

## 0009 — Speed/freestyle discipline split over a shared athlete pool

**Accepted · 2026-06-17**

**Context.** A competition runs both speed and freestyle, but they rank and
bracket independently.

**Decision.** Add a `discipline` enum (`speed | freestyle`), discipline-first on
the Match SK (`MATCH#<discipline>#…`). Times are the speed plane, Scores the
freestyle plane; rankings/matches/overlays filter by discipline; one athlete
pool feeds both.

**Consequences.** Two independent brackets without duplicating athletes. The new
enum is duplicated web↔server and parity-tested like the round enums.

## 0010 — Freestyle `overall` is one shared formula, ranked descending

**Accepted · 2026-06-17** · `combo` named by 0040; noise normalisation by 0039

**Context.** Freestyle is judged on five components and must produce one ranked
score; the formula has to agree on web and server.

**Decision.** `overall` = `difficulty + combo + style + bestTrick −
controlPenalty` when left blank (an explicit value overrides it); ranked
**descending**. `computeOverall` is the single shared formula, duplicated
web↔server and parity-tested. One Score record per athlete+round — the SK is the
identity, so a re-submit is an idempotent upsert.

**Consequences.** Consistent totals across entry, admin, and overlays; no
server-side recompute drift.

## 0011 — Timer state recovery is peer-to-peer; the relay stays stateless

**Accepted · 2026-06-22** · every control panel answers (0038) · the solo panel
restores from a browser-local copy (0047) · the ask's routing and the answer
coalescing: 0050

**Context.** The relay persists nothing (the "server holds no timer logic"
invariant, carried by 0023), so a preview/overlay that connects _after_ an
operator action — a projector reload, an OBS source restart, a reconnect —
renders a blank/idle timer until the next action.

**Decision.** Recover via request-reply between peers: on (re)open a page emits
`request_state`; every control panel replies with a `state_snapshot` the page
applies. No server change, no message buffer, no new DynamoDB. Two snapshot
shapes (`SpeedlineSnapshot` epoch start/stop per lane, applied directly;
`CountdownSnapshot` carries `remainingMs` adjusted for wall-clock elapsed at
send). The snapshot is strictly lower-priority than a live message that arrived
since open (a guard ref), so it never overwrites newer truth. These unions are
web-only — the relay forwards opaque JSON — so no web↔server parity change.

**Consequences.** The relay stays a dumb broadcast. A recovered running
Speedline lane resumes ticking from its control-start epoch (no skew
correction, ADR 0021); a recovered running Freestyle countdown can drift ~1s
(no epoch timing). The pure snapshot helpers
(`app/util/timerSnapshot`) carry the unit-tested logic; the handshake itself is
covered end-to-end by the browser driver's `realtime-recovery` scenario.

## 0012 — Freestyle DNF ranks below 0.0, still in the field

**Accepted · 2026-06-23**

**Context.** The speed plane encodes attempted-and-failed via the `3_355_550`
`DNF_SENTINEL` — a very large elapsed time that sorts last but keeps the athlete
in the field, distinct from "no Time at all" (excluded by the inner join). The
freestyle judged plane had no equivalent, so a fall was indistinguishable from a
genuine low `overall` (ADR 0010).

**Decision.** Add an opt-in `dnf?: boolean` to the `Score` (duplicated
web↔server, optional-spread so a non-DNF never stores the attribute). A DNF
mirrors the speed sentinel verbatim: it stays in the ranked field but sorts
**strictly below every finite `overall`, including `0.0`** (ties broken by
name), via a `-Infinity` ranking key computed in the comparator only — the
stored Score keeps its real components. Athletes with no Score stay excluded.
The operator marks DNF with a per-player button on the live Freestyle console
(matching the speed timer's `recordDnf`); the Admin ScoreForm gets a checkbox for
the correction path. Renders "DNF" across rankings/overlays/admin.

**Consequences.** A freestyle fall is now visible and stays in standings instead
of hiding as a low score; cross-plane consistency with the speed sentinel. The
stored `overall` is meaningless when `dnf=true` (operator may send zeros) —
ranking ignores it, but any future consumer reading raw `overall` must check
`dnf` first.

## 0013 — Recorded results link to their match and define its winner (both planes)

**Accepted · 2026-06-23**

**Context.** `save-result-to-match` let the speed console derive a match winner
from the recorded elapsed times, but the link was indirect (a `winnerId` PUT
only) and the recorder's round/gender/athlete selects were decoupled from the
selected match — so a result could be filed inconsistently with the match it was
meant for. The freestyle plane had no match awareness at all. The match a result
belongs to needs to be unambiguous on both planes, and the recorded result —
not a separate manual pick — should decide the match.

**Decision.**

1. Selecting a match in the timer console **auto-fills** the lane/player athletes
   and syncs `round`/`gender` from the match (athlete1 = lane/player 1).
2. Add an explicit, optional **`matchId`** to both `Time` and `Score` (a
   non-key attribute; SKs unchanged, no GSI), duplicated web↔server and
   parity-tested, optional-spread like `Score.dnf` (ADR 0012). The recorded entry
   thus names its match directly, not only via shared `(round, gender, athlete)`.
3. The recorded **result defines the winner**: speed = faster `timeMs`
   (`DNF_SENTINEL` loses); freestyle = higher **`overall`**, using the computed
   value (`computeOverall`, ADR 0010) when the operator leaves the override blank
   and the typed value when set, `dnf` loses; a tie writes no winner. Derived in
   the browser recorder once both sides have a result this session and PUT onto
   the match. A freestyle player's result is finalised by the **Save** button
   (judges' components entered) or **DNF** — not the countdown reaching zero, which
   records nothing. Each Save/DNF re-derives the winner from the latest scores
   (idempotent), so a corrected re-save recalculates and re-PUTs `winnerId` (and
   may flip it) rather than being ignored as already-recorded.

**Consequences.** A result is unambiguously tied to one match even when an athlete
has several entries in a round, and the bracket advances off the recorded numbers
rather than a manual winner pick. Costs: a data-model field across web+server
(parity + create Lambdas + `competitionDb`) and a freestyle winner derivation that
must track "both players scored this match" via a per-match accumulator (Scores
are idempotent upserts with no per-run reset, unlike speed's lane stops). Storing
`matchId` does **not** make results queryable by match — that's deferred; the
winner is derived in-session, and `matchId` is provenance for now. Chosen over the
lighter implicit `(round, athlete)` association (rejected: silently ambiguous and
not auditable when an athlete has multiple results in a round).

## 0014 — The control board distributes its selection; overlays consume it

**Accepted · 2026-06-24**

**Context.** The VS overlay's "which match is live?" default fell back to
bracket `position` (first without a winner), and the single-athlete card would
have re-derived from its URL (round, intro/result type, a rank lookup) what the
operator already knows at the control board. The operator's live selection
(round, gender, match, the two lane/player athletes) existed only on the control
page; overlays had no way to follow it without re-guessing.

**Decision.** The control board **broadcasts its current selection** over the
relay via one relay-only `updateSelection` WS message (a shared `LiveSelection`
on both the Stopwatch and Countdown unions; no server or DynamoDB change). Both
control pages push it on every selection change and on socket OPEN, like the
`updateLaneNames` re-push, so a late-joining overlay still gets it.
`StreamLayout` exposes the latest selection on its render-prop ctx (the
overlay's one relay socket also tracks it). Consumers:

1. **VS overlay** match precedence becomes **explicit `&match=` > board's
   `selection.matchId` (when in the round) > first winner-less match by bracket
   position**. The bracket fallback stays as last resort so a fresh overlay
   isn't blank before the board pushes.
2. **SVO** splits into **SVO-A** (`/stream/svo/:athleteId`) — a pure identity
   card (photo + flag + name), and **SVO-B** (`/stream/svo-live/:side`) — the
   live, board-driven card that adds the discipline result for the board's round.

**Consequences.** No `Match.updatedAt` is needed to guess the live match; the
overlay follows the operator's actual choice. SVO-A carries no `:type`, `round`,
`discipline` or rank lookup (identity is round/discipline-agnostic; the result
case is SVO-B's, fed by the board). `compId` stays required on every athlete
read because an athlete is the pair `(compId, athleteId)` — `athleteId` is a
standalone `randomUUID()` that does not embed `compId` (it is the DynamoDB PK +
read-token scope). The cost is a message every control page must keep pushing.

## 0015 — Freestyle warm-up is a third countdown channel; breaks extend the per-lane machine

**Accepted · 2026-06-24** · §2 replaced by 0019 + 0036 · §3 tones and horn
ownership refined by 0046 §3/§5

**Context.** A real highline-freestyle heat (reference:
[AugustinMoinat/FreestyleTimer]) needs a **warm-up** clock before the run and
**breaks** around a performance. Each has to fold into the per-player
`Countdown` machine, the relay-only `CountdownWSMessage` union, and the
peer-to-peer state recovery (`CountdownSnapshot`) without a server change (the
relay forwards opaque JSON; ADR 0011).

[AugustinMoinat/FreestyleTimer]: https://github.com/AugustinMoinat/FreestyleTimer

**Decision.**

1. **Warm-up = a third, shared countdown channel (`timerId: 0`)** reusing the
   _existing_ `start_countdown`/`stop_countdown`/`reset_countdown` messages and
   the `CountdownSnapshot.timers[]` array verbatim — **no new protocol**. A
   warm-up is just a countdown that happens to be shared and long, so it is
   modelled as one, not overloaded onto the per-player lanes. One shared clock
   for the heat (not per-player), default 300 s, operator-configurable; rendered
   as a single centered **WARM-UP** hero (the existing `Countdown` display,
   `timerId 0`) above the two lanes, with **WARM-UP OVER** at expiry. It runs
   **independently** of the lane mutual-exclusion (`runningTimerId` gates only
   lanes 1/2), and is **not** a gate on starting a performance — operators are
   trusted, as everywhere else. The re-arm control is a ≥44 px button (0046 §3).
2. _Breaks — see 0019 (active-budget model) and 0036 §3 (the quali-only,
   advisory break)._
3. **Audio plays on every surface** (reusing `useSignalAudio`): a short cue on a
   start, and a horn on each expiry, with the four expiry tones of 0046 §3. Each
   surface plays off the events it already processes (control off its actions +
   its local `Countdown` expiry; preview off the received
   `start_countdown`/`start_break` + its local expiry), so no audio-sync message
   exists. Between two control panels the horn belongs to the panel whose own
   clock crossed zero (0046 §5).

The union changes are **web-only** — the relay forwards opaque JSON, so there is
no web↔server parity change.

**Consequences.** Warm-up is near-free (no new message types; the snapshot array
just gains `timerId 0`), at the cost of a `Countdown` `onExpire` callback and an
independent-of-`runningTimerId` warm-up control. A recovered running warm-up
inherits the same ~1 s drift as any recovered running countdown (ADR 0011).

## 0016 — Athlete name is `firstName` + `lastName`; `name` is derived, `shortName` optional

**Accepted · 2026-06-25**

**Context.** The LAAX athlete cards render the given name **bold** over the family
name **light**, so the card needs the two parts separately — string-splitting a
single `name` at render time is fragile (mononyms, particled surnames). The
`Athlete` type is duplicated web↔server and read by ~26 consumers.

**Decision.**

1. **`firstName` + `lastName` are the source of truth**; **`name` stays as a
   derived `${firstName} ${lastName}`** attribute, computed at validation time
   and stored on write. Keeping `name` (vs dropping it) avoids touching every
   list/label/ranking consumer and gives the fallback chains a single stable
   string — the lower-drift choice given the blast radius.
2. **`shortName` becomes optional** (`shortName?`), stored only when non-empty.
   Short display falls back **`shortName` → `lastName` → `name`** (lane names,
   bracket plates).
3. **Migration is lazy, no backfill.** The athlete validator accepts **either**
   explicit `firstName`/`lastName` **or** a legacy `name` (split on the first
   space — first word given, remainder family, empty family allowed only via
   this path). `itemToAthlete` applies the same split to pre-split DynamoDB rows
   on read, so old records self-heal and existing API clients keep working.

`firstName`/`lastName`/`name` are non-key attributes (athleteId is the SK), so
edits are plain in-place puts — no delete+put SK dance. The split rule
(`splitName`/`fullName`) is duplicated web↔server like the rest of the type.

**Consequences.** Unblocks the bold-first/light-last card treatment in
`Competitor`, the bracket profile/name plates, and the SVO cards. No SK or
parity-enum change (the name fields are not in any sort key).

## 0017 — Speed best-of-3 is recorder-session state; only `winnerId` persists

**Accepted · 2026-06-25** · §2's tally is athlete-keyed (0044)

**Context.** A real speed match is decided **best of 3 runs** (first athlete to
win two runs takes the match), not a single race. Each lane's stop POSTs a
`Time`, and `deriveMatchWinner` compares the two lanes' results (ADR 0013). The
`round` enum is the bracket stage (`quarter…final`), **not** a run index, so
best-of-3 is a new dimension. Verified in code before deciding:

- Bracket advancement (`server/src/core/bracketProgression.ts`) keys **only** off
  `Match.winnerId` — it never reads run counts. The downstream feeds need exactly
  one winner per match, however that winner was decided.
- Rankings derive from `Time` records by `(round, athleteId)` taking the **best**
  time (the speed plane); they do not distinguish runs.
- The per-run lane results already live in `useRaceRecorder` as an ephemeral
  `laneResults` ref, cleared on `onRaceStart`/`onReset` — in-session only, nothing
  persisted, nothing rendered off it.
- State recovery (`SpeedlineSnapshot`) reconstructs raw timer epochs, not
  record-keeping state; the relay forwards opaque JSON.

**Decision.**

1. **No new persisted field; no web↔server parity change.** Best-of-3 is **not**
   modelled as a `runIndex` on `Time` nor a run counter on `Match`. Each run POSTs
   its lane `Time`s **exactly as today** — they accumulate under the same
   `(round, athleteId)`, and rankings taking the best time across runs is the
   correct, desired behaviour (a competitor's best of the series is their ranked
   time). The only persisted match output stays `Match.winnerId`, so bracket
   advancement is untouched.

2. **The best-of-3 tally is recorder-session state.** `useRaceRecorder` keeps an
   ephemeral per-match **run-wins tally**, keyed by athlete (0044), living
   **outside** the per-run reset. Each completed run is scored by the
   `deriveMatchWinner` lane comparison (faster non-DNF wins; a tie or both-DNF
   awards **no** run-win — the operator re-runs). **`Match.winnerId` is PUT only
   when an athlete reaches 2 run-wins.** Until then the match has no winner, so a
   mid-series reconnect/overlay shows the match as still live.

3. **Reset semantics split into two scopes.** A **re-run of the current run**
   (`onRaceStart`) clears `laneResults` but **preserves** the tally. Selecting a
   **different Match** (or "— no match —") starts a new series. The tally also
   clears when the series is decided and on the operator's series-reset control.
   **Void-run** (`voidRun`) undoes the run-win the latest completed run awarded
   (if any) and clears `winnerId` when the series is no longer decided.

4. **Nothing persisted or snapshotted for best-of-3.** The tally reaches the
   summary/winner overlays as the lane view `updateSelection.runWins` on the
   relay-only selection push (ADR 0014, shape in 0044 §2).

**Consequences.** Best-of-3 lives in `useRaceRecorder` + the `app/util/raceTime`
helpers with **zero** data-model, parity or server change — the bracket only ever
wanted a `winnerId`. Selecting a match reseeds the tally from its persisted
`Time`s (`tallyFromTimes`: grouped by `matchId`, one run per shared `startTime`),
so a reload or re-selection mid-series recovers it without a run-index field.
Rankings keep counting every run's `Time` (best wins), so a slow run doesn't
hurt and there is no special-casing.

## 0019 — Freestyle is one Active+Break model; "dead time" was a misread of the enforced break

**Accepted · 2026-06-26** · supersedes the former 0018 · the battle break (§2's
enforced mode, §4's routing) is replaced by 0036

**Context.** ADR 0015 §2 and the former 0018 modelled **two** Freestyle features:
an in-run _break_ that froze the running lane, and a separate count-**UP**
"dead time" clock (`timerId 3`) for the gap between turns. Re-grounded against
how a highline-freestyle event is actually judged (operator-confirmed,
2026-06-26), **both are wrong**: there is no count-up dead time, and each
athlete has a **per-athlete active-time budget** that counts down only while
they perform and persists across their turns.

**Decision.**

1. **One concept: an Active clock + a Break clock, both count-DOWN.** The Active
   clock is per-athlete, persistent across turns (the lane's held remaining,
   never reset between turns), ticking only while that athlete performs. A
   **fall** ends a turn on the judge's Stop; a **time-out** (the budget reaching
   0 mid-performance) ends it automatically with the horn. A finished athlete
   (budget 0) is skipped; the match ends when both budgets reach 0. There is
   **no count-UP "dead time"** and no `timerId 3` timing channel (`timerId 3` is
   best trick's).
2. **The break is the qualification prep clock** (battle: 0036 §2). At 0 it
   expires with a beep and the **judge** Starts manually — matching the
   reference `Quali.html`, with its **2-break allowance**. An early Start is
   always allowed and **cancels the break**, resuming the held budget via a plain
   `start_countdown` (every consumer already treats it as break-clearing). The
   performance lanes **reserve the break rows' space** (`Countdown`'s
   `reserveBreakRows`) so a break opening never moves the control buttons or the
   preview clocks; the warm-up channel and boards that cannot break skip it.
3. **The dead-time channel is deleted** with its `BattleElapsed` component and
   snapshot handling.
4. _Break routing to the next performer — retired by 0036 §4._
5. **Warm-up (ADR 0015 §1) is unchanged** — the orthogonal shared `timerId 0`
   count-down. The union changes are web-only (no server/parity change).
6. **The break duration is per-competition config**: the competition META's
   optional `config.freestyle.breakMs` (default `DEFAULT_FREESTYLE_BREAK_MS` =
   30 s), edited through the competition update path. Active-budget and warm-up
   durations are natural future members of the same config object.

**Consequences.** Net simpler — a whole channel and component removed. The
per-athlete budget falls out of the lane freeze-and-hold.

## 0021 — Drop the Speedline clock-skew sync handshake (it was inert)

**Accepted · 2026-06-28**

**Context.** `SpeedlineTimerDisplay` polled the control page every 30s with
`sync_time_request`; control replied `sync_time_response` with both epochs; the
preview computed `timeOffset = (epochControl − epochPreview) / 2` and threaded it
into both lane `Stopwatch`es as `epochOffset`. The intent was NTP-style clock-skew
correction. Reading the lane elapsed math shows it never corrected anything:
`epochOffset` is added to **both** sides of every subtraction, so it cancels —
running tick `(now + off) − (start + off)`, stop `(stopEpoch + off) − (startEpoch

- off)`, and recovery alike. No surface ever compared a control epoch against the
  preview's local wall clock in a way the offset survived, so the whole round-trip
  was dead weight that merely looked like a correctness mechanism.

**Decision.** **Remove** the handshake end to end rather than build a "real"
NTP correction. The displayed elapsed is either control-epoch − control-epoch
(skew-free by construction, for a finished lane) or preview-local-now −
control-start-epoch (for a running lane). The running case carries inherent skew,
but the operator's stop is authoritative and the lane freezes on the control's own
stop epoch the instant it lands — so a live running lane drifting by a few ms of
machine-clock difference is cosmetic and self-heals on stop. Browsers on a venue
network are NTP-synced to well under a frame anyway. A real correction would add a
protocol round-trip and state to fix a sub-frame cosmetic drift on a transient
display value — not worth it. The `sync_time_request` / `sync_time_response`
message pair and the `epochOffset` plumbing are gone.

**Consequences.** The timer math reads as plain `now − start`, and the
`request_state` recovery (ADR 0011) applies `SpeedlineSnapshot` epochs directly.
If genuine skew correction is ever needed (it never has been), implement it properly:
apply the offset to the absolute `startTime` only, not as a self-cancelling delta
on both operands.

## 0022 — Overlay security hardening: reader PII strip + sessionId in the WS identitySource

**Accepted · 2026-06-28** · (c) superseded by 0031 §2

**Context.** Read tokens (role `reader`) travel in OBS overlay URLs — an
accepted leak risk (ADR 0003) — yet athlete reads returned full PII
(`birthDate`, `notes`) to readers. The WS `$connect` authorizer's decision
depends on `sessionId` (the read-token branch is comp-scoped against it), but
its `identitySource` named only `Authorization`.

**Decision.**

1. **(a)** The `$connect` authorizer's `identitySource` is
   `Authorization` + `route.request.querystring.sessionId`, so API Gateway 401s
   a `$connect` missing either before the authorizer Lambda runs (pinned in
   `test/infra/slackline-stack.test.ts`). WebSocket authorizers have no result
   cache, so this is not a cache-key concern.
2. **(b)** Strip `birthDate` and `notes` from athlete reads when
   `auth.role === 'reader'` (`forAudience` in `core/http.ts`), keyed off the
   authorizer **role, not the route**, so it covers every athlete-bearing read:
   the list, the single-athlete read, and both rankings branches. Broadcast
   fields the overlays render survive: `firstName`/`lastName`/`name`/`shortName`,
   `country`/`country2`, `gender`, `photoKey`/`photoUrl`. Operators keep the full
   record.
3. **(c)** _Throttling — see 0031 §2._

**Consequences.** A leaked overlay read token exposes only the broadcast-safe
athlete fields. Both measures are additive and parity-free (the strip is a
server-side projection, the `identitySource` is infra config). No overlay
consumes `birthDate`/`notes`, so the narrower reader shape breaks nothing.

## 0023 — Backend IaC: AWS CDK (TypeScript) + LocalStack

**Accepted · 2026-07-01** · absorbs the former 0008 and 0020 · secrets: 0025

**Context.** The backend was on Serverless Framework v3: unmaintained (no
security fixes since early 2025), no Node 22 support, while v4 adds a mandatory
access key and a paid plan. The stack had never been deployed, so the move was
greenfield.

**Decision.** **AWS CDK v2 in TypeScript** for the IaC and **LocalStack** for
the local AWS data services. CDK because the whole repo is TypeScript: infra is
typed, testable, and can import the handlers' own `core/` modules, so
infra-vs-runtime drift is structural rather than hand-policed. Rejected:
Serverless v4 (license/cost), **AWS SAM** (hand-written YAML, and no local
runtime advantage over the harnesses below).

1. **One `infra/` CDK app, one backend stack.** Entry `infra/app.ts` + the
   `SlacklineTimerV1Stack` (`infra/slackline-stack.ts`, construct id
   `slackline-timer-v1` — the kebab-case id _is_ the CFN stack name): tables →
   photo CDN → `NodejsFunction` Lambdas → WebSocket relay → HTTP data plane.
   **One stack, not per-domain constructs**, because the functions need the WS
   stage's callback URL and the photo resources in their env. (The app also
   synthesizes the web stack in `eu-central-1` and the `us-east-1` billing stack
   ADR 0031 needs; neither splits the backend.) Both APIs are L2: `HttpApi` +
   `HttpLambdaAuthorizer` (SIMPLE responses, 60 s cache) and `WebSocketApi` +
   `WebSocketLambdaAuthorizer` (identity source per ADR 0022). **Per-resource
   grants** (`table.grantReadWriteData`, `bucket.grantPut`,
   `api.grantManageConnections`), per-function roles. Photos use
   `S3BucketOrigin.withOriginAccessControl`.

2. **Local dev: LocalStack (community) for data, in-process harnesses for the
   Lambdas.** One `localstack/localstack` container (`:4566`, `dynamodb,s3`);
   `core/aws/clients.ts` points at it under `IS_OFFLINE`. The relay + data-plane
   **handlers run in-process** via `scripts/localWsHarness.mjs` +
   `localHttpHarness.mjs` — the real, esbuild-bundled handlers, one
   implementation, no drift (the principle of the former ADR 0008). CDK has no
   local emulator, and LocalStack's WebSocket + `postToConnection` and
   Lambda-asset deploy need the **Pro** license. The shared offline env lives in
   `scripts/offlineEnv.mjs`; the HTTP harness route table mirrors the CDK
   routes, guarded by a boot smoke (`test/integration/localHttpHarness.int.test.ts`).
   **Photos offline** (the former ADR 0020's rule): the real `photoUpload` / read
   Lambdas run against the local bucket, and because CloudFront signing has no
   local analogue, the offline read returns the **direct, unsigned object URL**
   from a **public-read** local bucket — a contained `IS_OFFLINE` seam in
   `core/photoUrl.ts`, relaxing ADR 0005 for the throwaway dev container only.
   Rejected: a local-filesystem photo store + fake upload endpoint (an
   offline-only code path inside the Lambdas).

3. **Handler-level `IS_OFFLINE` branches only** (the local-dev dummy token,
   LocalStack endpoints); there is no framework config-accommodation layer.

**Consequences.** `cdk synth`/`deploy` need the CDK CLI, and the three SSM params
(`read-token-secret`, `photo-public-key`, `photo-private-key`) must exist before a
deploy into a fresh account. **Phase 2:** a LocalStack Pro license enables
`cdklocal deploy` of the full stack (native WS + Lambda), retiring the harnesses
to an optional fast-path.

## 0024 — WS resilience: unbounded jittered reconnect + an app-level keepalive ping

**Accepted · 2026-07-02**

**Context.** `useWS` reconnected with `reconnectAttempts: 10, reconnectInterval:
3000`; react-use-websocket 4.8.1 resets its retry counter only on a successful
open, so any continuous outage past ~30 s (venue Wi-Fi blip, AP roam, backend
redeploy) left every open page with a permanently CLOSED socket until a human
reloaded it — previews blank, `/stream/*` OBS overlays silently frozen **on
air**, control no longer relaying, and no `onReconnectStop` registered so the
give-up was invisible. Separately there was **no keepalive**: API Gateway drops
idle WS connections at 10 min, so quiet stretches between heats guaranteed
recurring drop/reconnect churn.

**Decision.**

1. **Never give up reconnecting.** `reconnectAttempts: Infinity` with capped
   exponential backoff + half-jitter: `wsReconnectDelay(n)` draws uniformly from
   `(cap/2, cap]`, `cap = min(1000·2ⁿ, 30 000)` — fast first retries, a 30 s
   steady state, and no reconnect stampede when one outage drops a whole room.
   `onReconnectStop` stays registered as a loud console tripwire; it is
   unreachable under Infinity, and the _visible_ "connection lost" surface is
   driven off `readyState` instead (which also covers a hypothetical give-up):
   control keeps the `ControlStatusHeader` banner, and previews + `/stream/*`
   overlays get `ConnectionLostBadge` — a corner "signal lost — reconnecting"
   plate after a 5 s grace (so routine token-refresh reconnects never flash on
   air), fed on overlays by `useStreamRefresh`'s now-returned `readyState`.
   **Chroma-safe:** the badge never paints over a chroma-keyed ground (`?bg=key/
magenta/green/blue` or the projector variants' chroma default) — the keyer
   would pass it through to the venue screen / broadcast; keyed rigs keep the
   stale state observable off-air (control header, `/admin/overlays`).
2. **App-level keepalive** (churn-free behaviour on air is worth ~3 relay lines
   over accepting the idle drop). Every open socket sends
   `{type: 'ping', sessionId}` every 8 min (`KeepaliveWSMessage`, outside the
   relayed unions); `messageHandler` swallows it before
   the membership/read-only checks — no DynamoDB lookup, no drop-log noise,
   never fanned out, so peers never see it. Read-only overlay connections ping
   too: the send itself resets API GW's idle timer regardless of relay policy.
   The library's built-in `heartbeat` was rejected: it sends a raw `'ping'`
   string (the relay would JSON.parse-fail) and its `timeout` closes the socket
   when no message _arrives_ — the relay never answers pings.

**Consequences.** A venue outage of any length now self-heals: each recovered
open re-runs the lazy token getter (fresh IdToken) and the `request_state`
recovery (ADR 0011), and quiet heats no longer churn through the 10-min idle
drop. The 2 h hard connection limit still applies and lands as one jittered
reconnect + recovery. The swallow branch, backoff shape, grace period, and
chroma guard are unit-tested; the outage/reconnect behaviour itself is driven by
the browser driver's `realtime-recovery` legs.

## 0025 — Secrets are SecureString SSM params fetched at runtime, never Lambda env values

**Accepted · 2026-07-02**

**Context.** ADR 0023 carried the secrets forward as the Serverless template had
them: the read-token HMAC secret and the CloudFront RSA **private key** were
plain SSM `String` params resolved at synth
(`StringParameter.valueForStringParameter`) and injected as plaintext env vars
into their consumers (authorizer, httpAuthorizer, createReadToken; athletes +
rankings for the RSA key). Exposure: unencrypted at rest in SSM, readable via
`lambda:GetFunctionConfiguration` / the console, surfaced as resolved CFN
parameters — against explicit AWS guidance, and the RSA key never rotates, so
one config-plane read is a permanent compromise. Just flipping the params to
SecureString is impossible: CFN **rejects** `ssm-secure` dynamic references in
Lambda `Environment` blocks.

**Decision.** SecureString + runtime fetch. Rejected: Secrets Manager (native
rotation + audit for ~$0.40/secret/month, overkill for a single-operator stack)
and accept-and-document (ruled out by the never-rotating key).

1. The two secrets are provisioned as **SecureString** under the default
   `aws/ssm` KMS key. The photo **public** key stays a plain String — not a
   secret, and it must resolve at deploy into the CloudFront `PublicKey`
   resource.
2. The stack injects only the parameter **name** (`READ_TOKEN_SECRET_PARAM` /
   `PHOTO_PRIVATE_KEY_PARAM`); `core/secrets.ts` fetches the decrypted value on
   first use (`GetParameter` with `WithDecryption`) and caches it for 10
   minutes (`SECRET_CACHE_TTL_MS`), so a rotation reaches warm containers
   without a redeploy, at one fetch per container per TTL. A fetch failure
   resolves `undefined` — every caller
   already denies/degrades on a missing secret — and is not cached, so a
   transient SSM error heals on the next invocation.
3. A direct env value (`READ_TOKEN_SECRET` / `PHOTO_PRIVATE_KEY`)
   short-circuits the fetch: the offline harnesses (`scripts/offlineEnv.mjs`)
   and unit tests keep injecting env directly and never touch SSM. Prod cannot
   regress into env injection unnoticed — the infra test pins that no function
   carries a `READ_TOKEN_SECRET`/`PHOTO_PRIVATE_KEY` env key.
4. IAM pairs with the least-privilege grants: `param.grantRead(fn)` per
   consumer only (the default `aws/ssm` key decrypts via-service, so no kms
   grant is needed); the infra test pins `ssm:GetParameter` to exactly the five
   consumers.

**Consequences.** One SSM round trip per secret per cold start (~10–50 ms,
cached thereafter) in the two authorizers and the three signing/minting
Lambdas; `photoUrlSignerFromEnv` became async. Secrets no longer appear in the
CFN template, function config, or console; rotating either secret is now a
`put-parameter` + waiting out container recycling (or a redeploy) instead of a
stack update.

## 0026 — Read-token revocation force-closes open overlay feeds

**Accepted · 2026-07-02** · the close primitive generalised by 0053

**Context.** ADR 0003 revokes read tokens by bumping the competition's
`tokenVersion`, but the version is only checked at WS `$connect` (and per HTTP
request). An overlay socket that connected before the bump keeps receiving the
live relay feed, and the keepalive (ADR 0024) keeps it alive up to API
Gateway's 2 h cap — so a live-on-air overlay carrying a leaked token would keep
updating.

**Decision.** On revoke, close the open reader sockets. The revoke route
(`POST …/revoke-read-tokens`) runs in the `competitions` Lambda, already a
`db_update` broadcaster with `WS_API_ENDPOINT` and the `ManageConnections`
grant. After the version bump it calls `disconnectSessionReaders(compId)`
(`core/broadcast.ts`), which closes the session's `readOnly` connections
(pruning a 410 like the fan-out does). The closed overlay reconnects with its
stale token and the `$connect` authorizer's `tokenVersion` check denies it.

**Consequences.** Revocation is instant on all planes. Best-effort: the version
bump persists first and a failure to close sockets only logs (the next
reconnect is still denied). Operator connections are untouched.

## 0027 — The Speedline control page owns lane timer state; loopback is no longer a delivery channel

**Accepted · 2026-07-03** · peers also apply the broadcasts (0038) · one socket
per page (0043)

**Context.** `SpeedlineControlPage` fed its lane clocks and Stop-button
enablement from its own messages **echoed back through AWS**. Three verified
costs: (a) Stop was dead until the round-trip after Start, and an own message
lost in a reconnect gap permanently diverged control and preview for the heat;
(b) six mirror refs kept a third copy of state purely to answer
`request_state`; (c) page-level gamepad handlers could not see lane running
state.

**Decision.** Lift lane timer state into the control page. The page holds one
`laneTimers` state (`{ startTime, stopTime }` per lane) plus `text`;
`runningTimerCount` and each lane's `SpeedlineLaneState` are _derived_ from it.
`StopwatchControl`/`Stopwatch` are presentational on control (a controlled
`laneState` prop drives the numeral and Stop enablement). The snapshot builder
and the gamepad/reset guards read the one source via a single `stateRef`. **The
relay contract is unchanged** — the page still broadcasts the same
`start`/`stop`/`reset`/`updateText`/… messages for peers.

**Consequences.** Correct, latency-free local state and single ownership. The
loopback's incidental delivery confirmation (the operator's clock advancing
proved the round-trip) is gone; peer delivery is surfaced by
`ControlStatusHeader`'s readyState instead. The Freestyle board followed in 0032.

## 0028 — A repeat DNF is deduped; DNF-after-finish corrects the saved Time

**Accepted · 2026-07-03, revised 2026-09-25**

**Context.** `recordFinish` has a hard per-lane lock: once a lane holds any
result this run it records nothing more (corrections route through
`editLaneTime`). `recordDnf` was unguarded, so a double tap POSTed a second DNF
Time. Copying the hard lock is wrong: **DNF-after-finish is a used correction
path** — an athlete finishes, then the operator marks DNF because they fell or
were disqualified.

**Decision.** `recordDnf` no-ops only when the lane **already holds a DNF this
run** (`laneResults.current[lane] === DNF_SENTINEL`). A lane holding a _time_
still accepts a DNF, and that correction **rewrites the saved Time to the
sentinel through the `editLaneTime` path** (`timeMs` is a non-key attribute, a
plain PUT) rather than POSTing a second row — a second row would leave the real
time in the field (`bestTimeByAthlete` ranks the faster one) and burn a second
qualification attempt. The attempt cap guards only the POST branch. The press
also freezes the lane's clock (`ControlPage.dnfLane`). `recordFinish` keeps its
hard lock — its late-stop case is a stale machine event, not an operator
correction.

**Consequences.** One row per attempt, ranked DNF, attempt count unchanged. Unit
cases pin the split (`useRaceRecorder.test.tsx`): repeat DNF = one write; DNF
after a recorded finish = a correction of that row.

## 0029 — The no-reference card homes adopt the v2 panel language

**Accepted · 2026-07-03, stroke weights revised 2026-07-23** · §2 moot since
0041 §3

**Context.** The `WinnerOverlay` / `RoundsSummaryOverlay` `Competitor` frames
have no dedicated LAAX reference art. They carried an older fixed 240×380 px
portrait while the VS panels adopted the v2 panel geometry (298.81×498.02
@1080p).

**Decision.**

1. **The v2 panel is the `Competitor` frame itself** (no per-overlay size
   overrides). Two forces: (a) the fixed px frame broke the "responsive, tuned
   for 1080p" rule — at a 4K browser-source the winner card rendered at half its
   intended frame share while its VS sibling scaled; (b) VS, winner and
   rounds-summary are one lower-third family a broadcast cuts across _within a
   single match_ — a card that changes size between cuts reads as a glitch.
   Density holds: the rounds-summary worst case (three cards + gaps ≈ 990 px)
   fits a 1920 frame. **Stroke weights:** the lower-third portrait frame strokes
   at **10 px @1080p** (`Competitor`'s `PANEL_EDGE`, decoupled from the shared
   token) to read at venue distance; the shared `overlayArt.strokeWidth` (VS box,
   plate border, bracket connectors) is **6 px**, because heavier strokes clot
   the dense bracket boxes.
2. _Compact bracket card stroke — moot: 0041 §3 removed the compact variant._

**Consequences.** One on-air card language across every stream surface; the
winner/rounds-summary cards scale with capture resolution.

## 0030 — No DynamoDB secondary index; the key design already indexes the hot paths

**Accepted · 2026-07-04**

**Context.** Both single tables are plain `PK`+`SK` with no GSI/LSI
(`infra/slackline-stack.ts` `defineTables`). The question was whether the
competition table needs one (an `athleteId`/`id` GSI the candidate), given the
list-then-filter paths in `core/competitionDb.ts` (`athleteHasReferences`,
`findTimeById`/`findScoreById`/`findMatchById`) that read a whole `COMP#<compId>`
partition. Evaluated analytically: the numbers are decisive without a harness.

**Decision.** Add **no** secondary index to either table.

1. **`compId` needs no index — it _is_ the partition key.** Every API path is
   comp-scoped, so `PK = COMP#<compId>` is always known; that lookup is a hash
   jump to the partition, the native primary-key index. The SK front-loads
   `round`, so the hot reads (rankings, overlays, `listTimes/Scores/Matches` by
   round) are native `begins_with` range reads, not scans.
2. **The busiest paths are already index-optimal.** The `Score` upsert resolves
   by `getScore(compId, round, athleteId)` — a **direct `GetItem`**, because the
   SK _is_ the `(round, athleteId)` identity. The timer save-on-stop is a plain
   `PutItem`. Neither scans.
3. **The only non-native path is cold and cheap.** `find*ById` /
   `athleteHasReferences` list-then-filter because the surrogate `id` (and
   `athleteId`) aren't an SK prefix — but these run only on manual single-record
   admin edit/delete, over a partition a full LAAX-scale event fills to
   ~750 items / ≤300 KB, i.e. one ≤1 MB Query page, single-digit ms, sub-cent.
   The partition also lives ≤10 days then the read window closes
   (`core/eventWindow.ts`), so it never accumulates across events.
4. **A GSI would tax the hottest write to speed up the coldest read.** An `id`
   GSI projects into every `Time` write — the timer console POSTs a `Time` on
   _every lane stop_, the highest-frequency write on a race day — to accelerate a
   human-paced admin lookup. Net loss.

**Consequences.** No schema/infra change. The one trigger that reopens this:
`find*ById`'s single-prefix list needing pagination, which only happens past a
~1 MB partition (~2,500+ Times) — far beyond a real event. An `athleteId` GSI is
then the concrete candidate.

## 0031 — AWS cost/abuse guardrail posture: gateway throttling + concurrency caps + Budgets backstop; on-demand kept; WAF on CloudFront only, off by default

**Accepted · 2026-07-06, revised 2026-10-06**

**Context.** The backend (`slackline-timer-v1`, eu-central-2) and web stack (`slackline-timer-v1-web`, eu-central-1) are publicly reachable on one paying AWS account. Both APIs front a custom Lambda authorizer that does real work (DynamoDB `getCompetition`, JWKS/HMAC verify) on _every_ request, so a flood bills authorizer Lambda + DynamoDB reads before the deny. Already bounded: the presigned-POST photo path (its `content-length-range`, content-type and 300 s TTL bounds ARE the abuse ceiling, operator-only), Lambda memory (128 MB floor), and log retention (30 days). The app is small, single-operator and event-shaped (≤10-day windows), so the target is a hard cost ceiling + early warning, not enterprise DDoS defence.

**Decision.**

1. **Budgets, billing alarm and operational alarms.** An in-stack `CfnBudget` (**US$55 monthly**, ≈ €50 — Budgets rejects EUR on this account; 50/80/100 % actual + forecast) and a us-east-1 `EstimatedCharges` alarm at **$25** (warns before the Budget; us-east-1 is the only region publishing it), both → SNS email to the **`billingAlertEmail`** deploy input (never committed). Five CloudWatch alarms in the backend stack on an eu-central-2 SNS topic: messageHandler throttles and errors, summed authorizer throttles, HTTP API 5xx, and relay + authorizer log ingest > 1 GiB/h (the log-cost early warning).
2. **Gateway throttling.** HTTP: every route carries its own `RouteSettings` bucket by class — writes 10/20, overlay/admin reads 30/60, roster entry 5/10, one-click admin actions 2/5 — so a flood on one route cannot drain the time/score writes; the 20/40 stage default meters only unmatched requests. Sizes are first estimates, re-sized from observed 429 counts ([`deploy.md`](./deploy.md) §6.2). WS stage: **2000 rps / 2000 burst**, just under the 2500 rps account cap — the same bucket meters the **outbound `PostToConnection` fan-out**, so a smaller one 429-dropped fan-out in a reconnect storm (HWC 2026: a 500/1000 bucket lost 59 of 67 posts for ~6 s). The code-side storm bound is separate: `FANOUT_CONCURRENCY` + the 429/5xx retry in `core/broadcast.ts` and the ADR 0050 `request_state` damping. Per-principal usage plans stay declined (their ops cost against an authenticated, comp-scoped, short-lived credential).
3. **`reservedConcurrentExecutions` caps** — each both a spend/blast-radius ceiling and a guaranteed floor. The two authorizers **50** each; the five entity writers **25** each; `messageHandler` **100** (the only broadcaster that fans out to the whole room — sharing the writers' 25 Lambda-throttled ~3.3k inbound frames in a 241-connection room at HWC 2026). Total reserved 325 of the 1000 pool (AWS requires ≥100 unreserved; a new account's pool of 10 cannot reserve anything until Service Quotas raises it).
4. **DynamoDB stays on-demand** (`PAY_PER_REQUEST`); cost exposure is capped by Budgets/throttling/concurrency, not a provisioned ceiling that would throttle a legitimate race-day burst (ADR 0030).
5. **AWS WAF on the web CloudFront distribution only, off by default.** A rate-based WebACL (per-IP limit + `AWSManagedRulesCommonRuleSet`, rules in `server/infra/waf.ts`) rides the us-east-1 billing stack behind a default-false `WafEnabled` parameter (CloudFront-scoped WAF must live there) and the web stack attaches it via a default-empty `WafWebAclArn` parameter — no standing cost until an observed abuse event; enable steps in [`deploy.md`](./deploy.md) §6. WAF cannot attach to HTTP or WebSocket APIs (REST APIs only), so the backend stack carries no `AWS::WAFv2::*` resource; API-level WAF needs a CloudFront edge in front of the HTTP API (a future ADR).

**Consequences.** A hard cost ceiling and early warning at near-zero standing cost. Every control is pinned by `test/infra/slackline-stack.test.ts`, its sizes living in `server/infra/{billing-stack,waf,slackline-stack}.ts`. This ADR bounds **cost/abuse**; **relay resilience under a reconnect storm** is code-side: bounded fan-out concurrency + 429/5xx retry + a module-scoped `PostToConnection` client cached per endpoint for the container's life (`core/broadcast.ts`). A per-fan-out client re-resolves the `@connections` hostname on every invocation, and under a storm the parallel `getaddrinfo` lookups throw `EBUSY`, which the retry treats as non-retryable — HWC 2026 lost 24.6k posts that way in one 30-min burst. Reopens if an abuse event forces WAF on, or event scale outgrows the throttle/concurrency numbers.

## 0032 — Freestyle battle orchestration is a hand-rolled control-page state machine

**Accepted · 2026-07-06** · the break model it first encoded is replaced by 0036

**Context.** The Freestyle control board is a hierarchical state machine
(armed → running → break → resume, per-athlete budgets, the end-game, time-out),
but its state was smeared across three layers — the page, each
`CountdownControl`, and each `Countdown` — reconciled only by round-tripping the
control's own messages through the AWS relay. That echo-as-coordination-bus is
the antipattern ADR 0027 removed for Speedline.

**Decision.**

1. **Freestyle-only.** One hand-rolled reducer owned by the Freestyle control
   page (`app/util/battleMachine.ts`) holds the cross-lane battle/break state and
   pushes derived per-lane props down to a presentational `CountdownControl`;
   gamepad actions dispatch to it; effects are data; its state is the
   `request_state` snapshot source. **The relay contract is unchanged** — the
   page still broadcasts the same messages to peers.
2. **No xstate.** The machine is small (≈4 states × 2 lanes) and the rules are
   pure helpers (`breakState.ts`); a statechart library would add a runtime
   dependency and an idiom foreign to the rest of the codebase for no
   proportionate gain.
3. **Speedline excluded.** ADR 0027 already gave it one derived source; its only
   remaining machine is the linear start-light sequence in `useStartSignalTimer`
   (no hierarchy, no cross-lane coordination).
4. **Per-athlete active budgets are first-class reducer state** (ADR 0019 §1).

**Consequences.** Single ownership of the battle state, latency-free local
buttons, gamepad handlers that see real state — the Freestyle analogue of 0027. The reducer transitions are unit-tested; the realtime fan-out is covered
by the `freestyle-battle` driver scenario.

## 0033 — Control-page match dropdown filters strictly by round; the confirm guards the Round selector

**Accepted · 2026-07-09** · generalised to Gender and the athlete pickers by 0042

**Context.** On both control pages the operator picks a round + gender, then a match — but the match dropdown listed every round's matches, and selecting one silently overwrote the chosen round. The request asked for a round filter on the dropdown **and** a confirm before a match selection changes the round — but if the dropdown only lists the current round's matches, that confirm could never fire. Weighed: strict filter + confirm on the Round selector; soft filter with an "other rounds" group + confirm on match-select; strict filter with silent clear, no confirm.

**Decision.** **Option 1 — strict filter, confirm on the Round selector.** The match dropdown always shows only the current round's matches (client-side `m.round === round`). The confirm relocates to the **Round** control, the only event that can actually orphan a selection: if a match is selected and the operator changes the round, prompt "a match is selected for {oldRound} — change the round and clear it?" — _yes_ switches the round and clears the match plus its cascaded state (lane/player athlete selects, best-of-3 series / score accumulator), _no_ reverts the round select. Round becomes the single source of the match list, so a match selection can never surprise the round. Option 2 (soft filter + confirm-on-select) was rejected as adding an "all rounds" affordance the ask never specified; option 3 (silent clear) as dropping the "are you sure" safety the request explicitly wants.

**Consequences.** Web-only, display + local state — no relay/protocol, server, or entity change. Both recorder hooks (`useRaceRecorder`, `useScoreRecorder`) own the filter and the confirm (API in 0042 §2); the confirm is an MUI dialog. The Round dropdown keeps its manual-recording role (stamping round on match-less records).

## 0034 — The component layer ("micro templates"): token-access lint, three-value context, no-`sx`-on-leaves, unified overlay scaling

**Accepted · 2026-07-09**

**Context.** The design-token substrate is single-sourced and parity-tested, but
the **visual rendering of recurring domain concepts** was not: three time
formatters, the broadcast protection-halo text-shadow copied into several
displays, `refVw`/`refVh` copied per overlay beside others on fixed `rem`, the
athlete name split reimplemented inline, two flag components, plate chrome
re-declared across overlays, three corner status badges, and two
interchangeable token-access styles (the `colors`/`fonts` import vs raw
`var(--tl-*)`). ESLint had no off-token rule. The research and the duplication
survey are in `design-system/component-layer.md`.

**Decision.** Keep the token substrate as-is (`tokens.ts` + `tokens.css` + parity
test; **no** `CssVarsProvider` — experimental, and not required).

1. **Token access is a lint rule.** Inside a React/MUI tree, reach tokens
   through the theme (`theme.palette` / imported `colors`); `var(--tl-*)` only
   in genuinely non-React CSS/SVG/canvas seams. A `no-restricted-syntax` rule
   flags `var(--tl-` in `.tsx` outside an allow-list.
2. **The `context` prop vocabulary is exactly `"admin" | "control" |
"broadcast"`.** A chroma-vs-solid distinction is knowable at runtime from
   `?bg=` (`overlayBg.ts` `isChromaBackground()`), so it doesn't fork the enum.
3. **No `sx` on templated leaf concepts; `sx` allowed on containers.** Leaves
   (`Numeral`, `ElapsedTime`, `AthleteName`, `RankBadge`, `FlagRow`,
   `ResultText`) accept no `sx`/`style`/`className` — gaps surface as new
   variants, not local overrides; containers (`Plate`, `Box`, overlay shells) do.
4. **Overlay scaling is the vw/vh helper** (`app/util/overlayScale.ts`). OBS
   captures at 1920×1080 — the reference frame the `refVw`/`refVh` math is keyed
   to — so every overlay sizes off it, none in fixed `rem`.
5. **No component gallery.** No Storybook/Ladle; `doc/dev/design-system/index.html`
   stays the visual reference.
6. **Lint only the clear-cut rules**: the **hex-literal ban** in `.tsx` and the
   token-access rule (§1), allow-listing `tokens.ts`/`tokens.css`/`overlayBg.ts`.
   A "use the component" rule only where one canonical component exists and it
   lints cleanly; no broad heuristic rules (all inline `textShadow`, time-format
   detection).
7. **`AthleteName` is one component with a `sizing="fixed" | "cqh"` prop**, not
   a sibling per unit.

**Consequences.** Promotion to a micro-template follows the rule-of-three /
formatter-first guidance in `component-layer.md`; recipes (`VsOverlay`,
`RankingsOverlay`, admin tables) stay recipes until a second surface needs them.
Each leaf wraps an existing `app/util` formatter.

## 0035 — Speed false starts: per-lane attribution as session state, a false start never stops the run, software advises the consequence

**Accepted · 2026-07-13** (LAAX rules S2–S4)

**Context.** The control page had one "False Start" button that stopped **both** lanes and flashed "FALSE START". The LAAX rules need more: a false start is attributed to **one** athlete/lane; in qualification a **second** false start (same attempt) fails the attempt (no time), in the finals a second by the same athlete **forfeits the round** to the opponent, and two false starts (both lanes) rerun. Crucially (S4) a false start must **not** stop the live run — the run finishes and the head judge decides on video review. The open modelling choices were where the FS state lives, how the buttons split, and how it reaches overlays.

**Decision.** (a) **State home:** a new pure `app/util/falseStartRules.ts` (capped `FsCount = 0|1|2`, `flagFalseStart`/`shouldRecordTime`/`fsCountsAfterStart`/`deriveFsOutcome`) + session state in `useRaceRecorder` (`fsCounts`, a `runWins` sibling — session-only, **not** persisted on `Time`), rejecting a page reducer (zero shared transitions with the lane timers) and an FS marker on `Time` (rankings/advancement never read it; FS#2 records no Time, so absence _is_ the record — a control reload mid-attempt loses the flag, re-flagging is one tap). "Attempt" (S2) and "round" (S3) are the same unit — one run — so one scoping rule serves both: counters are per-lane per-attempt, survive `reset`/void/rerun, and clear when the attempt closes with an accepted result (a per-lane `attemptClosed` ref consumed at the next start) or the attempt context changes (lane-athlete change, match select/clear, series reset, confirmed round change). (b) **Buttons:** the single phase-dependent button splits into a **pre-GO-only "Abort Start"** (sends `updateText 'START ABORTED'`, resets the lights, **no lane stop** — S4) plus **two always-armed per-lane FS flags** (a jump is flagged during the lights but may be confirmed on video after the run; pad map in [`buzzer-hardware.md`](./buzzer-hardware.md)). `recordFinish` skips both the Time POST and the lane-result on a lane's 2nd FS, so a run can never auto-tally to the offender — the finals award stays an operator tap (`awardRunTo`, factored with `voidRun` over a shared `discardRunTimes`). Software advises via `deriveFsOutcome` (`rerun-round`/`round-to-opponent`/`rerun-start`/`result-stands`/`awaiting-finish`); the head judge decides (the `deriveFreestyleMatchWinner` house pattern). The 2-vs-1 both-flagged case reruns (a forfeit needs one clean lane) — pinned in the outcome table. (c) **Wire:** `LiveSelection.falseStarts` + a `SpeedlineSnapshot.falseStarts` field (the ADR 0017 §4 route — overlays get it free, snapshot recovery reconstructs a flagged lane on reconnect). **Web-only union change, relay opaque; no server/parity change.**

**Consequences.** The preview/broadcast grows a lane-scoped flashing "FALSE START" / "2ND FALSE START" badge (alert only on a count _increase_, since the selection re-pushes on every OPEN). The console grows a clearable per-lane FS chip + a match-scoped advisory strip that folds in the void/award one-taps. There is no all-lanes stop; `stop` is lane-only (`1 | 2`). Coverage: `falseStartRules.test.ts` (the full `deriveFsOutcome` table incl. the 2-vs-1 precedence) and `useRaceRecorder.test.tsx` (FS#2 records nothing / never tallies, counters survive reset+void and clear on context change). A durable jury record of tolerated first false starts stays an open owner question — a later additive `Time.falseStart?: boolean` slots in without disturbing this session-only design.

## 0036 — Freestyle board: explicit Quali/Battle modes; the battle break countdown retires for a judge-facing pause count-up

**Accepted · 2026-07-19** · §6's confirm replaced by locks (0046 §2)

**Context.** Field practice contradicted two Freestyle board models.
(1) **Mode inference:** quali-vs-battle was derived from the athlete selection
and the board always rendered two lanes — but qualification runs one athlete at
a time, so a quali operator faced a dead lane and an implicit mode they could
not see or set. (2) **The battle break:** ADR 0019 modelled the gap between
battle turns as an enforced 30 s count-DOWN auto-starting the next performer. In
practice the judges pace the changeover themselves; what they need is a
**count-UP** of how long the pause has lasted. (This is not the former 0018's
dead-time _broadcast channel_: it is judge-facing, control-local, unrelayed.)

**Decision.**

1. **Mode is an explicit Quali/Battle toggle** on the Freestyle control board —
   not athlete-count inference (invisible, and wrong the moment an operator
   pre-selects two quali athletes), not round-driven (the round selector must
   not force the board shape). **Quali renders a single athlete selection + a
   single timer**; battle renders the two-lane board. Best trick (battles only,
   rule F6) and the match selector are battle-only surfaces; the warm-up
   channel is mode-independent.
2. **Battle has no break clock.** STOP (fall) / TIMEOUT freeze or finish the lane
   (persistent budgets, horn at run-zero — F7), no `start_break` is sent and
   nothing auto-resumes. A **control-local pause count-up** (`pauseStartedAt`,
   `PauseClock`) anchors at every turn end while a next turn is still possible
   and clears on the next Start/Reset — judge information only, **never relayed,
   not in the snapshot**. A control-page reload during a pause loses it;
   accepted.
3. **The quali advisory break stays**: Take-break, the `MAX_BREAKS = 2`
   allowance, the `config.freestyle.breakMs` count-down, hold-at-zero for a
   manual Start, early Start cancels (ADR 0019 §2). The break machinery is
   **quali-only and advisory-only**: no `enforced` flag in the machine, the
   `start_break` payload, the snapshot, or the `Countdown` render.
4. **Deleted:** the enforced-break routing and break-zero auto-resume
   (`nextPerformer`, `shouldAutoResume`) and the athlete-count mode derivation.
5. **The preview/broadcast collapses to a single centred hero in quali**, driven
   by an explicit `LiveSelection.freestyleMode` on the relayed selection rather
   than inferred from a missing athlete 2 (re-pushed on every OPEN, so late
   joiners recover it free).
6. **Mode and format are one input.** The Quali/Battle toggle at the top of the
   Setup strip applies its format timings (`FREESTYLE_FORMAT_PRESETS`, keyed by
   mode: quali 120 s run / 300 s warm-up, battle 150 / 420) behind the board
   locks of 0046 §2; the manual second-fields stay as the fine-tune. The mode
   also owns the **Round vocabulary** (`roundsForMode` / `defaultRoundForMode`
   in `app/util/rounds.ts`): quali = test + qualification, battle = test + the
   playoff rounds, and a mode switch normalizes an out-of-mode round through
   `requestRound` (the 0033 confirm when a match is selected). The selection
   panel keeps an out-of-mode current round listed — a cancelled normalization
   or a peer mirror can leave one. This is mode→round coupling only; §1's
   rejection of round-driven board shape stands.

**Consequences.** `battleMachine` loses the enforced routing and gains the
`pauseStartedAt` anchor; the board shows its mode. LAAX F5's "auto-resume within
~10 s" is operator practice (judges control the changeover); F2 (quali breaks)
is met. Web-only union change; no server/parity change.

## 0037 — One-button advance: a single buzzer/Space press steps the Freestyle board through its sequence

**Accepted · 2026-07-19** · §1's third trigger and shared block predicate: 0046 §1

**Context.** The reference tool (AugustinMoinat/FreestyleTimer) is driven by
**one key**: Space toggles run↔break in quali, and in battle alternates
stop-current / start-next. Our board required per-lane button hunting — slow
and error-prone for a single operator with a physical buzzer. ADR 0036 deleted
the enforced-break **automation**, but the operator still needs to know which
lane goes next _when they press_.

**Decision.**

1. **One ADVANCE decision, several triggers.** Keyboard Space, one pad button
   (`ADVANCE_BUTTON` = 10 in `app/util/buzzer.ts` — 0–9 are the two handsets'
   per-athlete buttons; layout in [`buzzer-hardware.md`](./buzzer-hardware.md)),
   and the on-screen TALLY plate (0046 §1). The pure router
   `app/util/advanceRoute.ts` (`advanceRoute` → `advanceLabel`) decides which
   machine and which event a press dispatches, or returns an explicit
   `{ kind: 'noop', reason }` — so the board renders the same decision the press
   will dispatch. The per-lane buttons stay as the manual override; warm-up
   stays outside the cycle.
2. **Battle cycle:** a running lane → that lane's STOP (turn end; the 0036 pause
   count-up anchors); nothing running → START the **advance target** = the other
   lane than the one that last ran if not `finished`, else the same lane if not
   `finished`, else no-op (both spent = battle over). First press starts lane 1.
   While the best-trick series is armed, ADVANCE routes there instead: no try open
   → `START_TRY(currentTurn)`, try open → `END_TRY`.
3. **Quali cycle:** idle → START; running → TAKE_BREAK if allowance remains, else
   **no-op** (a press never kills a run — Stop stays a deliberate manual act);
   onBreak / hold-at-zero → START (the early-start cancel); finished → no-op
   (Reset stays manual).
4. **This does not reopen 0036's no-auto-resume:** nothing fires on a timer edge
   — every transition is a human press. `advanceTarget` is a pure _suggestion_
   consumed only by the press and the board's "Next:" hint; the battle store
   keeps `lastRan: PlayerId | null` to derive it.
5. **Next-up reaches the audience.** The battle athlete display
   (`/freestyle/athletes` + `/stream/athletes-freestyle`) shows "NEXT UP: <name>"
   during the changeover pause, from an additive optional `LiveSelection.nextUp`
   (battle-only, null while a lane runs) whose one source is the board's
   `advanceTarget`. The display never re-derives next-up from replayed timer
   messages.

**Consequences.** Cycle-table tests cover both modes in `advanceRoute`; the two
reducers stay independent. The pad index is one constant pending the venue
buzzer — a buzzer presenting as pad button 0 collides with athlete 1's Start and
needs that mapping re-homed first. Web-only union change; no server/parity
change.

## 0038 — Control panels are mirroring peers: any panel may act, writes bind to local operator actions

**Accepted · 2026-07-19, §4 hardened through 2026-10-07** · §3 retired by 0043 ·
the best-trick series rev: 0049

**Context.** 0011/0027 assumed exactly one control page per session. A second
open panel (a backup operator, a second device, a leftover tab) silently
diverged: its buttons derived from its own idle state while a race ran on the
other panel, it could not stop that race, both panels answered `request_state`
with disagreeing snapshots, and both re-pushed `updateSelection` /
`updateLaneNames` from their own recorder — fighting over what the overlays
show.

**Decision.** Control pages are mirroring peers, all equally able to act:

1. **Mirror, don't own exclusively.** A control page applies incoming peer
   timer messages (Speedline `start`/`stop`/`reset`/`updateText`/
   `updateSignalPhase`; the Freestyle countdown family), `updatePreview` and
   `updateSelection` into its own state, and sends `request_state` on open — the
   0011 catch-up, including the live-beats-snapshot guard and the cross-mode
   snapshot drop. Freestyle applies them as a dedicated `PEER_*` reducer event
   family: wire values are the truth, guards invert to last-writer-wins, and a
   `PEER_*` event never emits a `ws` effect (the drain can't re-broadcast).
   Audio follows 0046 §5.
2. **Writes bind to local operator actions.** A peer-applied event NEVER writes
   to the data plane (no Time/Score POST, no Match winner PUT): the panel where
   the operator acted does the write, so every write has exactly one author.
   That panel MAY delete its own row when a peer withdraws the lane it recorded
   (`notePeerResume`) — the `timeId` lives only in its POST reply, so no other
   panel can. A mirror learns of a peer's save from the write Lambda's
   `db_update` (0006): `useControlSession` invalidates the entity's keys per
   frame and every branch once per OPEN. The Speedline lane strip derives its
   read-only "Awaiting save · other panel" / "Saved <t> · other panel" chip from
   the persisted row matched on the relayed start and stop epochs exactly
   (`raceTime.peerSavedTime`), so the mirror never claims a save the server did
   not accept. Corrections, retry, move and void stay on the posting panel; the
   mirror's Void is locked when only a peer recorded the run.
3. _Self-echo filtering — retired by 0043 (one socket per page; the relay never
   returns a sender's own frame). `senderId` stays on the envelope as §4's
   tiebreak._
4. **Conflicts are last-writer-wins; the selection carries a stamp.** Timer
   messages carry epochs and converge on wall-clock truth, and applying
   `updatePreview` or a `state_snapshot` never re-broadcasts. The selection
   re-pushes on every value-changing application (the push cannot tell a local
   edit from a mirrored one), so two edits crossing in flight would oscillate
   forever; `updateSelection` therefore carries a stamp, ranked by
   `acceptSelectionStamp` (`app/util/selectionLww.ts`), which every consumer —
   panels, `useStreamRefresh`, the timer displays — applies, since fan-out
   arrival order is not send order:
   - **`seq`** is minted per local edit: wall-clock anchored, Lamport-bumped past
     everything seen. Higher `seq` wins.
   - At equal `seq`, an authoritative frame beats an **`echo: true`** frame — a
     re-statement of an adopted value carrying the stamp it adopted, which must
     lose every tie. Echo-vs-echo and authority-vs-authority fall back to
     `senderId`. Unstamped frames apply unconditionally.
   - **A mirror's re-push forwards the stamp it accepted**, marked `echo`, so it
     can only tie the author and loses. Any mirrored frame (`peerEventKind`)
     arms the forward, one-shot. It is causal: the arm records the selection
     signature held when the frame landed, and the push forwards only for a
     value that differs from it — an equal value is the operator's own edit and
     mints fresh authority. The `request_state` answer is likewise an echo.
     Neither overwrites the panel's own stored stamp (`selectionStampRef`).
   - **A joiner's selection is presumption until it has seen the room's**:
     until it accepts an incoming stamp (`stampAnchoredRef`), its mints are
     Lamport-only (`prev + 1` from 0), which any live peer drops, while a fresh
     room still converges on `seq` + `senderId`. Load-bearing for `PEER_HINT`
     (0046 §4).
   - **A mirrored best-trick series dies with its context:** `PEER_CONTEXT` drops
     it silently (a mirrored `reset_countdown(0)` would freeze the acting panel's
     clock), and the `PEER_SELECTION` in the same frame re-arms it when the phase
     survived — so the unordered clock frames of one event cannot re-arm a series
     under a context the board has left.

   Rejected, not to be relitigated: a leader/follower lock (blocks the
   backup-operator use case and needs leader election over a stateless relay);
   carrying the tally on a single channel (a lost frame becomes a clock that
   never starts); suppressing the mirror's echo (silences the divergence report;
   the ranking fixes `runWins`, `falseStarts`, `nextUp` and `freestyleMode` at
   once). The `senderId` order is a test dimension: the two-panel convergence
   simulation runs `describe.each` over both id orders.

**Consequences.** A second panel's buttons stay true, and either panel can stop,
reset or abort a heat the other started. Accepted risks: an RTT-window race on
simultaneous conflicting actions, and a selection mistake propagates to every
panel. Everything here is web-only and additive on the envelope; the relay
stays opaque.

## 0039 — Freestyle score values: no imposed judging resolution, float noise normalized at the formula boundary, 2-decimal display

**Accepted · 2026-07-19**

**Context.** Freestyle score values are IEEE 754 doubles end-to-end (JS has one
number type; DynamoDB stores exact decimals wider than a double — nothing to
widen). But `computeOverall` is plain float addition, so decimal inputs produce
binary-representation noise (`8.1+7.2+6.3+5.4−0.3 → 26.700000000000003`) that
is **stored** as the overall, **rendered raw** on the admin ScoresPage /
freestyle-rankings rows / the console's computed-overall preview, and — the
correctness problem — **compared with `===`** in `deriveFreestyleMatchWinner`'s
tie detection and by the server ranking sort: two mathematically equal overalls
built from different component mixes can differ by ~1e-14, silently declaring a
battle winner (or skipping the judged-component ranking tiebreak) off
representation noise. Display was also inconsistent: overlays `toFixed(1)`,
admin/console raw.

**Decision.**

1. **No judging resolution is imposed** (owner call). Judges may enter any
   decimal; components and an explicit `overall` override are stored exactly as
   entered. Rejected: rounding scores to a fixed step (tenths/hundredths) —
   quarter-point entries are real and must not be distorted.
2. **Normalize noise, not values.** `computeOverall` (both parity-guarded
   copies) rounds its result to **6 decimals** — orders of magnitude finer than
   any human judged input, orders coarser than the ≤1e-12 binary noise at
   overall magnitudes (max 120) — so equal sums become bit-identical without
   touching entered precision. The server's `validateScoreInput` normalizes an
   explicit `overall` the same way; tie/winner comparison compares normalized
   values.
3. **Display is 2 decimals everywhere** via one shared formatter
   (`app/util/resultLabel.ts`): overlays (through `freestyleResultLabel`, which
   the H2R bridge inherits), admin tables, and the console previews. The
   `combined` standings figure stays `toFixed(1)` — it is a **rank average**
   (steps of 0.5), not a judged score.

**Consequences.** Exact-tie detection and the difficulty-first ranking tiebreak
fire on mathematical equality, not float luck; no migration (prod holds zero
Scores, local re-seeds). The 6-decimal constant and the formatter are the two
new invariants; both live beside the formula they guard and ride the existing
web↔server parity test.

## 0040 — The freestyle Score field `composition` is renamed `combo`, hard, with no back-compat

**Accepted · 2026-07-19**

**Context.** The Score's second judged component was `composition` in every
type/API/DB field — legacy timertimer vocabulary. The LAAX 2026 rules (F8) call
it **Combo**, and the UI had half-renamed: admin table headers and the console
label said "Combo"/"Compo" while `ScoreForm` said "Composition" and the
wire/storage field stayed `composition` — a standing translation layer in every
head that touched scoring.

**Decision.** Rename the field **`composition` → `combo`** everywhere in one
atomic commit: web+server types (`Score`/`ScoreInput`, `computeOverall`,
`SCORE_COMPONENT_MAX`, `validateScoreInput`), the stored DynamoDB attribute
(`core/mappers.ts`), the ranking tiebreak (`JUDGED_TIEBREAK` — priority order
unchanged: difficulty → combo → style → bestTrick), all labels ("Composition" →
"Combo", console "Compo" → "Combo"), seed scripts/fixtures, the driver, and the
docs. **No dual-read aliasing, no DDB migration**: prod held zero Score
records, local data is re-seedable, and the API field's only consumers are
this repo. Rejected: back-compat aliasing — a permanent tax to protect data
that does not exist.

**Consequences.** Code, API, storage, and rules vocabulary agree; the parity
tests pin both copies. Pre-rename **local** rows read `combo: undefined` —
re-seed (`db:seed`) rather than alias.

## 0041 — Overlay owner calls resolved: idle signal goes dark, idle digits get the footage halo, the compact bracket variant retires, "SMALL FINAL" stays

**Accepted · 2026-07-20** (owner calls from the overlay HD review)

**Context.** Three overlay owner's calls were open: (1) the idle
`/stream/timer*` `StartSignal` paints both bulbs red indefinitely (the
documented "armed standby"), which on air reads as an error/recording indicator
and collides with the abort colour language; (2) idle timer digits carry no
footage scrim and can vanish keyed over dark footage ("idle is sparse by
design" was the standing choice); (3) the compact bracket cards' deliberate
photo-lessness reads as failed image loads; plus the open vocabulary question whether the
bracket caption keeps the rules' "SMALL FINAL" or renames to "3RD PLACE MATCH".

**Decision.**

1. **Idle signal goes dark.** Phase 0 renders unlit bulbs; red arms only from
   `PRE_BEEP_PHASE`. The shared `StartSignal` serves preview and broadcast
   alike — one behaviour, no variant fork. "Armed standby" is retired.
2. **Idle digits get the standard `overlayTextShadow` footage halo** in the
   shared timer displays ("idle is sparse" stays for layout, not legibility).
3. **The compact bracket variant retires.** The owner's condition was "keep
   only if SVG source art exists"; the delivered masters cover **Profile** and
   **Name** brackets only (the client-delivered LAAX vector masters, which are
   not part of this repository — see design-system §7), so `?variant=compact` and
   `CompactAthleteCard` are removed and cleaned up rather than redesigned.
4. **"SMALL FINAL" stays** — the rules' vocabulary wins over a viewer-jargon
   rename.

**Consequences.** Phase 0 renders `race.idle` bulbs; the shared displays carry
`overlayTextShadow`; the bracket ships the Profile and Name variants only.
Future reviews must not re-file: red idle bulbs, the sparse idle digits, the
compact-card fill, or the caption rename.

## 0042 — Control selection filters cascade Round → Gender → Match → Athletes; the gender select joins the ADR 0033 confirm

**Accepted · 2026-07-20** (operator request)

**Context.** The 2026-07-20 operator review asked the Speed + Freestyle control
selection panels to filter their dropdowns as early as possible: each choice
narrows the following dropdowns, and with a match selected only its related
options remain selectable. Round already narrowed the match list behind the
ADR 0033 confirm and gender scoped the match fetch, but the athlete pickers
always listed the whole pool — and a gender change with a match selected
silently stranded the selection (`selectedMatchId` survives the gender-scoped
refetch, so the label degrades to the raw id and winner PUTs silently no-op).

**Decision.** The cascade order is **Round → Gender → Match → Athletes**, one
rule in two directions, generalizing ADR 0033:

1. **Below a choice, option lists narrow strictly.** Gender narrows the athlete
   pickers to `selectedGender` athletes; a selected match narrows them further
   to its two assigned athletes (+ "— not recording —", so a lane opt-out and a
   manual swap stay possible; a TBD slot isn't listed). One pure shared helper,
   `app/util/athleteOptions.ts`, feeds both panels and always keeps the current
   pick listed even off-filter (peer-mirrored selections must show what will be
   recorded — the `roundOptions` pattern).
2. **Above a selected match, changes are confirm-guarded.** The gender select
   rides the same confirm as the round: `pendingRound` generalized to one
   discriminated `pendingChange` union (`{ kind: 'round' } | { kind: 'gender' }`
   — the two pendings can't coexist) with `requestRound` / `requestGender` /
   `confirmPendingChange` / `cancelPendingChange` on both recorder hooks.
   `setSelectedGender` left the hooks' public API (the guard is the only door);
   the peer path (`applySelection`, ADR 0038) still sets directly — wire values
   are the truth and bypass local confirms. A match-less gender change applies
   immediately and clears the now-off-filter athlete picks (speed also drops
   the FS counters — a new attempt context, as with `setLaneAthlete`).

**Consequences.** Web-only, display + local state — no relay/protocol, server,
or entity change. Touches both recorder hooks and both selection panels; the
hook/panel suites pin the gender guard and both narrowings, and
`athleteOptions` is table-tested. An off-bracket run with a match selected now
requires clearing the match first (the narrowing is the point of the request).

## 0043 — Control pages open one relay socket; the sender/receiver pair retires

**Accepted · 2026-07-22** · retires 0038 §3

**Context.** Both control pages opened **two** relay connections (a send-only
"sender" and a receive-only "receiver", via `useControlSession`), because the
relay excludes only the sending _connection_ from its fan-out and the control
once fed off its own echo. Every consumer of the echo was gone (0027, 0032,
0036/0037), and 0038 §3 only dropped it. The second socket cost a second
`$connect` authorization + DynamoDB connection row + 8-min keepalive per
control page, plus one wasted `PostToConnection` per operator send.

**Decision.** `useControlSession` opens **one** socket for both directions
(every other page already did). The incoming stream is peer traffic by
construction — the relay never fans a message back to the connection that sent
it — so the `senderId` self-echo filter is deleted rather than kept as dead
defense. `senderId` itself stays on the envelope: it is the equal-`seq`
tiebreak of the 0038 §4 selection LWW stamp. The `request_state`-on-open
effect, previously gated on both sockets reaching OPEN, keys on the one
socket's `readyState`; the hook returns a single `readyState` (the pages'
`senderWSState`/`receiverWSState` split collapses with it). The relay contract,
message unions, and peer-mirroring semantics are untouched — no server change.

**Consequences.** Half the WS connections per control page (one fewer
authorizer invoke + DDB row + ping loop), no self-echo `PostToConnection` per
send, and one less state axis (a page can no longer be half-connected with the
sender up and the receiver down — the truthful-buttons gate and the
mirror-on-open gate now read the same socket). Trade-off: send and receive now
share one TCP connection's fate — a reconnect blackout hits both directions at
once instead of possibly only one; acceptable, since a half-open pair was
never a designed-for state (every gate demanded both OPEN anyway).

## 0044 — The best-of-3 series tally is athlete-keyed; overlay sides follow the board's lane pairing

**Accepted · 2026-07-24** (extends 0017 §2/§4; hardens the 0038-era lane swap)

**Context.** Every persisted record is keyed by **athlete** — a `Time` binds to
whoever stands on the lane at stop time, `Match.winnerId` is an athlete id, the
freestyle plane is athlete-keyed end to end. Two things were still keyed by
**physical lane** and silently assumed `athlete1 == lane 1` for a whole match:
the recorder's best-of-3 `runWins` tally (0017 §2), and the head-to-head
overlays' side order. But athletes routinely **switch sides between the runs**
of a best-of-3 (neutralising a lane advantage), and the Swap button
(control-athlete-lane-swap, 2026-07-20) deliberately left `runWins` untouched —
so a mid-series swap re-credited every earlier run-win to whoever now stood on
that lane, and the clinch could PUT the **loser** as `Match.winnerId`. On air,
the overlays disagreed among themselves: SVO-B and the lane names follow the
board's live `selection.athlete{1,2}Id`, while the VS card rendered the
persisted `match.athlete1Id` left — and the rounds-summary overlay paired
selection-order **names** with lane-keyed **digits**, mislabelling the tally
after a swap.

**Decision.**

1. **The tally's identity is the athlete.** `useRaceRecorder` keeps
   `seriesWins: Record<athleteId, number>`; a completed run credits the athlete
   on the winning lane _at the moment the run resolves_, void/award undo by
   the credited athlete id (`lastRunWinnerId`, not the lane), and the clinch
   check (`seriesWinnerId`) yields the athlete directly. `tallyFromTimes`
   reseeds athlete-keyed (its `athlete1 == lane 1` orientation assumption
   drops out). Lane-oriented consumers read a **projection**: `runWins =
laneRunWins(seriesWins, laneAthletes)`, recomputed through the live pairing
   each render.

2. **No wire change.** `updateSelection.runWins` keeps its `{ 1, 2 }` shape —
   it is the lane **view** projected through the SAME message's
   `athlete1Id`/`athlete2Id`, so any consumer pairing name↔digit from one
   message is consistent by construction (the rounds-summary overlay needed no
   code change). Peer panels re-key the wire view by those athlete ids on
   application (ADR 0038 mirroring), so swaps converge across panels.
   Additive-compatible with pre-feature senders.

3. **Swap is a full athlete-context exchange.** `swapLanes` carries every
   athlete-scoped piece to the new side: the FS counters (already did), the
   attempt-closed markers, this run's lane results, and the save feedback (so
   a post-swap hand-timer correction edits the right athlete's Time). The
   series tally needs no touch — athlete-keyed. Only the physical stopwatches
   stay lane-fixed, so the console **disables Swap while a heat is live**
   (lights running or a lane timing — `swapLocked`, fed by the control page's
   live lane state); between runs it stays enabled, which is exactly the
   side-switch moment.

4. **One source of truth for on-air side order: the board's live pairing.**
   `VsMatchup` renders in selection order via `matchSideOrder` — honoured only
   when the live selection names _this_ match with its two athletes exactly
   transposed (a pure swap); anything else (another match, a hand-edited
   athlete, no selection yet) falls back to the persisted match order, so a
   stale or foreign push can never misplace a card. All result data is
   athlete-keyed, so a swap moves the cards, never the numbers. SVO-B, the
   lane names, rounds-summary and VS now all agree with the operator's board.

**Consequences.** A between-runs side switch is now a supported operator action
with correct points, winner writes, and broadcast graphics; the freestyle plane
was already athlete-keyed and is untouched. The recorder exposes the same
lane-view `runWins` API as before (tests and consumers unchanged). Residual
edge: clearing a lane's athlete mid-series hides (locally: parks) that
athlete's run-wins until they are re-assigned — acceptable, as un-assigning
mid-series has no competition meaning and the Times-based reseed recovers the
truth.

## 0045 — Per-competition manager ACL: a third scoped role, grants keyed by Cognito sub

**Accepted · 2026-07-26** · a grant delete closes the manager's sockets (0053)

**Context.** Authorization was binary and identity-blind: any member of the
shared ISA Cognito `timeradmin` group became a **global** admin
(`{ role: 'admin', compId: '*' }`) over every competition, and any ISA user
_not_ in the group was rejected outright at both the client gate and the server
authorizers. There was no way to let one person run one event without handing
them the keys to all of them (the parked "Per-user competition ACL" item). ISA
runs several events on the shared pool; the `timeradmin` group is owned by ISA
and can't grow a group per event.

**Decision.**

1. **Three roles.** `admin` (a `timeradmin` — global superadmin, unchanged),
   `manager` (any other authenticated ISA user — read+write scoped to the
   competitions granted to them), `reader` (overlay read token — unchanged).
   Both authorizers now carry the caller's `sub`/`email` in the context; a
   verified ISA login without the group is a `manager`, no longer a deny.

2. **Grants are keyed by the immutable Cognito `sub`.** The admin grants by
   email; the managers Lambda resolves email→`sub` via `cognito-idp:ListUsers`
   at grant time and stores the `sub`, so a later email reassignment can't
   inherit access. Grants live in the competition table as an item **pair** —
   forward `COMP#<compId>/MANAGER#<sub>` (check access, list a comp's managers)
   and reverse `USER#<sub>/COMP#<compId>` (list a manager's comps) — written and
   deleted transactionally (`core/keys.ts`, `core/competitionDb.ts`).

3. **Isolation is enforced server-side, per request.** `requireCompAccess`
   (now async) admits a manager only when a live grant lookup for
   `(sub, compId)` succeeds; `requireWrite` additionally rejects readers. The
   WS `$connect` authorizer runs the same grant check against the joined
   session, so an ungranted manager can't even open the socket. `POST
/competitions` (create) and the manager-management routes stay
   `requireAdmin` (superadmin only). The client gate (`RequireSignedIn`,
   formerly `RequireGroup`) now admits any ISA login and hides the
   superadmin-only affordances on `isSuperadmin`; enforcement is not there.

**Consequences.** A manager operates only their granted competitions —
`GET /competitions` is filtered to the grant set, every entity read/write is
scoped, and the timer socket is gated. Revocation is immediate for HTTP (the
grant is read live per request; the 60s authorizer cache memoizes only role
classification, not the grant), and on WS per 0053. Two accepted costs of the
scheme: (a) the **gateway ingress surface widens** from "timeradmin members"
to "any verified ISA login" — an ungranted ISA token is now authorized at the
gateway and burns an entity-Lambda invocation + one grant read before its 403
(bounded by the 20 rps stage throttle and reserved-concurrency caps); (b) a
revoked manager's **reconnect attempts stay silent**: on an established
session `useWS` deliberately does not raise the denied screen (the same
`everOpened` guard that keeps a live control page mounted through a venue
network blip), so denied reconnects just retry at the jittered 30s-capped
backoff (~2 authorizer calls/30s/tab) until the page is left. A **pre-open**
denial (e.g. a stale selected comp after revocation) does surface — and is
recoverable in place: the denied screen offers "Go to competitions", and the
competitions list drops a selection the server-filtered response no longer
contains. New dependency + IAM: the managers Lambda carries
`@aws-sdk/client-cognito-identity-provider` and a `cognito-idp:ListUsers`
grant on the ISA pool — sound as one in-stack statement only if the backend
deploys into the pool's own account (which is why the stack builds that ARN
from the deploying account, not a literal); otherwise a cross-account role is
required. Email→sub resolution grants only on
an exact, unique email match (duplicates → not found — never guess on an
access decision). Offline dev has no Cognito, so the `local-dev` operator
stays a superadmin and the manager path is exercised by unit/integration
tests + a dev-stack deploy (the managers UI itself works offline via a
deterministic fake sub in `core/cognitoUsers.ts`).

## 0046 — Freestyle board UX contract: the TALLY plate as a third ADVANCE trigger, locks replace the format confirms, the re-arm chip becomes a button

**Accepted · 2026-09-08, §5 added 2026-09-10, §2 widened 2026-09-23** (brief in
[`design-system/freestyle-board-ux.md`](./design-system/freestyle-board-ux.md))

**Context.** A five-lens audit of the Freestyle control page scored it 4.2/10:
the board renders almost none of what its reducers know (no mode, no next-press
statement, hue-only lane state), "live" is defined three different ways so a
quali break leaves Setup open and `Set both lanes` RESETs a held run, two
native `window.confirm`s sit in the live path, every time-critical control is
under 44 px, and the non-happy paths (failed save, blocked audio, a silent
peer Start, a no-op press) are computed and discarded. Three of the fixes touch
settled text: ADR 0037 §1 named two ADVANCE inputs; ADR 0036 put the
mode/format switch behind a confirm; ADR 0015 named a "re-arm chip" and one
`long` beep on every expiry. A live-board `New entry` button, because the score
POST upserts on `SCORE#<round>#<athleteId>`, overwrote a saved score against
the manual's "corrections on the Scores page" rule.

**Decision.**

1. **A third ADVANCE trigger: the on-screen TALLY plate.** The plate renders
   `advanceLabel(advanceRoute(mode, battle, trySeries))` — the same pure route
   the press dispatches — and a click on it calls the same `onAdvance()`. The
   single-event property of 0037 §1 is kept (one route, one dispatch, one
   table test for label and press). Rationale: the manual promises "the board
   is fully usable from the screen; buzzers are optional", yet the one-button
   workflow had no on-screen affordance at all. The plate never takes mouse
   focus (`onMouseDown` preventDefault + blur after click), so it cannot
   double-fire with Space. The Space guard widens from "text input or dialog"
   to any element that owns keystrokes (`select`, MUI combobox/listbox/option,
   a focused button/link) or any open dialog/listbox/menu; a focused button +
   Space is the browser's native click of that button, never ADVANCE as well.
   **All three triggers share one `advanceBlocked()` predicate, and a press
   while a confirm is open is that confirm's safe action** (Keep timing / Keep
   match / Keep series) and nothing else — Space via the autoFocused safe
   button, pad 10 via the predicate's safe close, the plate via the modal
   backdrop — so the triggers cannot diverge behind a modal and the buzzer is
   never dead. Cue plays **after** the route decides: `short` on a transition,
   `alert` on a no-op (which also flashes the plate with the reason). Router
   order pins a running lane's STOP ahead of the armed try series; the
   interlocks make that pair unreachable, the order is a safety invariant.
2. **Locks replace the format confirms** (0036 §6). Two named
   predicates: `boardLive` (a lane/break/pause/warm-up/try is ticking) drives
   the leave guard and the running-clock field locks; `boardHoldsState`
   (`boardLive` ∨ series armed ∨ any lane not idle at its armed budget) drives
   the mode toggle and `Set both lanes`. "Armed budget" is a new per-lane
   reducer field `armedMs` (set by RESET / PEER_RESET / SET_BUDGETS /
   PEER_SNAPSHOT) — never the Run (s) field, which is a draft
   until applied. **The room owns `armedMs`, so it rides the `state_snapshot`
   row.** A joiner seeding it from its own format default reads a mirrored lane as _held_
   whenever the room is armed to anything else — which locks the joiner's format
   controls, and then makes a routine joiner Reset (quali resets once per
   athlete) broadcast that default as its `reset_countdown`, which every peer
   applies as `PEER_RESET`: the room's armed budget rewritten to a value no
   operator picked. One additive optional field on `CountdownTimerRow` fixes it;
   a pre-feature sender omits it and the receiver falls back to the lane budget
   on an **idle** lane (its remaining is an armed budget) and keeps its local
   value on running / on-break / finished (a spent-down remaining says nothing
   about the armed value). The peer `applyFormat` path still dispatches nothing:
   a re-arm reaches a mirroring panel as `PEER_RESET` or on the snapshot, never
   as a locally-invented preset. **The warm-up channel emits `armedMs` too**:
   the field answers
   "is this clock pristine or has it been used?", and the audience surface has
   the same question about `timerId 0` — a window the operator stopped part-way
   is the normal end of a warm-up, and without the armed default a joining
   projector cannot tell it from the next pair's fresh one, so it paints the
   warm-up hero over the lane clocks. `warmupSnapshotRow` carries it in all three
   phases and `nextWarmupSurface` narrows "pending" to a remaining that still
   equals `armedMs`; no shape change (the field ships optional today), the board
   ignores it on `timerId 0` (`warmupChannel`'s `PEER_SNAPSHOT` reads the clock,
   not the budget), and the best-trick try clock still omits it — it has no armed
   budget to report. Under `boardHoldsState` the mode switch and the re-arm only
   ever touch **pristine** lanes (idle at `armedMs`) — nothing is lost,
   re-picking is the undo — so both `window.confirm`s are deleted with no
   replacement dialog and no undo snackbar. `SET_BUDGETS` re-arms only
   pristine lanes and **emits one `reset_countdown` per lane it re-armed** (the
   message RESET already sends), so peers `PEER_RESET` and the preview/athlete
   display mirror exactly as before; no new message type. Exactly three MUI confirms
   remain: lane Reset while the lane holds state (phase not idle **or** budget
   not at `armedMs` — widened from "running"; text rendered live), Round/Gender
   over a selected match (0033), and Reset series once a try is used. The
   live-board `New entry` button is **removed** rather than confirmed: a saved
   panel unlocks only on athlete change and links to the Scores page — the
   settled correction rule is upheld, not amended.
3. **The warm-up re-arm is a ≥44 px button in a reserved slot, and the four
   expiry channels get four tones** (amends 0015 §1/§3). The 32 px Chip was
   under the control-page target floor and its swap-in moved the lanes ~100 px
   at the worst moment. Tone map: run zero `long`, quali break-over `alert2`
   (the shipped, unused `beep-alert2.mp3`), warm-up expiry `alert`, try end
   `short` — where four expiries shared `long`/`short`. 0015's semantics
   (independent channel, manual re-arm, beep on expiry) are untouched; whether
   `alert` and `alert2` are discriminable in a tent is a human listening check.
4. **`lastRan` stays off the wire.** A rejoining panel derives it from the
   already-relayed `LiveSelection.nextUp` (`PEER_HINT` → `lastRan =
otherLane(nextUp)` while nothing runs and the mode is battle; `PEER_SNAPSHOT`
   sets it to the running lane). `advanceTarget` reproduces the correct target
   from that in every branch, so the snapshot shape does not change. This makes `useControlSession`'s Lamport-only-until-anchored
   stamp rule load-bearing: a joiner's default `nextUp` must never outstamp the
   room, or it would rewrite every panel's alternation.
5. **An expiry horn has an owner, not a dedupe** (narrows 0015 §3). 0015 §3's "every surface beeps on every expiry" is right for the
   venue surfaces and wrong for a second control panel: two panels mirroring one
   competition sit at one desk, so `PEER_STOP` at zero and `PEER_BREAK_END`
   sounding `long`/`alert2` is one crossing heard twice. The relay carries no
   presence (0038), so the panels cannot elect a speaker between them — the
   ownership rule replaces the election: **the panel whose OWN clock crossed
   zero sounds it** (`TIMEOUT` / `BREAK_ZERO`), and the mirrored application of
   the same crossing is silent. The mirrored `short` start/break cue stays: an
   acknowledgement of a press is wanted on every surface, and only the horns
   collided. Which panel that leaves holding the horn is a fact about the room's
   cabling, not about the software, so the second half is a persisted per-device
   **`Sound on this panel`** chip in the header health slot (a whole-panel mute:
   drains and press cue alike, clocks and relay sends untouched) — the owner's
   call surfaced as a visible control rather than settled silently in the
   reducer. Preview / athlete display / Speedline are unchanged.

**Consequences.** Web-only; no server change and no new message type, but the
`state_snapshot` countdown row gains one additive optional field (`armedMs`,
§2) and the Overall override upper bound is mirrored into `validators.ts` (same
rule the manual already states; negative overall stays legal in battle). The
snapshot moves at both ends of `CountdownTimerRow` together and a pre-feature
sender degrades to the stated per-phase fallback, so an old and a new panel
interoperate. Keeping `armedMs` control-local is not an option: the joiner's
value would rewrite the room's armed budget for every panel. Every live-path colour pair is
named with its ratio in the brief §6 and pinned by a contrast test that lands
before any slice paints it (`stop` fills are `stopDim`; `go`/`set` fills take
`ink.hi`; new `*Text` tiers for words under 24 px). The Speedline board keeps
its own button scheme. ADR 0037 §2/§3 cycles, 0033, 0036 §1–§5 and 0038 are
unchanged.

## 0047 — A control panel keeps a browser-local copy of its own state; the relay stays stateless

**Accepted · 2026-09-25** (fills the gap ADR 0011 leaves for a solo panel; extends
0038 §1. Relay statelessness is untouched.)

**Context.** Timer-state recovery is peer-to-peer (0011): a (re)joining page emits
`request_state` and every control panel answers with a `state_snapshot`. With two
panels in the room that covers a reload, a crash and a laptop swap. With **one**
panel — the normal club/regional setup — there is nobody to answer: a solo board
that reloads mid-run loses the run outright, and `troubleshooting.md` had to tell
the operator so ("with no second board and a clock running there is nobody to
answer, so reload between turns"). The state that is lost is not the relay's and
never was: the panel itself holds it, and it is the same object the panel already
serialises on every `request_state`.

A second, smaller gap sat on the other side of the same wire. `Stopwatch`'s
snapshot merge (the HWC 2026 missed-stop fix) deliberately never **un**-freezes a
lane off a snapshot: a display that missed a `resume` frame stays frozen until the
next start, because a stale snapshot un-freezing a finished race is the worse
failure. The merge had no way to tell a newer snapshot from an older one — it
compared only lane `startTime`s, which a `resume` does not move.

**Decision.** One mechanism, two uses: **stamp the snapshot**.

1. `SpeedlineSnapshot` gains an optional **`at`** — the sender's wall clock at
   build, in the same control-minted clock as the `startTime`/`stopTime` epochs
   beside it. `buildSpeedlineSnapshot` stamps it; `speedlineLaneState` carries it
   onto the recovered lane as `assertedAt`. The display's lane merge
   (`app/util/previewLanes`, ADR 0051 §5) then un-freezes a
   frozen lane on a same-run `running` snapshot **only** when `assertedAt` is
   later than the `stopTime` the lane froze on — a snapshot built before that stop
   is merely describing the lane as it was, and still changes nothing. Optional
   and additive: an unstamped sender keeps the old, never-un-freeze behaviour.
   The freeze direction (the missed-stop fix) is unchanged.
2. `useControlSession` persists the panel's OWN `state_snapshot` payload plus its
   `LiveSelection` to `localStorage`, keyed `sessionId` + discipline, coalesced
   250 ms behind every live timer send/apply and every selection change. On
   (re)open, if the mirror-on-open `request_state` draws no peer answer within
   `PEER_ANSWER_MS` **and** no live frame has flowed since open, a stored copy
   younger than 15 minutes holding an actual run is applied through the existing
   `applySelection`/`applySnapshot` paths, and the header says so. Live beats it
   in every case: a peer answer or any live frame inside the grace cancels the
   restore, which is the 0011/0038 precedence rule unchanged. A socket that
   never opens offers the same copy once the link phase reads `unreachable` —
   no peer can be in a room the panel cannot reach — and on a later open a peer
   `state_snapshot` still overrides it (the board is fingerprinted at mount as
   well as at open, so setup done before the link gives up still outranks it).

`snapshotHasRun` is the gate in both directions — a board with no run stores
nothing and drops any earlier copy, so a `reset` clears the record via its own
save instead of the store having to know what a reset is. The restore is offered
**once per mount**, not per (re)open: after a reconnect the panel already holds
its live state, and re-applying an older copy over it would be a rollback.

**Rejected.** Server-held timer state (0011 — the relay is a broadcast, and a
stateful one owns a correctness problem nobody wants at the edge of a race);
storing PEER snapshots as well (a panel would then resurrect a board it never
drove, and the peer answer that would correct it is exactly what is missing in
the case this serves); a per-panel monotonic `gen` alongside `at` (nothing
compares two snapshots to each other — the only comparison is against a
control-minted lane epoch, which `at` shares a clock with, so a generation
counter would be a field with no reader); persisting the lane NAMES (0038 already
re-derives them locally from the mirrored athlete ids — a stored copy would fight
that derivation).

**Consequences.** Web-only; no server change, one additive optional snapshot field
(`at`, the "no snapshot change without an ADR" guardrail), and one new
device-local store beside `freestyleModeMemory` / `panelSoundMemory` — nothing
leaves the browser and no data-plane write is bound to a restore (0038's
local-actions-only rule holds: the recovered run arms the recorder, and only a
LATER local stop records a Time). A solo operator can now reload mid-run; the
manual's reload guidance changes accordingly. Trade-off: a restored board is one
save-window (≤ 250 ms) behind the crash, and storage that is unavailable
(private mode, full quota) simply leaves the panel where it stood before this
existed.

## 0048 — Deployment identity is configuration: stack-owned values come from stack outputs, externally-owned ones from `.env.deploy`

**Accepted · 2026-09-26**

**Context.** The endpoints and identifiers of one particular deployment were
committed. `constants.ts` read `import.meta.env.VITE_APP_WS_URL ?? '<the prod
wss:// URL>'`, so the env var was an _override_ and a build with no environment
silently shipped production — which for a fork means shipping someone else's
production. The same values were then re-typed by hand elsewhere: the Cognito
pool id appeared in five files and the app client id in four (the web bundle,
the CDK stack, two Cognito scripts, the offline harness), kept in step by
comments that said "must match". `deployToS3.mjs` ran `aws s3 sync --delete`
against a hardcoded bucket name with no guard, and `deploy.md` documented
"rebake them into `constants.ts`" as a step an operator performs by hand after
every API replacement.

None of this is secret — a pool id and a public SPA client id are visible in
every sign-in redirect, and ADR 0025 already put the actual secrets in
SecureString SSM. It is _deployment identity_, and the repo already held the
right principle without applying it evenly: `slackline-stack.ts` argues, three
lines below the hardcoded pool id, that the account id "is deliberately not
committed — it is taken from the account being deployed to".

The decisive fact: every stack-owned value was **already published**.
`HttpApiUrl`, `WebsocketUrl`, `PhotoCdnDomain`, `WebBucketName`,
`WebDistributionId` and `WebUrl` are `CfnOutput`s that nothing consumed. The
truth was declared, then duplicated by hand.

**Decision.** Two classes of value, two mechanisms, no third.

1. **Stack-owned → read from the stack.** Anything a stack creates is resolved
   from its CloudFormation outputs at deploy time. The web deploy resolves the
   API URLs, the UI bucket and the distribution id before it builds, and syncs
   only to a bucket name that came from the stack. Note the region split: the
   backend outputs live in `eu-central-2`, the web stack's in `eu-central-1`.
2. **Externally-owned → `.env.deploy`.** The ISA Cognito pool is hand-provisioned
   and owned outside this repo, so no stack can publish it. Its five values
   (`COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `COGNITO_DOMAIN`,
   `COGNITO_REGION`, `COGNITO_TIMER_GROUP`) are deploy _inputs_, in the file
   that already carried `AWS_PROFILE` / `AWS_ACCOUNT_ID` /
   `BILLING_ALERT_EMAIL`. CDK context (`-c cognitoUserPoolId=…`) still wins per
   run, matching the precedence `billingAlertEmail` established.
3. **No fallbacks anywhere.** A missing value fails, loudly, at the earliest
   boundary that can see it: `vite build` refuses to emit a bundle, `cdk synth`
   throws before a stack is constructed, the ops scripts exit. A default that
   silently points at production is the defect being removed, so reintroducing
   one as a convenience would undo this.
4. **Enforced by a test, not by review.** `test/repo/no-committed-endpoints.test.ts`
   walks every tracked file and fails on an API Gateway host, a pool id, a
   distribution id or a distribution domain, and — when an operator's real
   `.env.deploy` is present — on any value it sets. Same shape as the ADR 0025
   guard that pins secrets out of the Lambda env blocks: the rule survives only
   because reinstating the old form turns a suite red.

**Consequences.** A deploy now requires a populated `.env.deploy`; the previous
build worked with an empty environment by shipping prod defaults, which is
exactly the behaviour being retired. CI has no AWS access and so passes explicit
unreachable placeholders (`ci.invalid`) to its build — its artifact was never
deployable and is now visibly so. The manual "rebake" step disappears: replacing
an API no longer needs a source edit. Local dev is unaffected —
`VITE_APP_LOCAL_DEV` already supplies the two URLs and bypasses Cognito, so the
Cognito values are not required when it is on, and the offline harness stops
embedding live pool identifiers. Cost: one `describe-stacks` call per region on
the web deploy path, and a fork must now supply its own config before it can
build — which is the point. ADR 0007's choice of the shared ISA Hosted UI and
the `timeradmin` group is unchanged; only how they are configured moved here.

## 0049 — The best-trick series carries a monotonic rev on the wire; a mirror drops a lower one

**Accepted · 2026-10-04** (extends 0038 §4 for the one payload whose staleness
the selection stamp cannot see)

**Context.** The `peer-mirroring` best-trick legs stayed flaky after the 0038 §4 stamp
rules. The located mechanism: a mirror re-pushes its
derived `bestTrick`, and an echo it sent BEFORE applying the acting panel's
`start_countdown` carries `clockRunning: false` with the pre-start tally.
`PEER_SELECTION`'s running-side clamp only fires when both ends say a window is
open, so that echo rolled the acting panel back a try (`A=1 / 3` after the
second start). Widening the clamp to every wire clock state was measured worse:
a peer `RESET`'s all-zero wire is indistinguishable from a pre-start lag. The
wire lacked the signal, not the guard.

**Decision.**

1. `updateSelection.bestTrick` carries `rev: number`. Every local series
   transition bumps it by one (`reduce` stamps any state change, so no event
   can move the series without it); `ARM` anchors it at the wall clock,
   `max(prev + 1, at)` — a disarm drops the series, and a counter restarting at
   1 would sit below the rev a mirror kept through a missed disarm (the
   selection `seq`'s rule, 0038 §4).
2. `PEER_SELECTION` drops a `bestTrick` whose rev is below the one held; an
   equal or higher rev applies and is adopted verbatim (the value guard counts
   it, so a mirror never keeps an older rev and sends its own next edit below
   the room's). The other `PEER_*` actions never move it, so a mirror echoes
   exactly the highest rev it applied. `RESET` bumps, so its zeros outrank the
   lag they resemble.
3. The running-side clamp stays for the equal-rev, both-open case.
4. An absent rev (a pre-rev page during a deploy rollover) reads as 0.

**Consequences.** Session-only relay state on the freestyle arm alone — the
speed arm has no `rev` (pinned type-level in `selectionLww.test.ts`). Every
local transition now re-pushes the selection, `SET_TRY_MS` included (its window
was not on the wire before). Accepted: a pre-rev peer is ignored by an armed
post-rev panel until it reloads, and a re-arm on a panel whose clock trails the
old cycle's anchor by more than the elapsed time can still sit below a mirror
that missed the disarm. The relay stays opaque; no server change.

## 0050 — Relay admission policy: bounded frames, and `request_state` canonical, panels-only, damped

**Accepted · 2026-10-06** (amends the "raw message to every connection except
the sender" relay invariant and 0011's routing of the ask; the request/reply
recovery, 0038's mirroring and the relay's statelessness stand)

**Context.** The relay admitted any frame an authorized socket sent: no size
bound before `JSON.parse`, a `null` body threw outside the handler's `try`, and
`ack` free text went to CloudWatch verbatim — ~128 KB frames at the stage rate
were a log-ingest bill of hundreds of USD per hour, long before the Budget
alarm's 6–24 h lag. `request_state` was the one frame a read-only socket could
send, relayed raw (client `data` included) to the whole room, and every
control panel answered each one with three room-wide frames: (N−1) + 3·P·(N−1)
posts per ask, ~420 at N = 60, P = 2. A read token sits in OBS/H2R URLs for up
to 10 days, so ~5 asks/s from one holder filled the 2000 rps WS stage bucket
and 429'd live `start`/`stop` fan-out mid-race; a venue Wi-Fi blip reconnecting
every overlay did the same with nobody attacking. The membership `GetItem` is
already on every relayed frame, and every extra sequential DynamoDB call on
`start`/`stop` adds ~3–8 ms p50 to a ~60–120 ms fan-out.

**Decision.** Rate limits are free and stateless, and never touch
`start`/`stop`: no rate-limit state is stored, and every relayed frame pays the
same single membership `GetItem`.

1. **Frame bounds before any DynamoDB call** (`messageHandler/frame.ts`): at
   most 8192 chars (≈ 6× the largest legitimate frame), 2048 for
   `ping`/`ack`/`request_state`, checked before the parse; a non-array object
   with a `type` matching `^[A-Za-z_]{1,32}$` and a compId-shaped `sessionId`
   or none. An `ack` must carry `of` ∈ `start`/`stop`/`reset` and a numeric or
   absent `key`. A failing frame is a 200 drop, counted into at most one
   `drop-summary` line per minute per container.
2. **Sanitised telemetry**: every client-supplied log field goes through
   `core/logSafe.ts` (printable ASCII, truncated; the relay trace ≤ 512 chars),
   so no frame can forge a line or the `key=`/`delivered=` fields incident
   queries join on. A `ping` refreshes the row TTL at most once per minute per
   connection per container.
3. **`request_state` is canonical**: the relay forwards exactly
   `{ type, sessionId, senderId?, data: {} }` (`senderId` only as a string
   ≤ 64), whoever sent it — no client payload rides the fan-out.
4. **…routed to the panels**: it fans to read-write connections only
   (`broadcastToSession({ includeReadOnly: false })`, filtered on the rows the
   fan-out already queried). Only `useControlSession` answers it; no reader
   ever acted on another page's ask.
5. **…and damped in memory**: one per connection per 5 s per container (a page
   sends one per socket OPEN), checked before the membership `GetItem`; a
   damped ask is a `limited` drop. Best-effort by design, not an authority:
   containers recycle and a flood spawns fresh empty ones. A stored limiter
   would be authoritative but costs a billed DynamoDB write per **blocked**
   frame (a failed conditional write is still billed) — about the work it
   saves.
6. **Panels coalesce answers, leading + trailing**: the first ask in a quiet
   window is answered at once; further asks inside `REQUEST_STATE_ANSWER_MS`
   (500 ms) set a pending flag and yield at most one trailing
   selection/snapshot/names triple at the window's end, built from the state
   then, after which the window restarts. This is the amplification bound, and
   it holds whatever rate the askers reach. The wire format is unchanged.

**Rejected / deferred.** A stored per-connection limiter (an `UpdateItem` on
the connection row, or a separate item): rejected under the principle above.
Unicast answers (the relay stamps the asker's connection id, the panel answers
`to` it, the relay verifies the target with a `GetItem`): deferred to the
owner. Today every display overhears every answer, and a `state_snapshot`
meant for one joiner heals any other display that missed a frame (the
stuck-timer merge, `architecture.md` "What an overlay needs to stay in sync"
§3); unicast removes that incidental healing and needs its own ADR amending
0011/0038. A role lookup to choose the size cap (the type decides, no lookup).
Validating relayed payloads beyond `type`/`sessionId` (the relay stays opaque
to them).

**Consequences.** A storm is bounded by the panels, not the askers: after the
leading answer, at most one triple per panel per 500 ms, ~720 posts/s at
N = 60, P = 2, under the 2000 bucket however many sockets ask. A lone joiner is
answered with no added delay. An ask that slips past the damper (a cold
container) costs one `GetItem` and one panels-only fan-out, which the
coalescing absorbs. Read-write pages other than panels (previews) still
receive the ask and ignore it. Abuse still costs Lambda invocations at the
stage rate; the stage throttle, reserved concurrency and revoking read tokens
bound that.

## 0051 — Relay receive path: a validated, synchronous callback per frame; input events are timestamped callbacks

**Accepted · 2026-10-06** (retires `lastJsonMessage` as the delivery channel;
the wire format, 0038's mirroring and 0050's admission stand)

**Context.** `useWS` exposed the library's `lastJsonMessage` — one `useState`
slot — and every consumer reacted in a `useEffect` keyed on it. Two frames
landing before React rendered would batch to one render and the effect would
see only the second: a dead heat's lane-1 `stop` lost on the display, a
`request_state` answer (three frames) losing its selection or snapshot on a
joiner. It held in practice only because `react-use-websocket` 4.13 wraps its
`setLastMessage` in `flushSync` and React flushes a sync commit's passive
effects before the next render — library internals and undocumented
scheduling that an upgrade or a swap would silently undo. A dependency change
also re-ran the effect over the held frame (a discipline change on a stream
overlay re-applied the last `db_update`). Handlers dereferenced `data`
unchecked, so one malformed frame from any read-write member
(`{"type":"updatePreview","sessionId":"x"}`) threw inside every page in the
room, and the root error boundary put the message full-screen on every OBS
capture. The gamepad had the same single-slot shape: every rising edge of one
poll set one `lastPress` state, so a dead heat's two reds (one Buzz! dongle
carries both lanes) reached the console as one press.

**Decision.**

1. **`useWS({ sessionId, readToken, onMessage })`.** The library gets
   `onMessage: receive` and `filter: () => false`. `receive` parses the frame,
   checks it with `isRelayFrame`, traces it (dev builds only), and calls the
   page's handler through a ref inside `flushSync`, in a `try`/`catch` that
   logs and contains a throwing handler.
2. **`flushSync` per frame** makes "one frame, one commit" the delivery
   contract rather than a library side effect: the second of two frames in one
   task is handled after the first's writes committed, so it reads that commit
   — the render-refreshed refs (`stateRef`, the selection signature the mirror
   forward compares against, ADR 0038 §4) and the handler closure itself. A
   child keyed on handler-set state still sees every frame, because React
   flushes pending passive effects before it starts the next render. Cost: one
   sync render per frame, which the library's own `flushSync` already paid.
3. **`filter: () => false`** keeps the library from ever storing a frame: its
   `lastMessage` state would re-render the whole page per frame for a value
   nothing reads, and it is the single slot this decision removes.
4. **The guard** (`hooks/wsFrameGuard.ts`) is a hand-rolled
   `Record<WSMessage['type'], check>`, so a union member added without a check
   fails to compile. It checks what consumers read and nothing more: required
   fields by type, optional and additive fields only when present, extra keys
   pass, and the legacy shapes still on the wire mid-deploy pass (no
   `discipline`/`seq`/`echo`/`at`/`startedAt`, a session frame carrying
   `timerId: -1`). Unknown types are dropped — no consumer has a branch for
   them — and so is a `db_update` for an entity the client cannot invalidate
   (its switch had no default). A `state_snapshot` is checked against the
   shape its own discriminator selects (`signalPhase` ⇒ Speedline), via the
   deep `isSpeedlineSnapshotShape`/`isCountdownSnapshotShape`. An
   `updateSelection` stamp more than 24 h ahead of the receiver's clock is
   dropped (`SEQ_MAX_LEAD_MS`): it would win every LWW tiebreak until the wall
   clock caught up. Drops are a `console.warn`, with the payload in dev builds
   only.
5. **No page holds a frame.** A consumer whose children need a frame folds it
   into state inside its handler: `SpeedlineTimerDisplay` dispatches every frame
   (and its own GO ignition) into one pure lane reducer
   (`app/util/previewLanes`, newer-wins snapshot merge included) and the
   `Stopwatch`es render the lane state handed down; the Freestyle feed sets its
   `countdownMessage`. Control pages chain through
   `useControlSession`'s `onPeerMessage`, called after the hook's own peer
   bookkeeping in the same delivery, so both halves' writes share one commit.
   A handler reads its props from the render that handles the frame, so a
   prop change re-applies nothing.
6. **Input events are timestamped callbacks, never state tokens.**
   `useGamepads(onPress)` delivers each rising edge of a poll as
   `{ button, seq, at }`, in button order, each inside `flushSync`, so the
   second press reads what the first committed. There is one poll per board:
   `GamepadSelectionProvider` owns a `createGamepadPoller` loop that runs while
   any `useGamepads` is subscribed, and each press is one `flushSync` calling
   every subscriber in registration order (same `seq` for all; a throwing
   subscriber is logged and contained). `at` is the HID report's time
   (`Date.now()` minus the report's age rounded to whole ms, clamped to
   250 ms), read once per report so a dead heat's two edges share it, and a stop takes `at` rather
   than the time its handler ran. A new input source follows the
   same shape.

**Rejected.** A frame queue drained by an effect (a second mechanism for what
`flushSync` gives directly, and drain order across consumers becomes the new
hazard). Zod or another schema library (~13 kB gzip into every overlay bundle;
the routes are not code-split). Validating fields no consumer reads (a new
optional field would then be dropped by every older client mid-deploy).

**Consequences.** A malformed frame costs a console line instead of a page;
render errors still reach the error boundaries. A frame a consumer cannot
handle is logged and contained, and the socket keeps delivering. An
operator's edit and a peer frame can no longer share a commit: the edit
commits (and pushes its own claim) before any frame is handled, which is what
the mirror forward's causality test assumes. A `Stopwatch` that mounts late
paints from the display's lane state; nothing is replayed. The test harness
(`web/test/util/wsMock.ts`) runs every fixture through `isRelayFrame` and
delivers it the same way, so a fixture production would drop fails its test.

## 0052 — Data-plane integrity: shared input bounds, audit before tightening, cheap referential rules

**Accepted · 2026-10-06** (bounds the inputs of 0016's athlete shape, 0005's
photo keys and 0013's `matchId` provenance; 0045's manager rights stand)

**Context.** The validators type-checked and little else: names, notes,
`roundName` and ids were any non-empty string, `timeMs` any non-negative integer
(`1e300` passed and DynamoDB 500'd it), `position` any integer, `breakMs`
unbounded, and a competition any number of athletes. A granted (or
compromised) manager could store ~15 athletes with ~390 KB names and push
`listAthletes` and every rankings response past Lambda's 6 MB limit — every
admin page and overlay for that competition 500s. `photoKey` was any string, and
the read path signs `https://<cdn>/${photoKey}` with the _caller's_ event
expiry, so a manager who learned another competition's key (overlay URLs leak
by design, ADR 0003) got a fresh URL for it. A Match's `winnerId` only had to be
an existing athlete, not one of the pair, and `advanceBracket` propagates it.
PUT is a full replacement, so any bound tightened under existing data turns that
record's next edit into a 400. Times are written on the race-stop path, where
every extra DynamoDB call is fan-out latency.

**Decision.**

1. **One table of bounds, enforced server-side, mirrored in the forms.**
   `FIELD_LIMITS` in `server/src/core/types.ts`, duplicated in
   `web/src/app/types.ts` and guarded by `web/test/app/types.parity.test.ts`;
   the admin forms take their `maxLength`/`min`/`max` from it. Each bound is
   about twice the realistic maximum:

   | Field                                                      | Bound                                                       |
   | ---------------------------------------------------------- | ----------------------------------------------------------- |
   | competition `name`                                         | ≤ 100                                                       |
   | `config.freestyle.breakMs`                                 | integer 1..600 000                                          |
   | `firstName`, `lastName`                                    | ≤ 50 each, also after a legacy `name` split (`name` ≤ 101)  |
   | `shortName`                                                | ≤ 24                                                        |
   | `birthDate`                                                | ISO date, year 1900..current                                |
   | `country`, `country2`                                      | `^[A-Za-z]{2,3}$\|^\d{3}$` (what `toAlpha2` reads), trimmed |
   | `notes`                                                    | ≤ 2000                                                      |
   | `compId` and every body id (`athleteId`, `matchId`, slots) | `^[A-Za-z0-9_-]{1,64}$`                                     |
   | `timeMs`                                                   | integer 0..86 400 000 (covers `DNF_SENTINEL`)               |
   | `startTime`                                                | integer 1..now + 1 day                                      |
   | `roundName`                                                | ≤ 40                                                        |
   | `position`                                                 | integer 0..64 (0 = the manual form's default)               |
   | `controlPenalty`                                           | ≤ 100 (no rule ceiling; a storage bound)                    |
   | explicit `overall`                                         | ≥ −1000                                                     |
   | `photoKey`                                                 | `^photos/<compId>/<64 hex>\.(jpg\|png\|webp)$`              |

   Request bodies are capped at 32 KB (`parseJsonBody`, 413 before parsing),
   and a competition at 300 athletes (`MAX_ATHLETES_PER_COMP`, 409 on create
   via a `Select: COUNT` query; a soft cap — concurrent creates can both pass).

2. **Audit before tightening.** `server/scripts/maintenance/auditFieldBounds.mjs`
   checks stored rows against these bounds (it also counts foreign `photoKey`s
   and winner-not-in-pair matches); it runs against prod before a bound ships,
   and every hit is fixed in the data or grandfathered in the validator first.
   Its rules carry a plain-ESM copy of the limits, kept equal to the validators'
   by `server/test/scripts/fieldBounds.test.ts`.
3. **A `photoKey` belongs to its competition.** The athletes handler requires
   the `photos/<compId>/` prefix. On PUT a foreign key is grandfathered while it
   equals the stored one (`renameCompId --skip-photos` leaves keys under the old
   compId); the stored athlete is read only in that mismatch case. The web
   builds every data-supplied CSS `url()` through `app/util/cssUrl.ts` (absolute
   http(s)/blob only, quoted and escaped).
4. **Referential rules are pure validator checks.** `winnerId` must be
   `athlete1Id` or `athlete2Id`; the two slots must differ. A Time's or Score's
   `matchId` is format-checked only: the server never reads it, and an
   existence check would add a partition query to every race stop. The athlete
   delete guard reads strongly consistent.

**Rejected.** A `ConditionCheck` on the athlete in every Time/Score/Match write
(closes the race of a delete against a concurrent reference write): it doubles
the write cost and adds latency on the race-stop path, against a window of
milliseconds whose worst case is an orphan Time that rankings already ignore.
Per-competition caps on Times/Scores (a count on the race-stop path). A
signer-side refusal of foreign prefixes (would break grandfathered keys; revisit
if the prod audit finds none). A schema library (the validators are the tested
surface and stay dependency-free).

**Consequences.** A partition stays near 1 MB in the worst case, and no input
can 500 a write. A stored record outside a bound 400s on its next edit until it
is fixed — hence the audit gate; `country` is the bound most likely to hit real
data, and its fallback is a plain length ≤ 8. A bound change is three edits —
both `FIELD_LIMITS` copies and the audit copy — and the parity tests fail until
all three agree. A legacy foreign `photoKey` keeps working until replaced, and
replacing it moves the athlete onto its own prefix.

## 0053 — Revoking a manager grant closes their sockets

**Accepted · 2026-10-06** (extends 0026 from readers to managers, and 0045)

**Context.** The WS authorizer checks a manager's grant once, at `$connect`.
`DELETE …/managers/{sub}` deleted the grant and closed nothing, and the
connection row stored no principal to find the sockets by. A revoked manager
kept a read-write socket up to API Gateway's 2 h cap (the keepalive defeats the
idle timeout) and could still send `start`/`stop`/`state_snapshot` and win the
`updateSelection` last-writer-wins into the live room. The same holds for an
IdToken that expires, or a Cognito user disabled, while the socket is open.
Any fix must leave the `messageHandler` hot path alone (no extra DynamoDB call
per relayed frame).

**Decision.**

1. **The principal rides the connection row.** The `$connect` authorizer puts
   `principal` in its context — the Cognito `sub` for an admin or manager,
   `reader:<compId>` for a read token, `local-dev-operator` for the offline
   dummy. It repeats `principalId` because the local WS harness forwards only
   the context. `connectionHandler` stores it on the forward row in the write it
   already makes, and `db.getAllConnections` returns it.
2. **One close primitive.** `core/broadcast.ts` `disconnectSession({ endpoint,
sessionId, match })` closes the session's connections that `match` selects,
   with the fan-out's concurrency cap, 429/5xx retry and 410 prune.
   `disconnectSessionReaders` (ADR 0026) is `match: c => c.readOnly` over it.
3. **The grant delete closes that sub's sockets.** After `revokeManager`, the
   managers Lambda calls `disconnectSession` with
   `match: c => c.principal === sub` on that competition. Best-effort in the
   0026 shape: the grant delete persists first, a close failure only logs and
   the route still answers 204, and a missing `WS_API_ENDPOINT` warns. A closed
   page reconnects and the authorizer's grant check denies it. The managers
   Lambda gets `execute-api:ManageConnections` and relay-table `Query` +
   `DeleteItem`, the writers' exact grant.

**Rejected.** Enforcing token `exp` mid-socket (store it on the row, close on
the first frame past it): an IdToken lives ~1 h, so the relay would close
operator sockets at arbitrary moments, and a close between the two lane stops
of a heat loses a stop. It would also add a check to every relayed frame. The
2 h connection cap already bounds an expired token or a disabled user.
Closing on competition delete: no delete route exists.

**Consequences.** A grant revoke takes effect on HTTP and WS within the call.
Residuals, recorded in `architecture.md` "Accepted risks": a reconnect racing
the revoke (~100 ms between the authorizer's grant read and the close query)
can be admitted and lives to the 2 h cap; rows written before this change carry
no principal and are not matched until they age out (≤ 2 h after deploy); an
expired token or a disabled Cognito user keeps an open socket up to the 2 h cap.

## 0054 — The enforcing CSP is built from the resolved deploy config

**Accepted · 2026-10-06** (builds on 0048; security review M6, slice 2)

**Context.** Amplify keeps the Cognito tokens in `localStorage` and read tokens
are cached there too, so one XSS takes every credential the browser holds. The
web distribution's response header (M6 slice 1, `server/infra/web-stack.ts`)
can enforce only directives that need no deployment origins (`frame-ancestors`,
`base-uri`, `object-src`, `form-action`); its full policy is Report-Only with
generic `https:`/`wss:` sources. The exact origins — API, WS, Cognito, photo
CDN, photo upload bucket — are known only once ADR 0048's deploy tooling has
resolved them, and four of them are backend outputs in `eu-central-2` while the
web stack lives in `eu-central-1`.

**Decision.**

1. **The build writes the policy.** A Vite plugin (`web/internals/csp.mjs`,
   `apply: 'build'`) injects an enforcing `<meta http-equiv="Content-Security-Policy">`
   right after `<meta charset>`, built from the same env the bundle is built
   with: the `VITE_APP_*` API/WS/Cognito values plus two non-bundle inputs,
   `WEB_CSP_PHOTO_CDN_DOMAIN` and `WEB_CSP_PHOTO_UPLOAD_ORIGIN`, which
   `deployConfig.mjs` resolves from the backend outputs `PhotoCdnDomain` and
   `PhotoUploadOrigin` (`https://<bucket regional domain>`, the host
   `createPresignedPost` returns). The policy: `default-src 'self'`,
   `script-src 'self'`, `style-src 'self' 'unsafe-inline'`,
   `img-src 'self' data: blob: <photo CDN>`, `font-src`/`media-src 'self' data:`,
   `connect-src 'self' <API> <WS> <Cognito domain> cognito-idp.<pool region>
<upload origin> http://127.0.0.1:* http://localhost:*`, `worker-src 'none'`,
   `base-uri 'self'`, `form-action 'self'`, `object-src 'none'`.
   Sources are origins only: a path-bearing source matches that one path; a
   source two inputs share is listed once.
2. **No fallbacks.** A missing or malformed input stops `vite build` (the
   ADR 0048 rule); `vite dev` and vitest never run the plugin. CI passes
   unreachable `ci.invalid` placeholders, as it does for the bundle's URLs.
3. **Meta and header split by what each can carry.** A `<meta>` CSP ignores
   `frame-ancestors`, so that stays in the header; the origins stay in the
   meta. `base-uri`, `form-action` and `object-src` sit in both, so neither
   policy depends on the other being served. Browsers enforce both policies; a
   request must pass each.
4. **A new runtime origin is a CSP change.** Any new `fetch`, socket, image or
   media host needs its own input here, or the browser blocks it. The H2R
   bridge reaches loopback only.

**Rejected.** A CDK-built full CSP in the header: the web stack would need the
backend's outputs across regions (`eu-central-2` → `eu-central-1`), a
cross-stack, cross-region dependency for a value the web deploy already has.
Wildcards (`https://*.execute-api.<region>.amazonaws.com`,
`https://*.s3.amazonaws.com`): an attacker's own API or bucket matches them, so
they leave the exfiltration path open. Nonces or hashes for styles: the SPA is
a static S3 object with no per-response rewrite, and emotion generates its
`<style>` rules at runtime.

**Consequences.** Injected script and exfiltration to any host outside the list
are blocked; this closes the browser half of L5 (the H2R target) and L15
(`?bg=url(…)` fetches). With `'unsafe-inline'` styles an injected rule can
still restyle a page, but its `url()` fetches stay inside `img-src`/`font-src`. An H2R instance on another machine is unreachable
from the bridge. Each web deploy owes the CSP smoke in `deploy.md` §5; rollback
is a web redeploy from the previous commit. The slice-1 Report-Only header
becomes redundant once this is deployed and observed.
