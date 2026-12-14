# Threat register: CPS5981 Reference System (architecture-v2)

CPS 5981 · Lab 5.1 / 5.2 / 5.3 / 5.6 · Oscar Mejia · 2026-12-13

The register has **21 threats covering all six STRIDE letters**: S ×3, T ×5, R ×2, I ×6, D ×2, E ×3. There are threats on every required flow: F1 (T-01, T-03, T-05, T-06, T-18, T-19), F3 (T-07), F4 (T-09, T-10) and F6 (T-12, T-13). The same 21 rows are attached to the matching elements and flows in `threat-model.json`. That file and this table were generated from one data set, so they agree.

How to read the status column:

- **Validated.** A positive and a negative test ran, and the negative test failed for the stated reason.
- **Open, violated.** I ran the validation and it showed the threat is real today. Juice Shop is deliberately vulnerable, and the lab says to record the result, not to fix it.
- **Open.** The mitigation is designed and the validation method is written, but nothing has run yet. Each Open row has an owner and a due date.

Owner is Oscar Mejia on every row. This was a solo submission, and that concentration is itself T-20.

Only one row is Validated: T-02. Three rows are proven violated: T-01, T-06 and T-19. The evidence for T-14 and T-15 shows the exposure exists, but those rows wait on the ADR-018 change, not on a test. Most Open rows sit on the Azure side, because Lab 5.5 was not run. They stay in the register. Deleting them would hide the gap.

## Register

| ID | STRIDE | Element / flow | Boundary | Threat | Mitigation (ADR) | Validation method (result that would prove it fails) | Evidence | Status / owner / date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-01 | I | F1 | TB-1 -> TB-4 | A signed-in customer reads another customer's basket: GET /rest/basket/:id is behind isAuthorized() (identity) but nothing compares the basket owner with the caller | Entitlement comparison inside the central middleware; no route may be registered outside it (ADR-011) | Alice's token on GET /rest/basket/{Bob's bid} must return 403/404. Fails if it returns 200 with Bob's UserId | evidence/I-1/basket-idor-transcript.txt (200, UserId 28, Banana Juice x2) | Open, violated 2026-12-13 / Oscar Mejia / due 2027-01-31 |
| T-02 | T | F2 | workstation -> TB-2 | Unreviewed or failing code reaches main and is then built and deployed by F3 | Ruleset protect-main: PR required, required check `test`, block force push, restrict deletion, empty bypass list (ADR-015) | N1 direct push, N2 force push, N3 merge with failing check must each be refused citing the rule. Fails if any lands on main | evidence/T-02/ (n1-n3-transcript.txt, T-02-effective-rules.json) | Validated 2026-12-13 / Oscar Mejia / review 2027-03-13 |
| T-03 | S | F1 | TB-1 -> TB-4 | Credential guessing / stuffing against POST /rest/user/login (Lab 2 case 2); the only rateLimit in server.ts guards /rest/user/reset-password (line 373) | Per-account + per-IP throttle at the login choke point (Lab 3 REQ-005); MFA for staff roles. No ADR yet | Attempt 11 inside 5 min, sent with the correct password, must return 429. Fails if it returns 200 and a token | None yet. Source read: evidence/attack-surface/source-version.txt + server.ts:373 | Open / Oscar Mejia / due 2027-01-31 |
| T-04 | R | F12 | TB-4 -> TB-3 | A customer disputes an order or refund and no log can join the order to the sign-in that placed it (Lab 2 case 6). Today the only log is morgan's access log on the app's own disk | Structured sign-in and order events shipped to Log Analytics; app identity may append, not delete (Lab 3 REQ-019/020/022) | TC-LOG-02: place a test order; fails if no event carries order id + user id + token iat within 5 s | None for the sink (no Azure). The current log is world-readable: evidence/attack-surface/unauth-status.tsv (/support/logs 200) | Open / Oscar Mejia / due 2027-02-15 |
| T-05 | D | F1 | TB-1 -> TB-4 | Search flooding on GET /rest/products/search exhausts the single App Service instance (Lab 2 case 5) | Per-client rate limit at the edge (Front Door / App Service access restrictions) (Lab 3 REQ-024) | 100 searches in 10 s from one client must start returning 429. Fails if all return 200 | None. Not load-tested: passive scope only in this unit | Open / Oscar Mejia / due 2027-02-15 |
| T-06 | E | F1 | TB-1 -> TB-4 | A customer-role token lists every user (GET /api/Users) and reads admin page data (GET /rest/user/authentication-details): both sit behind identity-only isAuthorized() | Role and entitlement check in the same central middleware as T-01 (ADR-011); Lab 3 REQ-023 | Alice's token on GET /api/Users must return 403. Fails if 200 | evidence/I-4/customer-token-probe.tsv (both 200) | Open, violated 2026-12-13 / Oscar Mejia / due 2027-01-31 |
| T-07 | T | F3 | TB-2 -> TB-3 | A workflow on an untrusted branch obtains an Azure token and pushes a modified image that production then serves | Federated credential subject pinned to repo:mejiaroo1/DevSecOps-Intro:environment:production; environment allows main only; AcrPush on one registry (ADR-014) | Run the token request from feature/x: must be blocked by environment rules; a job without `environment:` must fail AADSTS70021. Fails if either obtains a token | None. Lab 5.5 (optional, Azure) not run | Open / Oscar Mejia / due 2027-01-31 |
| T-08 | E | Actions workflow (build + push) | TB-2 | A pull-request workflow or a compromised third-party action uses the job token to write to the repository or reach Azure | Workflow-level `permissions: contents: read`; repo default token = read (Lab 4 ID-02); pin actions to commit SHA (not done yet) | In a PR job, `gh api -X PUT repos/.../contents/probe.txt` with GITHUB_TOKEN must return 403. Fails if the file is created | Partial: evidence/T-02/test-workflow.yml declares contents: read; actions are tag-pinned (@v4), not SHA-pinned | Open, partly mitigated / Oscar Mejia / due 2027-02-15 |
| T-09 | T | F4 | inside TB-3 | A tag in the registry is overwritten; App Service pulls the mutable tag and runs an image that main never built | Deploy by digest; tag lock (write-enabled=false) on release tags (ADR-014) | Push a different image under the deployed tag; the running digest must not change. Fails if App Service restarts on the new digest | None (no Azure). Lab 5.2: Threagile still raises container-baseimage-backdooring | Open / Oscar Mejia / due 2027-01-31 |
| T-10 | S | F4 | inside TB-3 | App Service authenticates to the registry with the ACR admin user and password, a copyable static credential, instead of its managed identity | ACR admin user disabled; AcrPull for the App Service managed identity only (ADR-014) | `docker login` with the admin credential must fail; site config must show acrUseManagedIdentityCreds=true. Fails if the login works | None (no Azure) | Open / Oscar Mejia / due 2027-01-31 |
| T-11 | I | F5a | TB-4 -> TB-3 | The app's managed identity can read every secret in the vault, so one app compromise discloses all of them (the Lab 4 pod-mount finding, in Azure) | Key Vault RBAC: Key Vault Secrets User on named secrets only; one vault per app | Using the app identity, read a secret outside its list: must return 403 Forbidden. Fails if the value comes back | None (no Azure). Analogue proved in Lab 4 denied-action.md | Open / Oscar Mejia / due 2027-02-15 |
| T-12 | T | F6b | external -> TB-4 | A forged payment webhook ("payment succeeded") is trusted as internal and an order is fulfilled unpaid | HMAC signature + timestamp verification on the webhook route (ADR-016) | Send an unsigned webhook: must return 401; replay a signed one older than 5 min: must return 401. Fails on any 2xx | None. Juice Shop has no payment webhook (stand-in limit) | Open / Oscar Mejia / due 2027-02-28 |
| T-13 | S | F6 | TB-3 -> external | Server-side fetch of a user-supplied URL (POST /profile/image/url) lets an attacker make App Service call internal or impersonated endpoints (SSRF), the same egress path F6 uses | Egress allowlist: App Service outbound only to the payment API host (VNet integration + NSG) | Submit http://169.254.169.254/metadata/instance as the image URL: must be refused. Fails if the server fetches it | Endpoint exists: evidence/attack-surface/unauth-status.tsv (POST /profile/image/url 302). Fetch not tested | Open / Oscar Mejia / due 2027-02-28 |
| T-14 | I | F7 | TB-1 -> TB-4 | GET /metrics returns Prometheus telemetry (process, request and upload counters) to anonymous callers. Entry point missing from the 5.1 DFD | Reduce: serve /metrics on an internal listener only (ADR-018) | Unauthenticated GET /metrics from TB-1 must return 404/401. Fails if 200 | evidence/attack-surface/unauth-status.tsv (/metrics 200) | Open / Oscar Mejia / due 2027-01-31 |
| T-15 | I | F8 | TB-1 -> TB-4 | Directory listings of backups (/ftp/*.bak), key material (/encryptionkeys) and access logs (/support/logs) are served to anonymous callers. Missing from the 5.1 DFD | Reduce: remove these three mounts from the public listener (ADR-018) | Unauthenticated GET /support/logs and /encryptionkeys must return 404. Fails if 200 | evidence/attack-surface/unauth-status.tsv (all 200); evidence/zap/baseline.json (/ftp/*.bak) | Open / Oscar Mejia / due 2027-01-31 |
| T-16 | D | F9 | TB-1 -> TB-4 | socket.io accepts unauthenticated polling sessions; one client can hold many sessions open. Missing from the 5.1 DFD | Per-IP connection cap at the edge; require a token on the handshake | Open 500 polling sessions from one IP: later ones must be refused. Fails if all return 200 | Session opened without auth: evidence/attack-surface/unauth-status.tsv (socket.io 200). Exhaustion not tested | Open / Oscar Mejia / due 2027-02-28 |
| T-17 | E | F10 | TB-1 -> TB-4 | /b2b/v2 is guarded only by an isAuthorized() prefix, so any customer token can place B2B orders. Missing from the 5.1 DFD | B2B role check in the central middleware (ADR-011) | Alice's token on POST /b2b/v2/orders must return 403. Fails on 2xx | Choke point holds without a token: unauth-status.tsv (POST 401). Customer-token test not run | Open / Oscar Mejia / due 2027-01-31 |
| T-18 | I | F1 | TB-4 -> TB-1 | Access-Control-Allow-Origin: * lets any web origin read unauthenticated API responses in a victim's browser (Lab 2 memo, Lab 3 REQ-025) | Origin allowlist in CORS configuration | ZAP rule 10098 must not fire on the next baseline. Fails if it does | evidence/zap/baseline.json (10098 x5) | Open / Oscar Mejia / due 2027-01-31 |
| T-19 | T | F1 | TB-1 -> TB-3 | POST /api/Users accepts an empty JSON body and creates an account record with no email or password checks | Schema validation at the API choke point (Lab 3 REQ-006/007) | POST /api/Users with {} must return 400. Fails on 201 | evidence/attack-surface/unauth-status.tsv (POST /api/Users 201); evidence/threagile/unencrypted-asset-check.txt (user 26: email NULL, password NULL) | Open, violated 2026-12-13 / Oscar Mejia / due 2027-01-31 |
| T-20 | R | Repository (GitHub) | TB-2 | A repository admin edits or disables protect-main and nobody notices (the residual risk of T-02; Lab 4 memo: one person holds every role) | Monthly review of ruleset history and the account security log; second admin for any ruleset change | Switch protect-main to Evaluate in a test window: the change must appear in the review within the month. Fails if it goes unrecorded | None. Personal account: no organization audit-log stream | Open / Oscar Mejia / due 2027-01-13 |
| T-21 | I | F5b | TB-4 -> TB-3 | Azure SQL is reachable from the internet with SQL authentication, so a leaked connection string works from anywhere | Entra-only auth with the managed identity; public network access disabled; private endpoint in the App VNet | sqlcmd from a home IP must be refused before authentication. Fails if a login prompt or error 18456 appears | None (no Azure) | Open / Oscar Mejia / due 2027-02-15 |

## Assumptions (each becomes a threat if false)

These are also written into the model description in `threat-model.json`.

| ID | Assumption | Threat created if it is false |
| --- | --- | --- |
| A-1 | GitHub-hosted runners are ephemeral: nothing written by one job survives into the next. | T-08 |
| A-2 | The payment API signs every webhook and validates its own callbacks. | T-12 |
| A-3 | Oscar Mejia is the only admin on the GitHub account and on the Azure subscription. | T-20 |
| A-4 | App Service pulls images by digest, never by a mutable tag. | T-09 |
| A-5 | The app reaches Key Vault and Azure SQL only through its managed identity; no keys or passwords are in app settings. | T-11, T-21 |
| A-6 | App Service is HTTPS-only and the only public listener is F1; `/metrics` and the file mounts are not exposed. | T-14, T-15. **Already false for the stand-in app**: Lab 5.3 found both reachable. |
| A-7 | Rulesets apply to admins because the bypass list is empty. | T-02. **Tested**: the N3b `--admin` merge was refused. |

## Instructor check: what result would prove the mitigation does not work?

I answered this for every row in the "Validation method" column. Two examples:

- **T-02.** Any of N1, N2 or N3 landing on `main` would prove the ruleset doesn't work. A rejection for an unrelated reason would not count either: none of the three failed because of network, auth or a typo. Each rejection message names the rule under test: "Changes must be made through a pull request", "Cannot force-push to this branch", and "Required status check "test" is failing".
- **T-07.** A workflow run from `feature/x` that obtains an Azure token would prove the subject pin doesn't work. I can name that result, but I have not produced either outcome, so T-07 stays Open.

## Lab 5.2: Threagile (threat model as code)

Both runs used image `threagile/threagile:0.9.1`, manifest digest `sha256:abb9eccb111a2059c4876759a24245db02ad295b1608d3a4634ec250f38d9640`. The model came from my course fork, `mejiaroo1/DevSecOps-Intro` at `6751cbd` (`labs/lab2/threagile-model.yaml`). The image was fetched anonymously over the registry API and loaded with `docker load`, because the Docker daemon's stored Docker Hub login is stale (Lab 4, ID-07). Layer hashes were checked against the manifest. Raw output is in `evidence/threagile/baseline/` and `evidence/threagile/secure/`.

### Task 1: baseline, severity table (matches `risks.json`)

| Severity | Count |
| --- | --- |
| critical | 0 |
| high | 0 |
| elevated | 4 |
| medium | 14 |
| low | 5 |
| **total** | **23** |

### Top five risks, ranked by severity, then rule

Severity is a string, so I ranked it explicitly (critical > high > elevated > medium > low), not alphabetically. The STRIDE letter is the one Threagile's own report assigns, in "STRIDE Classification of Identified Risks", pages 16–18 of `report.pdf`.

| # | Severity | Rule | Asset / link | STRIDE | Why that letter |
| --- | --- | --- | --- | --- | --- |
| 1 | elevated | cross-site-scripting | juice-shop | T | Injected script changes what another user's browser renders and does on the shop's behalf. |
| 2 | elevated | missing-authentication | reverse-proxy → juice-shop (To App) | E | Anything that can reach port 3000 behind the proxy gets the app's full trust without authenticating. |
| 3 | elevated | unencrypted-communication | reverse-proxy → juice-shop (To App) | I | Tokens and session data cross the proxy-to-app hop in clear text. |
| 4 | elevated | unencrypted-communication | user-browser → juice-shop (direct HTTP:3000) | I | The direct path sends JWTs over plain HTTP, readable on the network. |
| 5 | medium | container-baseimage-backdooring | juice-shop | T | A poisoned base layer changes the code that runs without touching the repository. This is T-09's supply-chain neighbour. |

### Task 2: hardened model, `threagile-model-secure.yaml`

The hardened copy makes the three changes the course lab specifies. The full diff is in `evidence/threagile/model-hardening.diff`.

1. No clear-text links into the application. The direct link and the proxy-to-app link both changed from `protocol: http` to `https`.
2. The proxy-to-app link now has `authentication: client-certificate` and `authorization: technical-user`.
3. The `juice-shop` and `persistent-storage` assets now have `encryption: transparent`.

The title was shortened to "Juice Shop TM hardened". My first secure run used a longer title and stopped with "the sheet name length exceeds the 31 characters limit" before writing the Excel files (Appendix D). The second run wrote everything.

| Severity | Baseline | Secure |
| --- | --- | --- |
| elevated | 4 | 1 |
| medium | 14 | 12 |
| low | 5 | 5 |
| **total** | **23** | **18** |

Category diff (`comm -23` and `comm -13` on the unique category lists):

```
gone:
missing-authentication
unencrypted-asset
unencrypted-communication
new:
(none)
```

### Evidence-gap table: what the removed rules now only *assert*

The secure report has five fewer risks. That proves the YAML changed. It proves nothing about any running system. Each removed rule is now a claim that needs outside evidence and a negative test.

| Rule ID removed | YAML field changed | What the report now asserts | Evidence that would prove it in the running system | Negative test |
| --- | --- | --- | --- | --- |
| unencrypted-communication | `protocol: http` → `https` on *Direct to App* and *To App* | All F1 traffic and the proxy-to-app hop are encrypted | A TLS scan of the public endpoint (`testssl.sh` or the ZAP TLS rules), plus an export of the App Service HTTPS-only setting (`az webapp show --query httpsOnly`) | `curl -sI http://<app>/` must return 301 to https or be refused. **Today's stand-in fails it:** ZAP reached `http://juice:3000` in clear text and the scan completed (`evidence/zap/zap-console.txt`) |
| missing-authentication | `authentication: none` → `client-certificate` on *To App* | Only the proxy can call the app; the app authenticates its caller | Proxy config showing the client certificate; app or ingress config requiring and verifying it; a captured handshake with `CertificateRequest` | `curl https://<app-internal>:3000/` with **no** client certificate must fail the TLS handshake. A 200 proves the YAML lied |
| unencrypted-asset | `encryption: none` → `transparent` on `juice-shop` and `persistent-storage` | The container's data and the host volume are encrypted at rest | Azure: the encryption setting on the disk or storage account (`az disk show --query encryption`). Locally: BitLocker or LUKS status of the Docker data volume | Copy the SQLite file off the raw volume without the key: it must be unreadable. **Today's stand-in fails it:** `docker cp juice:/juice-shop/data/juiceshop.sqlite` opened directly, header `SQLite format 3`, 28 user rows readable (`evidence/threagile/unencrypted-asset-check.txt`) |

### Two rules that still fire

- **cross-site-scripting (elevated).** No honest YAML edit closes this. The rule fires because the asset is a custom-developed web application. You could only silence it by declaring that the app isn't a web app, or isn't custom code, which would be a false model. Closing it needs output encoding in the code, plus a negative test: Lab 3 REQ-012 posts `<img src=x onerror=alert(document.domain)>` as a review and checks that it renders as text. Juice Shop is meant to fail that test.
- **missing-build-infrastructure (medium).** A model edit can close this one, and it should. The course model has no repository, pipeline or registry, which is exactly why Threagile flags it. Architecture-v2 adds them (TB-2, TB-5, F2–F4), and threats T-02 and T-07–T-10 live there. The rule was right that the model was incomplete. It was not a defect in the system.

Threagile also reports **Repudiation: n/a** and **Denial of Service: n/a** for this model. That is not evidence that those threats are absent. The model has no log asset and no capacity data, so the rule set has nothing to fire on. T-04, T-05, T-16 and T-20 come from the manual DFD pass, not from the tool.

## New rows from Lab 5.3 (entry points missing from the 5.1 DFD)

My first pass of the DFD had F1 as the only public entry into App Service. Enumeration found four more. Each was added to the model as a flow (F7–F10) with its own threat: T-14 (`/metrics`), T-15 (`/ftp`, `/encryptionkeys`, `/support/logs`), T-16 (`socket.io`) and T-17 (`/b2b/v2`). T-19 (`POST /api/Users` with `{}`) came from the same probing. Details are in `attack-surface.md`.
