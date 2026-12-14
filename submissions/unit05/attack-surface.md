# Attack surface: Juice Shop v20.5.0 as the App Service stand-in

CPS 5981 · Lab 5.3 (entry points) and Lab 5.6 Part A (route inventory) · Oscar Mejia · 2026-12-13

**Target.** A local container only, `mirror.gcr.io/bkimminich/juice-shop:latest`, digest `sha256:4ad6595d…cccd`. `/rest/admin/application-version` reports `20.5.0`. It runs on Docker network `lab5` and is published only on `127.0.0.1:3005`, because port 3000 on this laptop is taken by an unrelated local service. ZAP reached it as `http://juice:3000` over the `lab5` network, exactly as the lab specifies.

**Source read.** `juice-shop/juice-shop` tag `v20.5.0`, commit `ab1f9935be5aaaaab0e9f9cfe5daf6f237764f23`, so the code matches the running container.

## Headline numbers

| Measure | Count |
| --- | --- |
| Entry points inventoried (below) | **31** |
| Public, unauthenticated | **19** |
| Authenticated (customer token) | **7** |
| Administrative (admin or accounting role by design) | **5** |
| Absent from my Lab 5.1 DFD | **9**. Six of them are now modelled as F7–F10 with threats T-14 to T-17; three are kept as reduce candidates under ADR-018 |
| Distinct URLs ZAP's spider + AJAX spider visited | 116 (`evidence/zap/zap-console.txt`) |
| ZAP passive result | 0 FAIL, **6 WARN**, 62 PASS |

Two of the five "administrative" entry points answer **200 to an ordinary customer**: `GET /api/Users` and `GET /rest/user/authentication-details`. On access alone they are public to anyone who registers. That is T-06, and invariant I-4 is violated.

## Sources

| Code | Source | What it found that the others did not |
| --- | --- | --- |
| Z | ZAP baseline with AJAX spider, alert instance URLs (`evidence/zap/baseline.json`) | `/ftp/*.bak` backup files, through the directory listing. The bundle never references them |
| B | Front-end bundle: `main.js`, `polyfills.js`, `scripts.js` and 3 lazy chunks, grep for API path literals (`evidence/attack-surface/bundle-routes.txt`, 65 paths) | The whole customer API (`/api/*`, `/rest/*`), which ZAP's passive spider barely touched: ZAP attached alerts to only 17 distinct URLs |
| P | Unauthenticated probing of bundle paths plus server-side guesses (`evidence/attack-surface/unauth-status.tsv`); authenticated probing as customer Alice (`evidence/I-4/customer-token-probe.tsv`) | `/metrics`, `/encryptionkeys`, `/support/logs`, `/socket.io`, `/b2b/v2`, `/api-docs`, `/snippets`. **None of them appears in the bundle.** It also found that `POST /api/Users` with `{}` returns 201 |
| S | `server.ts` route registrations (183 `app.use/get/post/put/delete/patch` lines; 99 under `/api`, `/rest` or `/b2b`) and the `finale` auto-REST block (lines 517–545) | Routes that no client ever calls, plus 14 auto-generated `/api/<Model>s` resources that have no route line at all |

The lab's fourth source is five minutes of browsing with DevTools open. I did not do it: this was a scripted run with no browser session. I used the source read (S) in its place, and it found more than DevTools would have. It does not prove which requests the real UI sends, so the "used by UI" fact for each row rests on the bundle (B).

## Entry-point inventory

Exposure means what the route requires by design. The unauthenticated status is what it actually returned with no credentials. The last column compares each entry point with my first-pass 5.1 DFD, which had only one public flow, F1 "HTTPS requests".

| ID | Method | Path | Exposure | Unauth status | Data accepted | Sources | In DFD? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| EP-01 | GET | `/api/Products` | public | 200 | none | B P S | yes (F1) |
| EP-02 | GET | `/rest/products/search` | public | 200 | `q` string | B P S | yes (F1) |
| EP-03 | POST | `/rest/user/login` | public | 401 (empty body) | `email`, `password` JSON | B P S | yes (F1; Lab 2 "Login service") |
| EP-04 | POST | `/api/Users` | public | **201 with `{}`** | registration JSON | B P S | yes (F1) |
| EP-05 | POST | `/rest/user/reset-password` | public | 500 (empty body) | email, security answer, new password | B P S | yes (F1) |
| EP-06 | GET | `/rest/user/whoami` | public | 200 | token cookie (optional) | B P S | yes (F1) |
| EP-07 | GET | `/rest/admin/application-configuration` | public, despite the `/admin` name | 200 | none | B P S | yes (F1) |
| EP-08 | GET | `/rest/track-order/:id` | public | 200 | order id | B P S | yes (F1) |
| EP-09 | POST | `/file-upload` | public | 400 (no file) | multipart: zip, xml, yaml handlers | B P S | yes (F1) |
| EP-10 | POST | `/profile/image/url` | public route, needs cookie | 302 | `imageUrl` (server fetches it, T-13) | B P S | yes (F1) |
| EP-11 | GET | `/redirect?to=` | public | 302 | target URL | B P S | **no**: reduce candidate (ADR-018) |
| EP-12 | GET | `/metrics` | public | 200 | none | P S | **no**: added as F7, T-14 |
| EP-13 | GET | `/ftp`, `/ftp/:file` | public | 200 | file name | Z P S | **no**: added as F8, T-15 |
| EP-14 | GET | `/encryptionkeys`, `/encryptionkeys/:file` | public | 200 | file name | P S | **no**: added as F8, T-15 |
| EP-15 | GET | `/support/logs`, `/support/logs/:file` | public | 200 | file name | P S | **no**: added as F8, T-15 |
| EP-16 | GET | `/socket.io/?EIO=4&transport=polling` | public | 200 (session opened) | socket.io frames | P | **no**: added as F9, T-16 |
| EP-17 | GET | `/api-docs` | public | 301 (Swagger UI) | none | P S | **no**: reduce candidate (ADR-018) |
| EP-18 | GET | `/snippets/:challenge` | public | 200 | challenge key | P S | **no**: reduce candidate (ADR-018) |
| EP-19 | GET | `/api/Quantitys` (auto-REST) | public | 200 | none | B P | yes (F1) |
| EP-20 | GET | `/rest/basket/:id` | authenticated | 401 | basket id | B P S | yes (F1). **I-1 violated** |
| EP-21 | POST | `/api/BasketItems` | authenticated | 401 | `ProductId`, `BasketId`, `quantity` | B P S | yes (F1) |
| EP-22 | GET | `/api/Cards` | authenticated | 401 | none (UserId bound from token) | B P S | yes (F1) |
| EP-23 | GET | `/rest/wallet/balance` | authenticated | 401 | none | B P S | yes (F1) |
| EP-24 | GET | `/api/Complaints` | authenticated | 401 | none | B P S | yes (F1) |
| EP-25 | GET | `/rest/2fa/status` | authenticated | 401 | none | B P S | yes (F1) |
| EP-26 | POST | `/b2b/v2/orders` | authenticated (meant for B2B) | 401 | `orderLinesData` | P S | **no**: added as F10, T-17 |
| EP-27 | GET | `/api/Users` | administrative by intent | 401; **customer token → 200** | none | B P S | yes (F1). **I-4 violated** |
| EP-28 | GET | `/rest/user/authentication-details` | administrative by intent | 401; **customer token → 200** | none | B P S | yes (F1). **I-4 violated** |
| EP-29 | GET | `/rest/order-history/orders` | administrative (accounting) | 403; customer 403; accountant 200 | none | B P S | yes (F1). I-5 holds |
| EP-30 | PUT | `/rest/order-history/:id/delivery-status` | administrative (accounting) | customer 403 | order id | S P | yes (F1) |
| EP-31 | GET | `/api/Quantitys/:id` | administrative (accounting + IP allowlist) | accountant 403 (IP not allowed) | id | S P | yes (F1) |

### Reconciliation with the DFD

The 5.1 diagram treated "the application" as one public flow, so F1 hid everything a passive reviewer would not think to ask about. The nine "no" rows split into three groups:

- **Operational side doors: `/metrics`, `/ftp`, `/encryptionkeys`, `/support/logs` (EP-12 to EP-15).** These are not part of the shop's business function at all. They became F7 and F8 in `architecture-v2`, with T-14 and T-15, and they are the subject of the reduce decision in **ADR-018**.
- **Separate protocols or clients: `socket.io` and `/b2b/v2` (EP-16, EP-26).** A second protocol, and an API for a different kind of customer. They became F9 and F10, with T-16 and T-17.
- **Developer and training conveniences: `/redirect`, `/api-docs`, `/snippets` (EP-11, EP-17, EP-18).** They are listed in ADR-018 as reduce candidates and stay inside F1 in the diagram. Each one widens F1 without a business reason.

## Lab 5.6 Part A: where enforcement actually happens

### Central-check counts from my clone

From `server.ts` at v20.5.0, using the lab's pipeline: `app.(use|get|post|put|delete|patch)(` lines, then `security.<fn>()`:

```
     18 security.appendUserId()
     17 security.denyAll()
      3 security.isAccounting()
     24 security.isAuthorized()
      1 security.updateAuthenticatedUsers()
```

Counting every occurrence in the file instead gives 21 `denyAll()` and 27 `isAuthorized()`. The extra calls sit on continuation lines of multi-line registrations, such as the `/rest/2fa/*` routes, which the one-line grep cannot see. **One of the 24 `isAuthorized()` hits is commented out:** line 400, `// app.put('/api/Products/:id', security.isAuthorized())`. A count is not a coverage measure. The lab text printed about 20, 18, 17 and 3; the growth since then includes the passkey routes (lines 507–512), which add four `isAuthorized()` calls. The definitions in `lib/insecurity.ts` are:

```
52:  export const isAuthorized = () => expressJwt(({ secret: publicKey }) as any)
53:  export const denyAll = () => expressJwt({ secret: '' + Math.random() } as any)
154: export const isAccounting = () => { ... decodedToken?.data?.role === roles.accounting ... 403 }
175: export const appendUserId = () => { req.body.UserId = authenticatedUsers.tokenMap[jwt].data.id ... 401 }
```

**Identity versus entitlement.** `isAuthorized()` only verifies that the JWT was signed with the server's key. That proves *who* is calling and says nothing about whether that caller may see the specific basket, user list or order it asked for. Entitlement means comparing the record's owner, or the caller's role, against the token. In Juice Shop that comparison happens only where a handler does it itself: `appendUserId` plus a `where: { UserId }` clause, or `isAccounting`'s role test. For `GET /rest/basket/:id` nobody does it. The handler (`routes/basket.ts`) computes `user.bid != id` only to award the challenge, then returns the basket anyway.

### Route classification (35 routes, five classes)

The line numbers are `server.ts` at v20.5.0. "Prefix" means the guard comes from an earlier `app.use` covering a path prefix, which you only see by reading the file in order.

| Class | Count | Routes (server.ts line) |
| --- | --- | --- |
| **Mediated: entitlement** | 8 | Record level, by central id binding plus a handler filter: `GET /api/Cards` (469), `GET /api/Cards/:id` (472), `DELETE /api/Cards/:id` (471), `GET /api/Addresss` (479), `GET /api/Addresss/:id` (482), `GET /rest/wallet/balance` (664). Role level: `GET /rest/order-history/orders` (662), `PUT /rest/order-history/:id/delivery-status` (663) via `isAccounting()` |
| **Mediated: identity only** | 10 | `GET /rest/basket/:id` (prefix 386, 429; handler 640), `POST /rest/basket/:id/checkout` (prefix 430; 641), `PUT /rest/basket/:id/coupon/:coupon` (prefix 386; 642), `GET /api/Users` (393), `/rest/user/authentication-details` (428; 638), `GET /api/Complaints` (411), `/api/BasketItems/:id` (389), `/b2b/v2/*` (prefix 454; 686), `GET /rest/2fa/status` (493), `PATCH /rest/products/reviews` (672) |
| **Deny all** | 5 | `PUT /api/Feedbacks/:id` (463), `DELETE /api/Products/:id` (401), `POST /api/Challenges` (403), `GET /api/SecurityAnswers` (425), `PUT /api/Cards/:id` (470) |
| **Own check** | 5 | `GET /rest/order-history` (661: reads `authenticatedUsers` from the header itself), `GET /profile` and `POST /profile` (704, 705: cookie token), `/dataerasure` (694), `GET /rest/deluxe-membership` (666: `isCustomer`/`isDeluxe` inside the handler) |
| **None** | 7 | `GET /rest/products/search` (639), `GET /rest/track-order/:id` (654), `GET /rest/admin/application-configuration` (644), `GET /metrics` (714), `GET /rest/memories` (668), `PUT /rest/products/:id/reviews` (671), `GET /redirect` (697) |

Is there a centrally mediated entitlement route? **Not in the strict sense.** No central check compares the record with the caller. The eight routes in the first row get entitlement because the middleware binds the caller's id and every handler remembers to filter by it. If one handler forgets its `where` clause, nothing central catches it. That is the twelfth-endpoint pattern waiting to happen, and ADR-011 is written to close it.

### How much a reviewer must read individually

- **54** of the 99 `/api|/rest|/b2b` route lines carry no `security.` call on the same line (`evidence/attack-surface/unmediated-candidates.txt`). Each is a candidate, not a conclusion: an earlier `app.use` prefix may cover it. Deciding takes reading `server.ts` top to bottom, and that is where my hour went.
- **The grep cannot see a whole class.** `finale` auto-generates `/api/<Model>s` and `/api/<Model>s/:id` for 14 models (lines 517–545), so up to 140 method-path pairs have no route line. Whether each one is guarded depends on whether someone wrote a separate `app.use` for it. Spot check in `evidence/attack-surface/auto-rest-probe.tsv`: `GET /api/Quantitys` 200, `GET /api/Products/1` 200, `GET /api/Hints` 200, `GET /api/Recycles/1` 200, while `GET /api/Feedbacks/1` and `GET /api/Challenges/1` return 401. Line 400 shows the hazard: the `PUT /api/Products/:id` guard is commented out (the `changeProductChallenge`), and nothing else covers that verb.
- **Concept 2 finding.** Before I could say which routes are mediated, I had to read the file in order, check 54 candidates, and reason about an auto-generator. One reviewer could not do that in an hour, so by the lab's own test this architecture is not yet understandable. The candidate grep in the lab's optional CI extension would fail on every one of those 54 lines.

### Choke points and their failure modes

| Choke point | Flows that converge | Fails closed? | Recorded as |
| --- | --- | --- | --- |
| CP-1 Express middleware chain in App Service (`expressJwt` via `isAuthorized`/`denyAll`) | F1, F7–F10, F6b | `expressJwt` returns 401 when the token is missing or bad (EP-20 to EP-26 all 401 unauthenticated). But only for routes that registered it. | I-7; ADR-011 residual RR-11a (single point of failure) |
| CP-2 Ruleset on `main` | F2 → F2b → F3 | Yes. Even the admin `--admin` merge was refused (N3b) | I-3; T-02; ADR-015 |
| CP-3 Managed identity | F4, F5a, F5b, F12 | Designed to (no token, no access). **Not tested** | I-2; T-07, T-09 to T-11; ADR-014 |

## ZAP passive findings (context for the threat register)

| Rule | Instances | Where it lands |
| --- | --- | --- |
| 10038 CSP header not set | 5 | Lab 3 REQ-013. Same result as Lab 1, so nothing has changed since Unit 1 |
| 10049 Storable and cacheable content | 6 | Informational for a public catalogue |
| 10098 Cross-domain misconfiguration (`ACAO: *`) | 5 | T-18 (Lab 2 memo, REQ-025) |
| 10109 Modern web application | 5 | Why the AJAX spider (`-j`) was needed |
| 10110 Dangerous JS functions | 2 | `main.js` and one chunk. A client-side review lead, not a server entry point |
| 90004 COEP missing | 10 | Low |

ZAP's passive baseline found **none** of the identity or entitlement defects (I-1, I-4), and none of the operational side doors except `/ftp`. The scanner is not at fault: these are design defects, and a passive scan cannot see them. That is the Unit 05 point, and the comparison in Analysis Memo 5.

## Clean-up

The `juice` container and the `lab5` network are still running so the numbers above can be re-checked. Remove them with `docker rm -f juice && docker network rm lab5`.
