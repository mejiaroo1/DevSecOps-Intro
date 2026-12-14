# Lab 5 summary: Architecture Assurance Review

CPS 5981 · Unit 05 · Oscar Mejia · 2026-12-13

**Driving question:** could an independent reviewer explain this system's security boundaries after one hour?

My answer is **not yet, and I can show where the hour goes.** The pipeline boundary (CP-2) can be explained in five minutes, because one ruleset governs it and four tests prove it. The application boundary (CP-1) cannot be explained in an hour. Enforcement is spread over 183 route registrations and 54 unguarded candidate lines, and up to 140 auto-generated endpoints have no route line at all. Two identity-only guards hand customer data to the wrong customer (I-1, I-4).

## What each lab produced

| Lab | Output | Result |
| --- | --- | --- |
| 5.1 Threat Dragon | `threat-model.json`, `architecture-v2.png`, `threat-register.md` | 21 threats, all six STRIDE letters, F1/F3/F4/F6 covered, 7 boundary types, 7 assumptions. The model validates against Threat Dragon's v2 schema. The PNG is a scripted render, not a GUI export (see `architecture-v2.md`) |
| 5.2 Threagile 0.9.1 | `evidence/threagile/`, `threat-register.md` §Lab 5.2 | Baseline 23 risks, secure 18. Three rules gone, each now an assertion with a negative test (table below) |
| 5.3 ZAP + enumeration | `attack-surface.md`, `evidence/zap/`, `evidence/attack-surface/` | 31 entry points from 4 sources (19 / 7 / 5). Nine missing from the DFD. Reduce decision ADR-018 |
| 5.4 Rulesets | `evidence/T-02/`, ADR-015 | Positive test plus N1, N2, N3 and an extra N3b admin-override test, each refused for the stated reason |
| 5.5 Azure OIDC (optional) | — | **Not done.** No Azure resources were created. I-2 and T-07 stay Open with designed tests |
| 5.6 Choke-point audit | `attack-surface.md` §Part A, `invariants.md`, `evidence/I-1/`, ADR-011 | Counts 18/17/3/24/1 from the v20.5.0 clone. 35 routes classified. I-1 violated (Alice got Bob's basket) |
| 5.7 Peer review | `peer-review-received.md`, `dispositions.md` | **Not yet possible.** No partner was assigned to this solo run (see those files) |

## Assurance claims (one block per claim)

### C-1: `main` changes only through a reviewed, green pull request

- **Claim:** No commit reaches `main` of `mejiaroo1/cps5981-lab5-rulesets` unless it arrives through a pull request whose required check `test` passed, and `main` cannot be force-pushed or deleted, even by the repository admin.
- **Threat:** T-02 (T, flow F2, workstation → TB-2).
- **Control:** ruleset `protect-main`, id 29449438: PR required, required check `test`, block force pushes, restrict deletions, empty bypass list (ADR-015).
- **Evidence:** `evidence/T-02/n1-n3-transcript.txt`, `T-02-effective-rules.json`, `T-02-rulesets.json`, `T-02-ruleset-protect-main.json`, `test-workflow.yml`.
- **Positive:** branch `feature/docs` → PR #1 → `test` passed (4 s) → squash-merged as `b04ed6d`.
- **Negative:**
  - N1, direct push to `main`: `GH013 … Changes must be made through a pull request`.
  - N2, force push after rewriting history: `GH013 … Cannot force-push to this branch`.
  - N3, merge PR #2, whose `FAIL` marker makes `test` fail: "the base branch policy prohibits the merge".
  - N3b, the same merge with `--admin`: "Required status check "test" is failing".

  Each failed because of the rule under test, and the message names that rule. None failed on auth, network or a missing ref.
- **Limitations:**
  - Zero approvals are required (solo variant), so a PR proves only that the check passed, not that a second person read the change.
  - The test repository is not the course fork. The Lab 1 fork's `master` is still unprotected (finding M-8).
- **Residual:** RR-15a, the admin can edit or disable the ruleset (T-20). Owner Oscar Mejia; review 2027-01-13, monthly ruleset JSON diff.

### C-2: A customer can read only their own basket

- **Claim:** A caller receives basket *B* only if *B*'s `UserId` equals the caller's token `data.id`.
- **Threat:** T-01 (I, flow F1, TB-1 → TB-4).
- **Control:** today, `isAuthorized()` (identity only). Proposed: a central entitlement check with no route registered outside it (ADR-011).
- **Evidence:** `evidence/I-1/basket-idor-transcript.txt`; the source is `routes/basket.ts` at v20.5.0.
- **Positive:** Alice (UserId 27, bid 6) → `GET /rest/basket/6` → 200, her own empty basket. Control: no token → `GET /rest/basket/7` → 401 "No Authorization header was found".
- **Negative:** Alice's token → `GET /rest/basket/7` → **200**, `UserId=28`, Banana Juice ×2. The negative test did *not* fail. The invariant is **violated**, recorded Open and not fixed (Juice Shop is deliberately vulnerable).
- **Limitations:** only read (GET) was tested. Write variants (`POST /api/BasketItems` with another `BasketId`, Lab 3 REQ-004, and checkout of another basket) were not run.
- **Residual:** RR-11a, the central check becomes a single point of failure, so it must fail closed. Owner Oscar Mejia; due 2027-01-31.

### C-3: Order-wide data is limited to the accounting role

- **Claim:** `GET /rest/order-history/orders` and `PUT /rest/order-history/:id/delivery-status` succeed only for a token whose `role` is `accounting`.
- **Threat:** T-06 family (E, flow F1).
- **Control:** `security.isAccounting()` at `server.ts:662-663`, the role pattern ADR-011 generalises (I-5).
- **Evidence:** `evidence/I-5/accounting-role.txt` and `evidence/I-4/customer-token-probe.tsv`.
- **Positive:** the seeded `accountant@juice-sh.op` → `GET /rest/order-history/orders` → 200.
- **Negative:** customer Alice → the same route → 403, and the PUT → 403. 403 is `isAccounting`'s refusal code; the `expressJwt` guards answer a missing or bad token with 401. Alice's token was valid in the same run, because it got 200 on `/api/Cards` and `/rest/wallet/balance`. So the refusal is the role check, not an authentication failure.
- **Limitations:** a forged `role: accounting` token was not tried, so this relies on the signature check that Lab 3 REQ-016 targets.
- **Residual:** none new. Covered by RR-11a once centralised. Owner Oscar Mejia; review 2027-03-13.

### C-4: Anonymous callers get no telemetry, keys, logs or backups

- **Claim:** An unauthenticated request from TB-1 to `/metrics`, `/encryptionkeys`, `/support/logs` or `/ftp` returns 404.
- **Threats:** T-14, T-15 (I, flows F7 and F8, TB-1 → TB-4).
- **Control:** proposed reduce decision ADR-018: remove these from the public listener.
- **Evidence:** `evidence/attack-surface/unauth-status.tsv`, `evidence/zap/baseline.json`.
- **Positive (the allowed path):** none is possible until the internal listener exists. The designed test is that the monitoring agent inside TB-4 can scrape `/metrics`.
- **Negative:** all four returned **200** to an anonymous `curl`, and ZAP listed `/ftp/coupons_2013.md.bak`, `package.json.bak` and `package-lock.json.bak`. The invariant (I-6) is **violated**.
- **Limitations:** this is the stand-in app. In the reference system these mounts would only exist if the image shipped them.
- **Residual:** RR-18b, a future `serveIndex` mount re-opens it, and only the CI grep catches that. Owner Oscar Mejia; review 2027-01-31.

### C-5: Only `main` in `production` can obtain an Azure token

- **Claim:** Only a workflow in the `production` environment of `mejiaroo1/DevSecOps-Intro` can obtain an Azure token, and that token can read one resource group and change nothing.
- **Threat:** T-07 (T, flow F3, TB-2 → TB-3).
- **Control:** a federated credential with subject `repo:mejiaroo1/DevSecOps-Intro:environment:production`, the environment limited to `main`, and the Reader role on one resource group (ADR-014).
- **Evidence:** **none**. Lab 5.5 is optional and was not run.
- **Positive:** designed only: `oidc.yml` from `main` → login succeeds and `az group show` returns the group.
- **Negative:** designed only. N1 (no `environment:`) → `AADSTS70021`. N2 (from `feature/x`) → blocked by environment protection. N3 (write) → `AuthorizationFailed`.
- **Limitations:** an untested claim. I keep it to show what would falsify it, not as an achievement.
- **Residual:** RR-14b, I-2 stays *Unverified* until an Azure run. Owner Oscar Mejia; due 2027-01-31.

## Threagile evidence-gap table (Lab 5.2, three removed rules)

The secure model removed `missing-authentication`, `unencrypted-asset` and `unencrypted-communication` from the report (23 → 18 risks). The YAML changed. The system did not.

| Rule ID removed | YAML field changed | What the report now asserts | Evidence that would prove it in the running system | Negative test |
| --- | --- | --- | --- | --- |
| unencrypted-communication | `protocol: http` → `https` on *Direct to App* and *To App* | All F1 traffic and the proxy-to-app hop are encrypted | A TLS scan of the endpoint (`testssl.sh` or ZAP TLS rules); an export of the App Service HTTPS-only setting | `curl -sI http://<app>/` must be redirected (301) or refused. The stand-in fails it: ZAP scanned `http://juice:3000` in clear text |
| missing-authentication | `authentication: none` → `client-certificate` on *To App* | Only the proxy can call the app | Proxy and app config requiring the client certificate; a handshake capture showing `CertificateRequest` | A request to the app port with **no** client certificate must fail the TLS handshake. A 200 means the YAML is lying |
| unencrypted-asset | `encryption: none` → `transparent` on `juice-shop` and `persistent-storage` | App data and the host volume are encrypted at rest | The disk or storage encryption setting (`az disk show --query encryption`), or the BitLocker/LUKS status of the Docker volume | Copy the database off the volume without the key: it must be unreadable. The stand-in fails it: `juiceshop.sqlite` opened directly (`evidence/threagile/unencrypted-asset-check.txt`) |

Rules that still fire: **cross-site-scripting** (no honest YAML edit closes it, because it needs code and REQ-012's test) and **missing-build-infrastructure** (a correct complaint that the course model omits the pipeline, which architecture-v2 adds). Full Task 1 and Task 2 tables and the top-five STRIDE mapping are in `threat-register.md`.

## Deviations from the lab text (all disclosed, none hidden)

- **Juice Shop port.** Juice Shop was published on `127.0.0.1:3005`, not `3000`, because an unrelated local service already owns port 3000. ZAP still scanned `http://juice:3000` over the `lab5` network.
- **Image pulls.** The Docker daemon's stored Docker Hub login is stale (Lab 4 finding ID-07). Juice Shop came through `mirror.gcr.io` and ZAP from `ghcr.io`. Threagile 0.9.1 was fetched anonymously through the registry API with digest and layer-hash checks, then loaded with `docker load`.
- **Fourth enumeration source.** It is the `server.ts` source read, not a DevTools session.
- **Diagram.** `architecture-v2.png` is rendered from `threat-model.json` by script. Re-export it from the Threat Dragon GUI if a GUI export is required.
- **Submission layout.** Committed to `submissions/unit05/` on branch `feature/lab5` of `mejiaroo1/DevSecOps-Intro`, with the hardened model at `labs/lab2/threagile-model-secure.yaml`. The pull request is [mejiaroo1/DevSecOps-Intro#1](https://github.com/mejiaroo1/DevSecOps-Intro/pull/1).
- **Labs 5.5 and 5.7 are not done**, for the reasons above.
