# Unit 07 · Blast-Radius Analysis

## Predicted vs measured

| Experiment | Predicted failing | Measured failing | Gap |
|---|---|---|---|
| E1 Replica loss | none | none | none |
| E2 Shared identity provider down | `/api/Products`, `/rest/admin/application-configuration` | `/api/Products`, `/rest/admin/application-configuration` | none |
| E3 Shared identity provider hung | `/api/Products`, `/rest/admin/application-configuration` | `/api/Products`, `/rest/admin/application-configuration` | none |

**The gap is the finding.** My endpoint-level predictions matched in all three experiments, so the table above shows no gap. The gaps are in how the system failed, how fast, and what else failed:

1. **An outage I did not predict at all (the largest gap).** My plan assumed a replica fails only when it stops. In E2b, and again in a control run with no fault, one browser tab's Socket.IO long-poll outlived `proxy_read_timeout 15s`. With `proxy_next_upstream timeout` and `max_fails=1`, that ejected both healthy replicas, and `/`, `/api/Products` and the config route returned 502 for 10-11 s (results/probe-E2b.csv, results/probe-longpoll-control.csv, 68 "no live upstreams" lines in error.log). The two replicas share a failure mode in the edge configuration itself.
2. **I under-predicted the user effect.** I predicted 2 s (E2) and 10 s (E3) per call. In the browser, calls queue on 6 connections per host, so they took up to 10 s (E2) and 20 s (E3) to fail. The page showed an empty catalogue with no error message, which is worse for users than an error page.
3. **E2 was not one failure signature but three:** a 2.0 s connect timeout, then 0.8 s "Host is unreachable" once the ARP entry expired (05:04:31), then an instant "Connection refused" while idp was starting (05:04:55). I predicted only the first.
4. **E3 matched closely:** 500 after 10.0 s, the 10 s detection lag, and the late 200s I flagged as possible (8 per endpoint, 1.3-9.2 s).
5. **E1 matched, with a different rhythm:** I predicted a 2 s spike about every 10 s; it came about every 13 s (7 of 405 replica-routed requests).

## Radius

- **Role — who was affected:** **E2 and E3:** every user lost everything that needs data. That covers anonymous visitors (catalogue, search, languages) and logged-in customers (login, basket, checkout, order history), plus anyone using the API directly. Nobody was told: the page loaded but showed an empty shop ("0 of 0", "placeholder"). In E3 each attempt also cost the user 10 to 20 s.

**E1:** nobody lost a function. 7 of 405 replica-routed requests (about 1.7%) waited 2 s.

**Not predicted:** with no fault at all, one ordinary user keeping a tab open for more than 15 s caused 10 to 11 s of 502 for every user on every replica-routed route. The radius of one user's normal behaviour was everyone.
- **Location — which services and data:** **E2 and E3: 100% of the API surface was lost on both replicas.** The probe saw 2 of 2 API endpoints fail; the browser saw all 6 distinct data calls fail. Both Juice Shop replicas and their data stayed intact and reachable; only the identity check in front of them failed. No data was lost or corrupted: nothing was written, and the idp approves every request.

**Unaffected:** / (the static shell), which has no auth_request, and /edge-health, which checks nothing.

**Single points identified:**
- idp: one instance, on the path of every /api and /rest call.
- the edge: one nginx and one configuration, on the path of all traffic, including the long-poll failure that took out both replicas at once.
- **Time — for how long:** - **E1:** fault 05:01:14 to 05:02:15 (61 s). The user-visible effect was 7 requests delayed 2.0 s, spread over the fault. juice-a served traffic again 5 s after its start (05:02:20).
- **E2:** fault 05:03:54 to 05:04:55 (61 s). Failures from the first tick (05:03:55, each in 2 s, later 0.8 s) until the start. Recovery on the first tick after the start, with no lingering errors.
- **E3:** fault 05:06:34 to 05:07:35 (61 s). Failed responses came back from 05:06:45 to 05:07:35. The first 10 s of the outage were invisible (requests hanging, not failing). Requests in flight at the unpause completed late, up to 9.2 s.
- **Browser:** each API call took up to 10 s (E2) or 20 s (E3) to fail.
- **Long-poll ejection:** 10 to 11 s of total 502 each time it happened (once in E2b, once in the control).

In every case the outage ended only because I restored the service; nothing in the system would have restored it.

## In a larger system

Scale the same design to 3 availability zones, 40 services and one identity provider checked on every API call:

- **An IdP outage (E2)** removes 100% of API traffic in all 3 zones at the same moment. Zone redundancy triples the cost but adds nothing against this failure.
- **A hung IdP (E3) with a 10 s check timeout** is worse at scale. At 1,000 API requests/s, about 10,000 requests are held open at once. That would exhaust connection limits (this edge allows `worker_connections 1024`), so even routes that need no identity, and the health endpoint itself, would start queueing. A slow dependency would become a full outage of the edge tier. (This is an extrapolation; the lab only reached about 20 concurrent hung requests.)
- **A static health check** keeps load balancers routing into the dead path and autoscaling reporting healthy, so nothing self-heals.
- **If health checks authenticate against the IdP** (the unit's worked case), every zone is marked unhealthy at once, and the static tier goes down too.
- **The long-poll / max_fails interaction** would not be a rare event: with thousands of open tabs, replicas would be ejected continuously, giving intermittent all-zone 502s that look random.

## Task 4 · One change to reduce the radius

**Decision: fail open for the anonymous storefront's catalogue reads; fail closed for everything else.**

- **The change:** a new regex location in edge/nginx.conf (results/task4.diff) serves GET/HEAD on /api/Products, /api/Quantitys, /rest/products/search, /rest/languages and /rest/admin/application-(configuration|version) without `auth_request`. `limit_except GET { deny all; }` refuses any other method on those paths (`POST /api/Products` → 403 after the reload).
- **Unchanged:** every other /api and /rest call, including login, basket, orders, users and challenges, still goes through /_auth and still fails closed.
- **Why this route list:** it is exactly the set of calls the anonymous storefront made at baseline (shown by the browser capture).
- **Why this rather than a shorter timeout:** a 1 s timeout would make failures faster, but not fewer. The shop would still be empty during an IdP outage. With this change, browsing keeps working, and a hung IdP no longer touches the catalogue at all.
- **Trade-off:** these six route families no longer receive whatever the identity layer enforces. In a real system that could be token revocation, bot and rate controls, tenant scoping or audit logging. The data is public catalogue data, so I accept it there. But one of the paths is named /rest/admin/application-configuration, and serving it without identity is now a permanent decision that needs a content review, not an accident. Product edits through the edge (PUT/POST on /api/Products) are refused, which is a functional loss for anyone editing products through this edge.
- **Re-measured as E2b, repeating the worse fault (E3's pause, 05:12:04 to 05:13:05):** both probed API endpoints went from 66% 200 in E3 (59% in E2) to 93% 200. The worst successful catalogue latency was 0.076 s, against 10.04 s in E3, and the browser showed the full product grid while idp was paused (E2b-browser.png). All 9 remaining failures per endpoint were 502s at 05:12:33 to 05:12:42 from the long-poll ejection, which also hit /. None came from identity.
- **Note on the table below:** it compares E2b with E2, as the page builds it. The fairer baseline is E3, the fault E2b repeated.

Diff: `results/task4.diff`

### Re-measured (E2b)

| Endpoint | 200 rate before (E2) | 200 rate after (E2b) | Worst latency after |
|---|---|---|---|
| `/edge-health` | 100% | 100% | 0.02 s |
| `/` | 100% | 93% | 0.01 s |
| `/api/Products` | 59% | 93% | 0.08 s |
| `/rest/admin/application-configuration` | 59% | 93% | 0.03 s |

## What the change did not fix

- **The probe overstates the fix.** Both API endpoints the probe hits are now exempt from identity, but every protected route still fails closed and still hangs. In E2b, /api/Challenges failed after 9.96 s and 19.97 s, and login, basket and checkout would be unusable during an IdP outage.
- **idp is still a single instance**, and its 10 s read timeout is unchanged.
- **/edge-health still returns a static 200**, so no monitor would notice an outage.
- **Exposed, not caused, by Task 4: the long-poll ejection.** location / was not edited, but the change let the app boot far enough during an outage to open Socket.IO. With no fault (probe-longpoll-control.csv), one open tab produced 33 failed requests: 502 on /, /api/Products and the config route for 11 s. error.log has 68 "no live upstreams" lines in total. Next change: a `location /socket.io/` with `proxy_read_timeout 60s` and `proxy_next_upstream off`, so a long-poll is never counted as a replica failure.
- **Recovery is still manual** (`restart: "no"`).
- **The fail-open list is hard-coded.** A storefront route that Juice Shop adds later would fail closed silently until someone updates it.
