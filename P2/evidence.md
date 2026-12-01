# Project 2 evidence: playable TypeScript game (REFERENCE EXEMPLAR)

> Illustrative entries only. No owned source code is reproduced here. Values marked EXAMPLE were not
> observed by you and cannot be submitted as your evidence.

Owned by you. Write, speak, annotate or record each response; a pair shares the artifact but gives two
individual responses. Record observations you actually made, not what you expected to see.

Learner id: `learner-01`  Pair/team id: `p2-team-a`
Genre route chosen in `src/genre.ts`: `treasure`. Game identity kept from the brief: "Vault Run", a
treasure hunt where the player collects the key gem before reaching the exit.

## 1. Plan check (Thursday PM, minute 0-20)
- Brought from W2.10: brief "Vault Run"; minimum slice = the reference 3×3 board, move actions, one
  treasure, exit, 6-move budget; acceptance examples AE1–AE5 (start, accepted move, wall rejected,
  treasure once, win on the final move).
- Seven outcomes → owned file: models (`models.ts`), rules (`rules.ts` + `tests/learner.test.mjs`),
  browser lifecycle (`app.ts`), API (`api.ts`), debugging (`rules.ts` + regression), event (`app.ts`
  helper call), release (`tools/release.py` run, no new file).

> **Look-for:** each outcome mapped to a file the learner owns, with acceptance examples brought, not
> invented on the day.

## 2. Typed models (acceptance 1)
- *Quote 5–15 lines of your own `src/models.ts` here.* A strong quote shows: the state fields
  (position, movesRemaining, score, collected, status), a closed union of permitted actions, a status
  union rather than a free string, and **one invariant stated in words** (e.g. "movesRemaining is never
  negative; status is `playing` whenever movesRemaining > 0 and the exit has not been reached with the
  treasure").
- Incompatible value tried: set `status` to `"paused"` in a test state. Diagnostic: `TS2322: Type
  '"paused"' is not assignable to type 'Status'` (EXAMPLE wording; paste yours). Restored the valid value
  and re-ran `npm run check:boot`, which passed.

> **Look-for:** a real compiler code and message, followed by a restore. Weak: "the compiler catches
> errors" with no diagnostic.

## 3. Core logic (acceptance 2)
- `npm run check:rules` first run (Thursday 14:10): fixtures F01–F11 failing, learner test failing
  (paste the `# pass` / `# fail` / `# skipped` summary lines). Green run (Thursday 15:55): all 13 treasure
  fixture files passing, learner regression passing (paste the summary).
- Changed-input regression, worked out by hand **before** running: before-state position (2,0) holding
  `t1`, score 10, 1 move left; action `move south`. Expected: accepted, position (2,1), moves 0, score 10,
  status `lost` (exit not reached before the budget ran out). This input is not in any supplied fixture.
- Unchanged input: the test deep-copies the before-state and asserts it is equal after `evaluate`.
  Rejections: F03 (wall), F04 (edge), F09A/B (after win/loss), F10A/B (unknown/missing direction) all
  pass with the state unchanged.

> **Look-for:** the expected value comes from the brief or by hand, never from running the function.
> The red run comes first, and no check is weakened to get green.

## 4. Checkpoints
- Minute 120: F01 start, F02 accepted east, F03 wall rejected, all passing.
- Minute 180: clicking East renders the returned state (`movesRemaining 5`, position (1,0)). Remaining
  handoff: restart and the API failure messages.
- Minute 270 (about 60%): core rules done and a basic browser path works. Remaining: API failures, the
  event row and the release. Support requested: Hint 2 (boundary between rule result and `paint`).

## 5. Browser lifecycle (acceptance 3)
- From a fresh page load (public start, not a prepared state): Start → board shown, 6 moves → East, East
  (treasure +10) → South, South → page shows `won`, score 10 → Restart → moves 6, score 0, collected
  empty, status `playing`. Screenshot at each step: `evidence/lifecycle-1..5.png`.

> **Look-for:** the whole public path from start, with a **fresh** restart. A pre-loaded near-finish
> state does not count.

## 6. API loading and failure (acceptance 4)
- Loading observed: with DevTools network throttling, the loading text was visible before the response
  (screenshot taken mid-request).
- Success: the reference board loaded, with its message shown in the `api` region.
- HTTP failure: server stopped and reloaded, giving a network/HTTP failure message. Malformed JSON and
  unexpected definition: triggered with the supplied failure routes/checks used by `npm run
  check:browser`, each with its own distinct message (paste each message). Every failure was reported
  in the `api` region and the `status` region still showed the game.
- Failed reload kept the last confirmed session: before (1,0), 5 moves → failed reload → still (1,0),
  5 moves, and the next move was accepted.

> **Look-for:** three distinct failure messages; transport status kept separate from game status; the
> session preserved through a failed reload.

## 7. Debugging (acceptance 5)
- Reproducible failure: from F05's before-state, moving east **twice** onto the treasure square
  (leave and return) scored 20. Input: (1,0) east → (2,0) west → (1,0) east.
- Responsible boundary: the treasure-collection check in `rules.ts` (it did not consult `collected`).
  Narrow correction: one condition. Rendering was not changed.
- Same regression red before the fix, green after (paste both runs with timestamps).
- Diagnostic variant requested? No. The defect arose naturally.

> **Look-for:** one boundary, one narrow fix, and the **same** test failing then passing. If the
> supplied diagnostic variant was used, say so and in which preserved copy.

## 8. Event (acceptance 6)
- Displayed run ID `run-EXAMPLE1a`, sequence 2, action `move east`, accepted.
- Saved row (copied before stopping the collector): `Received 15:12:04 | run-EXAMPLE1a | 2 | move east |
  accepted | {(1,0),5,0,[]} | {(2,0),4,10,[t1]}`
- Comparison: the row's before/after match the page's state text exactly. Labelled as the local process
  event view, **not** Grafana or BP telemetry.

## 9. Release (acceptance 7)
- `npm test`: passing (paste the summary).
- `python3 tools/release.py pack ../releases/playable-01` → `Packed release playable-01 (treasure): N
  files -> ../releases/playable-01`. `verify` → `Release playable-01 verified: N files match release.json
  (SHA-256)`. `release.json` retained at `../releases/playable-01/release.json`.
- With dev stopped and the release served: `P2_URL=http://127.0.0.1:4182 npm run check:browser` passes
  against the release. `verify` was run again afterwards.
- Source = `src/*.ts` at commit/backup `EXAMPLE…`; artifact = `releases/playable-01` (inventory-hashed);
  process = `serve.py` on port 4182. Scope: **local release only**, not a container, Kubernetes or BP
  deployment.

> **Look-for:** source, artifact and process named separately, and the browser checks run against the
> *release*, not the dev server.

## 10. Individual responses
- Changed input: predicted from the brief that `move north` from (0,0) is rejected (off the board) with
  the state unchanged. Executed in the browser: rejected, moves still 6. Matched.
- Public-start trace: click → `dispatch` → `evaluate` → returned state → `paint`. Bounded change made
  myself: the "already collected" condition in §7.

## 11. Assistance and status
- Reused: W2.06 loading/failure example (pattern only), Hint 2.
- Status: models *independently* · core logic *independently* · lifecycle *with a prompt* · API *with
  guided support* · debugging *independently* · event *independently* · release *independently*.
- Environment blocked: none.
- Next in-class revisit: distinguishing malformed JSON from an unexpected definition without a hint.

> **Look-for:** honest status per outcome, reused material named, and no generated code in the first or
> core attempts.
