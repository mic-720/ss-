# Project 1 handover README (team: p1-team-a) — REFERENCE EXEMPLAR

> Illustrative values only (marked EXAMPLE). This shows the expected completeness of a handover
> README; your own values must come from your own run.

Status key: executed in classroom (date) / executed locally (date) / pending / unavailable on BP.

## Starting files and source version
* Supplied application copied from: `../code/app` (unchanged). Source checksum: `sha256 EXAMPLE77ab…`
  (command recorded in `evidence/source-checksum.txt`).
* Files we own: `client.json` (deadlineMs/retries), `runtime.env` (LAB_ENV), `Containerfile`,
  `configuration/app/resources.yaml`.

> **Look-for:** a checksum or commit that lets a peer confirm they started from the same source, and
> a clear owned-vs-supplied boundary.

## Prerequisites
* .NET SDK 10.0.401, Podman (classroom), cached ASP.NET 10.0.12 base image, kubectl/argocd `--core`
  (classroom), Git.
* Environment session variables (names only): `P1_NAMESPACE`, `P1_REPO_NAMESPACE`, `P1_REPO_POD`,
  `P1_LOCAL_LOKI_URL`, `P1_CLUSTER_LOKI_URL`, `P1_GRAFANA_URL`, `P1_SESSION`.

> **Look-for:** variable **names**, never values that are secrets; no kubeconfig content.

## Build and image identity
* Commands (in order): `dotnet publish app/Foundation.csproj -c Release -o publish --nologo` →
  `podman build --pull=never -f Containerfile -t localhost/$P1_NAMESPACE:foundation-a .` →
  `podman image inspect localhost/$P1_NAMESPACE:foundation-a --format '{{.Id}}'`
* Image label: `localhost/p1-team-a:foundation-a` · Image ID (local): `sha256:EXAMPLE9b1e…4c2a`
* Imported runtime image ID (facilitator report): `sha256:EXAMPLE9b1e…4c2a` (matches)

> **Look-for:** the label and the ID kept separate, and the statement that the label alone is not an
> immutable identity.

## Public configuration
* `LAB_ENV`: `workshop-green` (final). Changed from blue in commit `EXAMPLE1122…`; see recovery.
* `client.json`: `{"deadlineMs":450,"retries":0}`. Justification: W1.10 Slow completed server-side in
  about 311 ms, so 450 ms covers it with margin. One attempt keeps 450 × 1 ≤ 650 and avoids duplicate
  server work after a caller abort. *(One justified choice; others within the budget are valid if argued
  from your W1.10 evidence.)*
* Routing: the page calls the relative path `/api/boards/reference` on the same origin. Service
  `foundation` selects `app: foundation`, port 8080 → named target `http`. There is no separate API host
  and no CORS.

> **Look-for:** the final environment is consistent everywhere in the README, and the deadline/retry
> choice is argued from measured W1.10 timings, not just stated.

## Deployment revision and review
* Configuration commit (known-good, full): `EXAMPLEa1b2c3d4e5f60718293a4b5c6d7e8f9012345678`
* Reviewer and decision: `learner-03`, approved (`evidence/review-request.md`)
* Argo revision / sync / health: `EXAMPLEa1b2c3…`, Synced, Healthy (`evidence/argo-get.txt`)
* Later revisions: bad `EXAMPLEd4e5…` → corrective `EXAMPLEf6a7…` → env change `EXAMPLE1122…` (final)

## Startup and verification
| Check | Command | Expected | Actual (time, request ID) |
|---|---|---|---|
| Health | `curl http://127.0.0.1:18081/healthz` | 200 Healthy | 10:06Z, 200 Healthy |
| Reference | page + `/api/boards/reference` | 200, 3×3, 6 moves, foundation-observe-a, env | 10:07Z, 200, `EXAMPLE-c41d…`, workshop-blue |
| Missing | `/api/boards/missing` | 404 NOT_FOUND | 10:08Z, 404 NOT_FOUND, `EXAMPLE-55e0…` |
| Grafana | `{job="academy-w110", session="<our session>"} \| json \| request_id="EXAMPLE-c41d…"` | matching row | 1 row, status 200 (`evidence/grafana-cluster-row.png`) |

> **Look-for:** the Actual column is filled from a **fresh** run with real request IDs, and it is never
> a copy of the Expected column.

## Controlled failure and recovery
* Bad revision `EXAMPLEd4e5…`: selector `app: foundation-missing`. Prediction: the Pod stays healthy and
  the Service has no endpoints. Observed: Pod 1/1 Ready, endpointslice empty, fresh port-forward failed
  ("no matching Pod"). Old tunnel stopped first.
* Why not rebuild: the image is fine. The fault is the Service → Pod label match.
* Corrective revision `EXAMPLEf6a7…` (revert): synced, fresh port-forward, Reference 200
  `EXAMPLE-0b9e…`, matched in Grafana.
* Environment change blue → green: `academy/config-revision` 1 → 2 in the same commit. A new Pod
  started, and a fresh request shows `X-Lab-Environment: workshop-green`. A ConfigMap edit alone would
  not change the running process, which reads env only at start.

## Recovery procedure
* Restore the last reviewed configuration revision: `git revert <bad commit>` (or check out the
  known-good file in a new commit) → review → `../submit.sh "$P1_REVISION"` → `argocd --core app sync …
  --revision …` → stop any old port-forward → start a fresh one → repeat the verification table.

## Shutdown
* `podman stop "$P1_NAMESPACE-local"`; Ctrl-C on the port-forward. The facilitator releases the
  namespace after evidence review.

## BP items still pending
* Yalla scaffolding, BP pull request, BP deployment: **pending** (approved walkthrough not supplied).
  All deployment evidence above is from the local classroom environment.

## Not included in this submission
`publish/`, local runtime state, kubeconfig, credentials.
