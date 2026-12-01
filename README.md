# P1–P3 reference evidence (exemplars, not solutions)

These files show **what a strong evidence record looks like** for each project. They follow the
learner templates exactly (same files, same headings, same tables) and fill them with **illustrative**
entries so that learners and markers can see the expected depth, precision and honesty.

They are **not** answer keys:

* No owned source code is given (no `rules.ts`, `models.ts`, `api.ts`, `app.ts`, refactored component
  or test bodies). Where the template asks for a quote of learner code, the exemplar describes what a
  good quote contains, not the code itself.
* Every identifier, hash, timestamp, request ID and run ID is **made up** and marked `EXAMPLE`. A learner
  who copies a value from here has, by definition, not observed it. Markers should treat any `EXAMPLE`
  string in a submission as missing evidence.
* Choices that the learner must justify (deadline/retries, blue or green, which refactor, which defect)
  are shown as *one* possible choice with its reasoning. Other justified choices are equally valid.
* All people and teams are synthetic (`learner-01`, `p2-team-a`). No personal data belongs in any record.

## Contents

| Project | Learner template (in the learner pack) | Reference exemplar |
|---|---|---|
| P1 Deploy the game foundation | `w01-…/projects/p1/starter/evidence-log.md`, `project-readme-template.md` | [P1/evidence-log.md](P1/evidence-log.md), [P1/README.md](P1/README.md) |
| P2 Playable TypeScript game | `w02-…/projects/p2/starter/evidence.md` | [P2/evidence.md](P2/evidence.md) |
| P3 Reviewed game with contextual hints | `w03-…/projects/p3/starter/*.md` (5 files) | [P3/evidence.md](P3/evidence.md), [P3/evaluation-record.md](P3/evaluation-record.md), [P3/browser-checks.md](P3/browser-checks.md), [P3/review-record.md](P3/review-record.md), [P3/assistance-record.md](P3/assistance-record.md) |

## Reading the exemplars

Each section has two parts:

* **The entry**: what a learner would actually write (example values).
* **`> Look-for:`** notes: what makes the entry acceptable, and the common weak versions. These are for
  facilitators/markers and for learners self-checking; they are not part of a learner's submission.

## Status language (all projects)

Each outcome is recorded as one of: **demonstrated independently** · **demonstrated with a prompt** ·
**completed with guided support** · **not yet demonstrated**. *Environment blocked* is recorded
separately and never counts against the learner. There is no numerical grade.

## What a submission must not contain

`publish/`, `node_modules/`, `dist/` build output, local runtime state, kubeconfig, credentials,
tokens, real names, emails or any personal data. Local evidence must never be labelled as BP, Grafana
(for terminal output) or hosted-PR evidence unless it really was.
