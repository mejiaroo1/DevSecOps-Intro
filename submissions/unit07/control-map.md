# Unit 07 · Control Map

| # | Observed behaviour | Control that produced it | Layer | Depends on | Logged? |
|---|---|---|---|---|---|
| 1 | E1: traffic continued on juice-b when juice-a stopped. 540/540 probe requests were 200. | upstream failover (max_fails, proxy_next_upstream) | Availability | edge (one nginx) and juice-b; `server juice-a:3000 max_fails=1 fail_timeout=10s` plus `proxy_next_upstream error timeout http_502 http_503` | Yes |
| 2 | E1: one replica-routed request about every 13 s took 2.0 s (7 of 405) before succeeding on juice-b. | proxy_connect_timeout 2s | Availability | edge; a stopped container's IP does not refuse, it times out | Yes |
| 3 | E2: all /api and /rest calls returned 500 (55 each) while both replicas were healthy; / and /edge-health stayed 200. | auth_request → idp /validate | Authentication | idp, one instance at 172.28.7.20, shared by both replicas (`location /api/ { auth_request /_auth; ... }`) | Yes |
| 4 | E3: every /api and /rest call was held 10.0 s, then got 500 (46 each); 8 calls in flight at unpause got a late 200. | /_auth proxy_read_timeout 10s | Recovery | idp; a paused container still completes the TCP handshake, so the 2 s connect timeout never fires | Yes |
| 5 | /edge-health returned 200 on every tick of E1, E2, E3 and E2b while the API was down. | /edge-health static 200 | Detection | nothing: `return 200 "edge ok"` checks neither replicas nor idp | No |
| 6 | E2/E3: the SPA shell (/) loaded but showed "0 of 0" products and a "placeholder" language label, with no error shown to the user. | Other (describe) | Detection | `location / { proxy_pass http://juice; }` has no auth_request, so the shell loads while its data calls fail; the front end hides 500s | Partly |
| 7 | Unplanned: with no fault, one browser tab open >15 s made both replicas "temporarily disabled", and every replica route returned 502 for 10-11 s (E2b 05:12:33-42; control 05:15:02-13). | upstream failover (max_fails, proxy_next_upstream) | Availability | edge timeout settings shared by both replicas: Socket.IO long-poll (about 25 s) exceeds `proxy_read_timeout 15s`; `proxy_next_upstream timeout` plus `max_fails=1` counts the timeout as a replica failure | Yes |
| 8 | E1/E2: stopped containers stayed down for the full 60 s and returned only on a manual start. juice-a served again 5 s after start; idp at the next tick. | restart: "no" policy | Recovery | operator (manual docker compose start) | Yes |
| 9 | E2 recovered on the first tick after idp started: nginx reused 172.28.7.20, which it resolved once at load. | Other (describe) | Recovery | compose `ipv4_address: 172.28.7.20` (fixed IP); nginx does not re-resolve `idp` | Partly |
| 10 | No experiment traffic left the host; the shop was reachable only at 127.0.0.1:8080; containers outside u07 were unchanged (docker-ps-before/after.txt). | 127.0.0.1 port binding | Containment | compose `ports: "127.0.0.1:8080:80"` | Partly |

## Independence verdict (vendor · failure mode · operator)

The two replicas are redundant, but they are independent only against one failure: a single Juice Shop process dying (E1). Applying the three tests:

- **Vendor.** Both replicas run the same image, bkimminich/juice-shop:v20.0.0 (one digest, from one registry path, mirror.gcr.io in my run). The edge and the idp are both nginx:stable-alpine. A bad image, or a registry or credential failure (which happened here: Docker Hub rejected the login), hits both replicas and both nginx roles at once.
- **Failure mode.** Every request to either replica passes through one edge container with one nginx.conf. Every /api and /rest call needs one idp (`auth_request /_auth` → `http://idp:8081/validate`, one server, no fallback). E2 and E3 failed 100% of API calls on both replicas; the replicas did not matter. The no-fault control showed one edge timeout setting (`proxy_read_timeout 15s` plus `proxy_next_upstream timeout` plus `max_fails=1`) can mark both replicas down together. They also share one Docker host, one bridge network (u07_lab) and one Docker Desktop VM.
- **Operator.** One person, one compose file, one `docker compose` command. A `docker compose down`, a bad edge reload or a bad config edit takes out both replicas, as does the `restart: "no"` policy that left a stopped service down until I started it by hand.

**Verdict:** not independent. The identity check, the edge, the host, the image and the operator are common-mode dependencies. Losing any of them removes both "redundant" copies at once, so the common-mode term dominates, as the unit's 0.01 vs 0.0001 example says. A second idp (or caching recent validations at the edge) and a second edge would remove more risk than a third replica.

## Control that slowed or endangered recovery

Three controls made recovery slower or less safe:

- **`proxy_read_timeout 10s` in /_auth (the worst).** It turned a hung idp into a 10 s wait on every API call. It delayed the first visible failure by 10 s (E3: pause at 05:06:34, first 500 at about 05:06:45), and it held about 10 to 20 concurrent probe connections open, plus 10 to 20 s waits in the browser. A dead idp failed in 2 s, a hung one in 10 s, so the more ambiguous failure was also the slower one.
- **`/edge-health` returning a static 200.** It makes recovery start late, because nothing would page anyone: it reported healthy through every experiment, including 60 s with no working API.
- **`max_fails=1 fail_timeout=10s` with `proxy_next_upstream timeout` and `proxy_read_timeout 15s`.** This is unsafe: a long-poll that is slow by design counts as a replica failure. Two such polls eject both replicas, so healthy replicas sit out a full fail_timeout of 502s (`no live upstreams`).

In production, `restart: "no"` would also make every recovery manual (correct for the experiment, wrong outside it).
