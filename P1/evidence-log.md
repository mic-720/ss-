# Project 1 evidence log (REFERENCE EXEMPLAR: illustrative values, not a solution)

Team: `p1-team-a` · Learners: `learner-01` (L1), `learner-02` (L2) · Namespace: `p1-team-a` (example)

| Time (UTC) | Milestone | Operator / predictor | Observation (command, result, identifiers) | Evidence file |
|---|---|---|---|---|
| 13:20 | 1 baseline | L1 operates / L2 predicts | Expectations written **before** running: page loads; Reference → HTTP 200, 3×3 board, 6 initial moves; `/healthz` → `Healthy`; `X-Lab-Release: foundation-observe-a`; `X-Lab-Environment` matches intended `workshop-blue`; Missing → 404 `NOT_FOUND` (not retried). Path: browser → Service `foundation:8080` → selected Pod → page + `/api/boards/reference` (relative, same origin); logs go separately to Loki. Reviewer: `learner-03`. Later game intention: treasure hunt (action = move; state = position/moves/collected; finish = exit with treasure, or budget 0). | `baseline.md` |
| 14:35 | 2 local image ID | L2 operates / L1 predicts | `dotnet publish` OK; `podman build --pull=never` OK; `podman image inspect … '{{.Id}}'` → `sha256:EXAMPLE9b1e…4c2a`. `curl /healthz` → `Healthy`. `curl -D local-headers.txt …/api/boards/reference` → 200, `X-Request-Id: EXAMPLE-7f3a…`, release `foundation-observe-a`, env `workshop-blue`. Browser click on Reference gives the same body. Same request ID found in Grafana with `session=` our `P1_SESSION`. `client.json` kept at 450/0: W1.10 Slow took ~311 ms server-side, so 450 ms leaves margin and 450 × (0+1) = 450 ≤ 650. | `local-headers.txt`, `local-board.json`, `podman-logs.txt`, `grafana-local-row.png` |
| 15:40 | 3 review decision | L1 operates / L2 predicts | Facilitator import reported runtime ID `sha256:EXAMPLE9b1e…4c2a` (**matches** local). `resources.yaml`: image → imported label; Loki → cluster URL variable value; `LAB_SESSION` set; `LAB_ENV=workshop-blue`; replicas 1 and processor setting unchanged. Commit `EXAMPLEa1b2c3…` (full SHA in README). `learner-03` decision: **approved**, after checking that the diff changes only these 4 fields. | `review-request.md`, `git-log.txt` |
| 10:05 (Fri) | 4 Argo revision / Pod image / endpoint / response / Grafana row | L2 operates / L1 predicts | `argocd app get` → Synced/Healthy at `EXAMPLEa1b2c3…`; Pod `imageID` = `…EXAMPLE9b1e…4c2a`; endpointslice has 1 ready address on port 8080. Port-forward `18081:8080` (tests the kubectl → Service → Pod tunnel only, not a public ingress). `/healthz` Healthy; Reference 200, `X-Request-Id: EXAMPLE-c41d…`. Grafana query with that `request_id` returns 1 row: `status 200, release foundation-observe-a, environment workshop-blue`. | `../running-pods.json`, `argo-get.txt`, `endpoints.txt`, `cluster-headers.txt`, `grafana-cluster-row.png` |
| 11:30 (Fri) | 5 failure + recovery | L1 operates / L2 predicts | **Prediction:** the Pod stays Ready (probes hit the Pod directly), but the Service selects nothing, so endpoints are empty and a new port-forward fails. Bad commit `EXAMPLEd4e5…` (`app: foundation-missing`). **Observed:** Pod 1/1 Running; endpointslice shows no endpoints; new `port-forward service/foundation` fails because no Pod matches the selector. Old tunnel stopped first. Rebuilding would not help because the image is unchanged and the fault is in the Service selector. Corrective commit `EXAMPLEf6a7…` (reverts the bad commit), synced; fresh port-forward; Reference 200 `X-Request-Id: EXAMPLE-0b9e…`, matched in Grafana. **Env change:** blue → green, `academy/config-revision` 1 → 2 in the same commit `EXAMPLE1122…`; a new Pod was created; fresh response shows `X-Lab-Environment: workshop-green`. | `failure-endpoints.txt`, `failure-portforward.txt`, `recovered-headers.txt`, `grafana-recovered-row.png`, `env-change-headers.txt` |
| 13:10 (Fri) | 6 peer reproduction | `learner-03` operates | Peer followed README from a fresh folder: build OK; new image ID `sha256:EXAMPLE5d0c…` **differs** from ours. Reported as different, not claimed identical. Source checksum and `Containerfile`/config compared: identical, so the difference is attributed to build metadata. Deployed image remains our reviewed `…9b1e…4c2a`. Board contract verified: 200, 6 moves, same release. | `peer-reproduction.md` |

> **Look-for:**
> * Predictions are written **before** each run (M1, M5), not filled in afterwards.
> * Each row ties together immutable identities: image **ID** (not just the label), full commit SHA,
>   Argo revision, Pod `imageID`, request ID. A row that only says "deployed OK" is not evidence.
> * Grafana evidence is a real query result with the *same* request ID. Raw `kubectl logs` output must
>   be labelled as stdout, not Grafana.
> * The failure row includes **all three** observations (healthy Pod, empty endpoints, failed fresh
>   port-forward) and explains why a rebuild would not fix it.
> * The peer row reports a differing image ID honestly.
> * Weak version: screenshots of the static page only, a reused W1.10 capture, an old tunnel used as
>   proof after the selector change, or BP/Yalla described as done.

## Individual reflection

**learner-01:** Contribution: Containerfile walkthrough (base/COPY/listener/entrypoint) and the M5
selector fault. Assistance: facilitator explained `imagePullPolicy: Never` for the import. Status:
packaging *demonstrated independently*; GitOps sync *demonstrated with a prompt*. Next step: read a
selector mismatch from `kubectl describe service` without a hint.

**learner-02:** Contribution: `resources.yaml` edits and the blue → green change. Assistance: none
beyond the course book. Unseen variation answered from observation: a changed env file without a new
Pod would show the old `X-Lab-Environment` because the process reads env only at start. Next step:
compare Argo "Synced" with "Healthy" on a failing probe.

**BP items still pending (both):** Yalla scaffolding, BP pull request, BP deployment. The approved
walkthrough was unavailable, so all deployment evidence is local classroom evidence.

> **Look-for:** two separate reflections (shared artifact, individual understanding); a named
> contribution; honest status per outcome; BP scope labelled pending.
