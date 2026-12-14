# ADR-018 (reduce): Remove operational and file-listing endpoints from the public listener

**Status:** Proposed (2026-12-13). This is the Lab 5.3 reduce recommendation.

**Context**

- **Threats:** T-14 (`/metrics`), T-15 (`/ftp`, `/encryptionkeys`, `/support/logs`), and indirectly T-04, since the only log today is world-readable.
- **Invariant:** I-6 (violated).
- **Boundary:** TB-1 → TB-4 on flows F7 and F8, which were missing from my first DFD.

Lab 5.3 found four entry points that have nothing to do with selling juice, and every one answered an anonymous `GET` with 200 (`evidence/attack-surface/unauth-status.tsv`):

| Entry point | What it gives an anonymous caller |
| --- | --- |
| `GET /metrics` (`server.ts:714`) | Prometheus counters for requests, file uploads and the process |
| `GET /ftp` (`:292-294`) | A directory listing that includes `coupons_2013.md.bak`, `package.json.bak` and `package-lock.json.bak`. ZAP found these |
| `GET /encryptionkeys` (`:300-301`) | Key material directory listing |
| `GET /support/logs` (`:304-306`) | The morgan access log, which holds every request path and client IP |

Three more entry points widen F1 without a business reason: `/redirect` (an open-redirect surface), `/api-docs` (Swagger for the B2B API) and `/snippets` (training-only).

**Decision**

1. **Remove** `/encryptionkeys` and `/support/logs` from the application entirely. Key material belongs in Key Vault (F5a). Logs ship to Log Analytics on F12, and staff read them there under Lab 3 REQ-021 logging.
2. **Move** `/metrics` to a second listener bound to the VNet-internal interface, scraped by the monitoring agent inside TB-4. It answers 404 on the public listener.
3. **Remove** the `/ftp` directory listing. Any file customers genuinely need, such as the legal PDF, is served by name from static hosting, with no index and no `.bak` files deployed.
4. Restrict `/api-docs` and `/snippets` to non-production builds. Constrain `/redirect` to an allowlist of destination hosts.
5. Add a CI check: the build fails if `server.ts` mounts any of these paths on the public `app` (the same grep style as ADR-011's allowlist).

**What it costs**

- Operations loses "just curl `/metrics`" from a laptop and needs VNet access, or a dashboard, to read it.
- Support loses the browser-readable log and must use Log Analytics. This depends on the T-04 sink existing first.
- In the real Juice Shop, these endpoints are training challenges. Removing them would break those challenges, which is why this is a decision for the reference system and not a patch to Juice Shop.

**Alternatives rejected**

- **Put basic auth in front of `/metrics` and `/support/logs`.** The endpoints stay on the public listener with a shared password that will end up in a wiki. Rejected. T-14 and T-15 would turn into a credential-management problem.
- **WAF rules blocking these paths.** That treats a design problem as a filtering problem. One missed path variant (`/support/logs/`, URL encoding) reopens it. Rejected as primary. It is acceptable as an extra layer.
- **Leave them and monitor access.** The data is disclosed on the first request, and monitoring only tells us afterwards. Rejected.

**Validation evidence**

- **Today, the violation:** `evidence/attack-surface/unauth-status.tsv`, where all four return 200, and `evidence/zap/baseline.json`, where `/ftp/*.bak` appears.
- **After implementation:**
  - Negative: anonymous `GET /metrics`, `/encryptionkeys`, `/support/logs` and `/ftp` from TB-1 must return 404.
  - Positive: the monitoring agent inside TB-4 can still scrape `/metrics` on the internal port.

**Residual risk**

- **RR-18a.** The internal `/metrics` listener is still reachable by anything inside TB-4. If the app itself is compromised (CP-1 bypass), the attacker reads it anyway. This is accepted: the telemetry is low sensitivity once it is off the internet. Owner Oscar Mejia; review 2027-03-13.
- **RR-18b.** A future feature re-adds a `serveIndex` mount. Only the CI check catches that. Owner Oscar Mejia; review 2027-01-31.

**Links:** T-14, T-15, T-04 · I-6 · `attack-surface.md` EP-11 to EP-18 · ADR-011 (same CI pattern).
