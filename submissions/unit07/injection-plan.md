# Unit 07 · Fault Injection Plan

- **Student:** Oscar Mejia
- **Environment:** Docker Desktop + WSL 2 (Windows)
- **Target:** labs/unit07 (compose project `u07`), 127.0.0.1:8080 only — nonproduction
- **Written before any fault was injected.**

## Steady state

Measured at station 3 (results/probe-baseline.csv, 2026-12-14T04:58:25Z to 04:58:52Z, 28 probe ticks): 112 of 112 requests returned 200 (4 of 4 endpoints on every tick). Worst latency 0.052 s (/api/Products); /edge-health under 0.008 s. served_by alternates between 172.28.7.11 and 172.28.7.12 on /, /api/Products and /rest/admin/application-configuration (14/14, 15/13, 13/15). Steady state for this lab = every endpoint returns 200 within 0.5 s and both replicas serve traffic.

## Experiments

### E1 · Replica loss

| Item | Plan |
|---|---|
| Fault | `docker compose stop juice-a` for 60 s |
| Restore | `docker compose start juice-a` |
| Hypothesis | If juice-a stops, users see no errors, because `upstream juice` lists juice-b as well and `proxy_next_upstream error timeout http_502 http_503` retries the other replica. Not free, though: the stopped container's address (172.28.7.11) no longer answers, so I expect a request routed to it to wait up to `proxy_connect_timeout 2s` before nginx retries on juice-b (or fail immediately if the kernel answers host-unreachable). `max_fails=1 fail_timeout=10s` then marks juice-a down for 10 s, so I expect one slow request roughly every 10 s, not every other request. When juice-a restarts, its port is closed while Juice Shop boots, so connections are refused instantly and retried with no visible delay. |
| Predicted failing endpoints | none |
| Predicted worst latency / user effect | Worst latency about 2 s (the connect timeout) on /, /api/Products or /rest/... roughly once per 10 s; all other requests under 0.1 s. A user sees an occasional slow load, never an error. |
| Expected detection | Nothing alerts: /edge-health stays 200 and every probe row stays 200. Only the probe's seconds column (about 2 s spikes) and the edge logs show it: error.log should log a connect timeout or host-unreachable for 172.28.7.11:3000, and access.log lines with upstream="172.28.7.11:3000, 172.28.7.12:3000" within 1-2 s of the stop. |
| Abort condition | Stop and restore (docker compose start juice-a) if any probe endpoint other than a single tick returns non-200, if juice-b also stops, if any container outside project u07 changes state, or if the host becomes unresponsive. |

### E2 · Shared identity provider down

| Item | Plan |
|---|---|
| Fault | `docker compose stop idp` for 60 s |
| Restore | `docker compose start idp` |
| Hypothesis | If idp stops, every /api and /rest call fails even though both replicas are healthy, because `location /api/` and `location /rest/` both have `auth_request /_auth`, and /_auth is `proxy_pass http://idp:8081/validate` with no second identity server. auth_request turns a failed subrequest (no response) into HTTP 500. I expect /api/Products and /rest/admin/application-configuration to return 500 after up to 2 s (`proxy_connect_timeout 2s` in /_auth), while / (static SPA, no auth_request) and /edge-health (`return 200`) stay 200. The two redundant replicas do not help: they share one identity dependency. |
| Predicted failing endpoints | `/api/Products`, `/rest/admin/application-configuration` |
| Predicted worst latency / user effect | API calls: HTTP 500 after up to ~2 s each. In the browser the shell (header, menu) loads from /, but the product grid stays empty, because every data call the page makes is under /api or /rest (I logged them at baseline: /rest/admin/application-configuration, /rest/products/search, /api/Quantitys/, /rest/languages, /api/Challenges/). |
| Expected detection | The probe shows 500 on both API endpoints within 1-2 ticks of the stop. /edge-health stays 200 throughout, so an uptime monitor polling it would never fire (a silent outage). error.log should log a connect failure to idp:8081 "while connecting to upstream" with subrequest "/_auth" and "auth request unexpected status". Recovery should be immediate after start, because idp comes back on the same fixed address 172.28.7.20 that nginx resolved at startup. |
| Abort condition | Stop and restore (docker compose start idp) if / or /edge-health starts failing (the fault would be wider than intended), if any container other than idp changes state, if the host becomes unresponsive, or if API calls are still failing 30 s after start (then docker compose restart edge and note it). |

### E3 · Shared identity provider hung

| Item | Plan |
|---|---|
| Fault | `docker compose pause idp` for 60 s |
| Restore | `docker compose unpause idp` |
| Hypothesis | If idp is paused (frozen, not dead), every /api and /rest call hangs for about 10 s and then fails with 500. A paused container's kernel network stack still completes the TCP handshake, so `proxy_connect_timeout 2s` never fires. nginx then waits the full `proxy_read_timeout 10s` in /_auth for a response that never comes. A hung dependency is worse than a dead one: the same requests fail, but each one holds a connection for 10 s, and a user waits 10 s for nothing. / and /edge-health stay 200 and fast. |
| Predicted failing endpoints | `/api/Products`, `/rest/admin/application-configuration` |
| Predicted worst latency / user effect | API calls: 500 after about 10 s (the /_auth proxy_read_timeout), so about 10 requests are in flight at any moment. Browser: spinner or a blank grid for 10+ s, then empty. Requests still in flight when idp is unpaused may complete late with 200. |
| Expected detection | Slower than E2: the probe records the first failure only about 10 s after the pause, because nothing fails until the read timeout. /edge-health stays 200 (no alert). error.log should show "upstream timed out (110: ...) while reading response header from upstream" for idp:8081 /validate (subrequest /_auth), 10 s after each request started. |
| Abort condition | Unpause immediately (docker compose unpause idp) if / or /edge-health degrades, if edge stops accepting connections (worker_connections exhausted), if anything outside u07 changes state, or if the host becomes unresponsive. |

## Scope and safety

Target: only compose project u07 (labs/unit07): containers u07-edge-1, u07-idp-1, u07-juice-a-1, u07-juice-b-1 on network u07_lab (172.28.7.0/24). The edge publishes only 127.0.0.1:8080; nothing binds 0.0.0.0, and Juice Shop (deliberately vulnerable) is never exposed beyond localhost. Nonproduction: a lab on my own Windows machine (Docker Desktop, WSL 2 backend). Out of scope: every other container, network and image on this host (e.g. the lab5 network and its containers), the host OS, and any remote system. One fault at a time, 60 s each, each with a named restore command and abort condition. I confirm nothing outside u07 is touched by filtering the event recorder to label com.docker.compose.project=u07 and checking `docker ps` before and after; any change outside u07 triggers the abort. Images: bkimminich/juice-shop:v20.0.0 and nginx:stable-alpine, pulled through mirror.gcr.io because Docker Hub rejected this machine's stored login, and tagged locally under the compose names (digests in results/images.txt). The probe runs from Git Bash on Windows against 127.0.0.1:8080.
