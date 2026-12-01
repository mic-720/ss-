# P3 local review record (REFERENCE EXEMPLAR)

This is a local review record, not a hosted pull request or merge approval.

| Field | Record |
|---|---|
| Base revision / proposal revision | `EXAMPLE0a1` (baseline) / `EXAMPLE5f6` |
| Complete changed file list (`git diff --name-only BASE PROPOSAL`) | `browser/app.mjs`, `src/<component>.ts`, `tests/allowed-moves.test.mjs`, `tests/hint-flow.test.mjs`, `evidence/*.md` |
| Design decision (feature, boundary, fallback choice) | Feature: allowed moves + why the hint is permitted. Boundary: a pure presentation function with display data only, so it cannot apply a move. Fallback: the server's first permitted move in a fixed order (deterministic), or null when none is permitted |
| Authored changes | Component extraction, the 2 component tests, the `app.mjs` call site (learner-01) |
| Assisted changes (and how each was inspected) | First draft of `hint-flow.test.mjs` (chat assistant). Read line by line; one assertion compared against the function's own output was replaced with a board-derived value; run red/green myself. See assistance-record.md |
| Checks run (command, location, revision, result) | `make test CANDIDATE=project/game` @ `EXAMPLE5f6`: 29 pass. `node --test tests/*.test.mjs` @ `EXAMPLE5f6`: all pass. Browser checks: see browser-checks.md |
| Reviewer findings and resolution (location, concern, consequence, verification) | `app.mjs` hint handler: advice was rendered before the state-version check, so stale advice could flash after a Reset. Fixed by comparing the saved version first; re-ran the stale check with Reset and it passed |
| Reviewer decision (approve / request changes / pending named evidence) | `learner-02`: **approve** (after the finding was resolved) |
| Remaining limitations | Stub only, with no real model quality claim. Explanations are fixed text |
| Remaining step | Hosted PR in an authorised environment. Not performed; no external publishing |

> **Look-for:** a complete file list taken from the actual diff; authored and assisted changes
> separated; at least one concrete finding with its verification; "local review" not presented as a
> merged PR.
