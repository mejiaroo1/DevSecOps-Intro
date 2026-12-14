# Unit 07 · Observed Timeline

Evidence: `results/probe-E1.csv`, `probe-E2.csv`, `probe-E3.csv`, `docker-events.csv`, `access.log`, `error.log`. All times UTC.

## Timestamped events

| Time (UTC) | What happened | Source |
|---|---|---|
| 2026-12-14T05:01:14Z | container u07-juice-a-1: kill | docker-events.csv |
| 2026-12-14T05:01:14Z | container u07-juice-a-1: stop | docker-events.csv |
| 2026-12-14T05:01:14Z | container u07-juice-a-1: die | docker-events.csv |
| 2026-12-14T05:02:15Z | container u07-juice-a-1: start | docker-events.csv |
| 2026-12-14T05:03:54Z | container u07-idp-1: kill | docker-events.csv |
| 2026-12-14T05:03:55Z | container u07-idp-1: stop | docker-events.csv |
| 2026-12-14T05:03:55Z | container u07-idp-1: die | docker-events.csv |
| 2026-12-14T05:03:55Z | /api/Products → HTTP 500 after 2.0 s | probe-E2.csv |
| 2026-12-14T05:03:55Z | /rest/admin/application-configuration → HTTP 500 after 2.0 s | probe-E2.csv |
| 2026-12-14T05:04:55Z | container u07-idp-1: start | docker-events.csv |
| 2026-12-14T05:04:56Z | /rest/admin/application-configuration → 200 again | probe-E2.csv |
| 2026-12-14T05:04:56Z | /api/Products → 200 again | probe-E2.csv |
| 2026-12-14T05:06:34Z | container u07-idp-1: pause | docker-events.csv |
| 2026-12-14T05:06:35Z | /api/Products → HTTP 500 after 10.0 s | probe-E3.csv |
| 2026-12-14T05:06:35Z | /rest/admin/application-configuration → HTTP 500 after 10.0 s | probe-E3.csv |
| 2026-12-14T05:07:26Z | /rest/admin/application-configuration → 200 again | probe-E3.csv |
| 2026-12-14T05:07:26Z | /api/Products → 200 again | probe-E3.csv |
| 2026-12-14T05:07:35Z | container u07-idp-1: unpause | docker-events.csv |
| 2026-12-14T05:10:10Z | container u07-idp-1: pause | docker-events.csv |
| 2026-12-14T05:11:10Z | container u07-idp-1: unpause | docker-events.csv |
| 2026-12-14T05:12:04Z | container u07-idp-1: pause | docker-events.csv |
| 2026-12-14T05:13:05Z | container u07-idp-1: unpause | docker-events.csv |

## E1 · Replica loss — per endpoint

| Endpoint | Requests | 200 rate | Worst latency | First failure | Last failure | Served by |
|---|---|---|---|---|---|---|
| `/edge-health` | 135 | 100% | 0.02 s | — | — | — |
| `/` | 135 | 100% | 2.01 s | — | — | 172.28.7.11 172.28.7.12 |
| `/api/Products` | 135 | 100% | 2.02 s | — | — | 172.28.7.12 172.28.7.11 |
| `/rest/admin/application-configuration` | 135 | 100% | 2.02 s | — | — | 172.28.7.11 172.28.7.12 |

## E2 · Shared identity provider down — per endpoint

| Endpoint | Requests | 200 rate | Worst latency | First failure | Last failure | Served by |
|---|---|---|---|---|---|---|
| `/edge-health` | 135 | 100% | 0.03 s | — | — | — |
| `/` | 135 | 100% | 0.02 s | — | — | 172.28.7.11 172.28.7.12 |
| `/api/Products` | 135 | 59% | 2.01 s | 2026-12-14T05:03:55Z | 2026-12-14T05:04:55Z | 172.28.7.12 172.28.7.11 |
| `/rest/admin/application-configuration` | 135 | 59% | 2.02 s | 2026-12-14T05:03:55Z | 2026-12-14T05:04:55Z | 172.28.7.11 172.28.7.12 |

## E3 · Shared identity provider hung — per endpoint

| Endpoint | Requests | 200 rate | Worst latency | First failure | Last failure | Served by |
|---|---|---|---|---|---|---|
| `/edge-health` | 137 | 100% | 0.01 s | — | — | — |
| `/` | 137 | 100% | 0.02 s | — | — | 172.28.7.12 172.28.7.11 |
| `/api/Products` | 137 | 66% | 10.04 s | 2026-12-14T05:06:35Z | 2026-12-14T05:07:25Z | 172.28.7.11 172.28.7.12 |
| `/rest/admin/application-configuration` | 137 | 66% | 10.03 s | 2026-12-14T05:06:35Z | 2026-12-14T05:07:25Z | 172.28.7.12 172.28.7.11 |

## What alerted, what did not, and how long each took

There is no alerting system in the lab, so "alerted" means which signal changed and when: the probe (a synthetic user), /edge-health (what an uptime monitor polls), error.log/access.log, and docker-events.csv.

- **E1 (stop juice-a 05:01:14Z):** nothing that alerts on errors would have fired. /edge-health was 200 on 135/135 ticks and every probe row was 200. The only signal was latency: 7 of 405 replica-routed requests took 2.0 s (05:01:15, 05:01:16, 05:01:28, 05:01:42, 05:01:55, 05:02:08). The first came 1 s after the stop, then about every 13 s, as juice-a's 10 s fail_timeout expired and one request tried it again. error.log recorded it at 05:01:17 ("upstream timed out ... while connecting to upstream", 172.28.7.11:3000, then "upstream server temporarily disabled"). A latency alert at >1 s would have fired within 2 s; an error-rate alert never.
- **E2 (stop idp 05:03:54Z):** the probe's first 500 is the request sent at 05:03:55, which returned 2.0 s later (05:03:57), so detection took about 3 s. /edge-health stayed 200 on 135/135 ticks: an uptime monitor would never have fired, for a full API outage. error.log logged every failure from 05:03:57. The first 200 came at 05:04:56, the first tick after the start (05:04:55Z).
- **E3 (pause idp 05:06:34Z):** detection was 10 s slower than E2. The first failing request was sent at 05:06:35 but its 500 only came back at about 05:06:45, when the /_auth read timeout fired. The probe CSV timestamps each row at send time, which hides that 10 s lag. /edge-health again stayed 200 (137/137). error.log's first line is at 05:06:45. Requests sent in the last 9 s before the unpause did not fail: they waited and then got 200, late (1.3 to 9.2 s).
- **Not planned:** in E2b and in a no-fault control run, every replica-routed endpoint, including the unauthenticated /, returned 502 for 10 to 11 s (05:12:33 to 05:12:42 and 05:15:02 to 05:15:13). /edge-health stayed 200. Cause: see control-map row 7.

**Run notes (deviations, for the record).** (1) Docker Hub rejected this machine's stored login, so the two images were pulled from mirror.gcr.io and tagged locally under the compose names; digests are in results/images.txt. (2) After Task 4, my first E2b attempt paused idp from 05:10:10Z to 05:11:10Z with no probe recording, because of a shell-variable error in my script. It appears in docker-events.csv, but no measurement is claimed from it. E2b was then re-run correctly (05:12:04Z to 05:13:05Z). (3) The probe ran from Git Bash on Windows against 127.0.0.1:8080: 28 ticks in 30 s at baseline, so one tick is about 1.07 s.

## What a user saw

Screenshots were taken with headless Chrome against http://127.0.0.1:8080. The API calls each page made, with status and duration, are in results/E2-browser-calls.txt, E3-browser-calls.txt and E2b-browser-calls.txt.

- **Baseline** (baseline-browser.png, 04:59:18Z): the full shop with the product grid and the welcome dialog.
- **E2** (E2-browser.png, 05:04:21Z, 27 s into the stop): the header, menu and "All Products" bar render, but the grid reads "0 of 0", the language label shows "placeholder", and there is no error message. All 12 data calls returned 500. They took 1.97 s, 3.97 s, 5.98 s, 7.98 s and 9.98 s, because Chrome allows 6 connections per host, so each 2 s failure queued behind the last.
- **E3** (E3-browser.png, 05:07:05Z, 31 s into the pause): the same empty shop. The calls returned 500 after 9.97 s and 19.98 s, again because of the 6-connection queue.

A user in E2 or E3 would conclude the shop has no products, not that it is down.

- **E2b** (E2b-browser.png, 05:12:36Z, 32 s into the pause, with the Task 4 change): the product grid renders normally. The catalogue calls returned 200 in 0.02 to 0.19 s; only /api/Challenges (the Score Board check, still behind identity) failed, after 9.96 s and 19.97 s.

## Log evidence

Every experiment was recorded. access.log has one line per request (status, upstream, ustatus, rt). error.log has the cause, which access.log alone does not show: on a failed /_auth check access.log says `upstream=-`, so only error.log names idp.

- **E1, access.log:** `2026-12-14T05:01:17+00:00 "GET / HTTP/1.1" status=200 upstream=172.28.7.11:3000, 172.28.7.12:3000 ustatus=504, 200 rt=2.004`. The user got a 200, but only after a 2 s failed attempt on juice-a.
- **E1, error.log:** `[error] upstream timed out (110: Operation timed out) while connecting to upstream ... upstream: "http://172.28.7.11:3000/"`, followed by `[warn] upstream server temporarily disabled`.
- **E2, error.log:** `2026/12/14 05:04:31 [error] 30#30: *1456 connect() failed (113: Host is unreachable) while connecting to upstream ... request: "GET /api/Products HTTP/1.1", subrequest: "/_auth", upstream: "http://172.28.7.20:8081/validate"`, followed by `auth request unexpected status: 502`. Until 05:04:31 the same failure was logged as "upstream timed out (110) while connecting" (2.0 s). Once the ARP entry expired it became "113: Host is unreachable" (about 0.8 s), and at 05:04:55 one "111: Connection refused" while idp was starting.
- **E2, access.log:** `2026-12-14T05:04:00+00:00 "GET /api/Products HTTP/1.1" status=500 upstream=- ustatus=- rt=2.000`.
- **E3, error.log:** `2026/12/14 05:06:45 [error] 30#30: *2090 upstream timed out (110: Operation timed out) while reading response header from upstream ... request: "GET /api/Products HTTP/1.1", subrequest: "/_auth", upstream: "http://172.28.7.20:8081/validate"`. The words "while reading response header" distinguish a hung idp from a dead one ("while connecting").
- **Unplanned 502s, error.log:** `[error] upstream timed out (110: Operation timed out) while reading response header from upstream ... request: "GET /socket.io/?EIO=4&transport=polling...", upstream: "http://172.28.7.12:3000/..."`, followed by `[error] no live upstreams while connecting to upstream ... request: "GET / HTTP/1.1", upstream: "http://juice/"` (68 "no live upstreams" lines in total).
- **Container events:** docker-events.csv records every stop, start, pause and unpause with epoch timestamps that match the probe windows.
