# ADR-011: Entitlement is checked in the central middleware, and no route is registered outside it

**Status:** Proposed (2026-12-13). This is not implemented: the stand-in app is deliberately vulnerable, and the lab says not to fix it.

**Context**

- **Threats:** T-01 (basket IDOR), T-06 (customer token lists users), T-17 (any customer can reach the B2B API).
- **Invariants:** I-1 and I-4 are violated, I-7's coverage is open, and I-5 is the pattern this ADR generalises.
- **Boundary:** TB-1 → TB-4, flow F1, choke point CP-1.

Juice Shop's central checks prove identity, not entitlement. `isAuthorized()` is `expressJwt({ secret: publicKey })`, so it confirms the token was signed by the server and nothing more. The basket handler (`routes/basket.ts`) loads `BasketModel.findOne({ where: { id } })` straight from the URL. It computes `user.bid != id` only to award a challenge, then returns the basket anyway.

On 2026-12-13, Alice (UserId 27) got Bob's basket 7 with HTTP 200 (`evidence/I-1/basket-idor-transcript.txt`). The same identity-only guard lets her list every user (`evidence/I-4/customer-token-probe.tsv`).

The routes that do get entitlement right (Cards, Addresses, Wallet) get it from two halves:

1. `appendUserId()` binds the caller's id.
2. Each handler remembers to add `where: { UserId }`.

Nothing central notices when a handler forgets the second half. On top of that, 54 of the 99 API route lines carry no guard on their own line, and `finale` generates up to 140 more endpoints with no route line at all (`attack-surface.md`). That is the Text 1 Ch. 3 twelve-endpoint case: eleven endpoints check, the twelfth doesn't, and no reviewer can tell which in an hour.

**Decision**

1. Add one `authorize(resource, action)` middleware that runs **before** every handler under `/api`, `/rest` and `/b2b`. It resolves the record's owner, or the required role, from a declarative policy table, keyed by route pattern and HTTP method. It compares that with the token's `data.id` and `data.role`.
   - Owner-scoped resources (Basket, BasketItem, Card, Address, Wallet, Order, Complaint, PrivacyRequest) need `owner == data.id`.
   - Role-scoped routes need a role: `/api/Users` list → `admin`, `/rest/order-history/orders` → `accounting` (I-5 already does this), and `/b2b/v2` → a `b2b` role.
2. **No route may be registered outside it.** Routes go through a `registerRoute()` wrapper that refuses to start the app if a route pattern has no policy entry. Public routes need an explicit `public` entry. The `finale` auto-resources must be listed too, so the generator stops creating endpoints that nobody reviewed.
3. In CI, run the lab's route grep with a reviewed allowlist (`route-allowlist.txt`). Any unmediated `app.get/post/put/delete/patch` fails the build, so every exception becomes a recorded decision.
4. When the policy table or owner lookup is unavailable, fail closed: 503, with no handler run.

**Alternatives rejected**

- **Fix each handler: add `where: { UserId }` in `retrieveBasket`, and so on.** This is the change that makes the twelfth-endpoint defect possible. It closes T-01 today and leaves T-06, T-17 and every future route to individual memory. Rejected. T-06 and T-17 would stay open.
- **Opaque, unguessable ids (UUIDs) instead of integer basket ids.** This makes T-01 harder to find, not impossible: ids leak through logs, the `/support/logs` exposure (T-15) and referrers. Rejected as a control. It is acceptable as defence in depth.
- **A gateway or WAF rule that blocks `/rest/basket/{n}` when `n ≠ bid`.** The gateway can't see ownership for most resources, and it duplicates the policy outside the code. Rejected. Only T-01 would close.

**Consequences accepted**

- Every new route now needs a policy entry. Developers lose some speed, and reviewers gain a single table to read instead of 183 registration lines.
- The owner lookup adds roughly one indexed query per request on owner-scoped routes.
- The middleware becomes a single point of failure. That is deliberate: it is the choke point, and it fails closed.

**Validation evidence**

- **Today, the violation:** `evidence/I-1/basket-idor-transcript.txt` (positive 200 own basket, control 401 no token, negative **200** Bob's basket) and `evidence/I-4/customer-token-probe.tsv`.
- **After implementation:**
  - Positive: Alice → `/rest/basket/6` returns 200.
  - Negative: Alice → `/rest/basket/7` must return 403, and Alice → `GET /api/Users` must return 403.
  - Startup must fail when a test route has no policy entry.

**Residual risk**

- **RR-11a, single point of failure.** If `authorize()` has a bug, it fails for every route at once. Mitigations are fail-closed behaviour, unit tests per policy row, and alerting on a 503 spike. Owner Oscar Mejia; review 2027-01-31.
- **RR-11b, policy drift.** The table can say the wrong thing, for example marking a route `public` by mistake, and the middleware will enforce the mistake faithfully. The allowlist review in CI is the only check on it. Owner Oscar Mejia; review 2027-01-31.

**Links:** T-01, T-06, T-17 · I-1, I-4, I-5, I-7 · Lab 3 REQ-003, REQ-004, REQ-023 · `attack-surface.md` route classification.
