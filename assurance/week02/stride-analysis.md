# STRIDE analysis — Juice Shop v20.0.0

Target: `bkimminich/juice-shop:v20.0.0` on `127.0.0.1:3000`. Ticks are only what observation supports. An unticked box was still checked: nothing found, and the note says what I went looking for.

## Customer — External entity

| Category | Ticked | Notes |
| --- | --- | --- |
| Spoofing | yes | See below |
| Tampering | no | See below |
| Repudiation | no | See below |
| Information disclosure | no | See below |
| Denial of service | no | See below |
| Elevation of privilege | no | See below |

**What you found, and what you looked for and did not find**

Found: two sign-in posts with the wrong password both returned `401 Invalid email or password` in 0.018s and 0.010s. There was no visible delay and no change in the message, so an actor can keep guessing. Looked for and did not find: any second factor on that response, any sign the account is locked, or any notice that the customer would be told. Tampering on the customer-as-person is unticked because I did not watch them change another customer's data from the browser chrome alone. Denial of service is unticked because I did not flood the login page; two failed attempts are not a volume test. Elevation of privilege is unticked: the register response gave `role: customer` and I did not look for a way to become admin.

## Storefront — Process

| Category | Ticked | Notes |
| --- | --- | --- |
| Spoofing | no | See below |
| Tampering | no | See below |
| Repudiation | no | See below |
| Information disclosure | yes | See below |
| Denial of service | no | See below |
| Elevation of privilege | no | See below |

**What you found, and what you looked for and did not find**

Found: no `Content-Security-Policy` header on `/` (command 3), so an injected script runs unrestricted on pages that already render other customers' review text (`/rest/products/1/reviews` returned two messages for Apple Juice, including one from `admin@juice-sh.op`). Every response I pulled also carried `Access-Control-Allow-Origin: *`, so another origin can read the same catalog JSON. Looked for and did not find: evidence that the server recalculates an order total rather than accepting a price sent with a basket. I never placed an order; the basket for this account was empty. Tampering stays unticked for that reason. Spoofing of the storefront process itself is unticked — I was talking to the process on port 3000, not a stand-in. Denial of service is unticked: I issued a handful of searches, not a continuous load. Elevation of privilege is unticked: I stayed a customer.

## Login service — Process

| Category | Ticked | Notes |
| --- | --- | --- |
| Spoofing | yes | See below |
| Tampering | no | See below |
| Repudiation | yes | See below |
| Information disclosure | no | See below |
| Denial of service | no | See below |
| Elevation of privilege | no | See below |

**What you found, and what you looked for and did not find**

Found: this process decides who the customer is for the rest of the session. A correct email and password returned a JWT in JSON (`authentication.token`, `bid: 6`, `umail: oscar.lab2@example.com`) and no cookie. Wrong passwords failed immediately with the same sentence both times. Looked for and did not find: any record the customer or the university could later read that lists which sign-ins happened. `/rest/order-history` existed and was empty, which is orders, not sign-ins. Register stored `lastLoginIp: 0.0.0.0`, which is not a usable trail. Denial of service is unticked because I saw no rate limit but also did not test one. Tampering and information disclosure on this process are unticked: I did not see it rewrite another row, and the 401 body did not disclose whether the email exists. Elevation of privilege is unticked: the issued token was for the customer I registered.

## SQLite catalog — Data store

| Category | Ticked | Notes |
| --- | --- | --- |
| Spoofing | no | See below |
| Tampering | yes | See below |
| Repudiation | no | See below |
| Information disclosure | yes | See below |
| Denial of service | no | See below |
| Elevation of privilege | no | See below |

**What you found, and what you looked for and did not find**

Found: it holds the product, account, and basket records the mission sentence is about. Search returned Apple Juice (1000ml) at 1.99; `/api/Products/1` returned the same price; login created basket 6 tied to user 24. Looked for and did not find: whether the connection is authenticated per customer or with one shared account. I never saw a query, only JSON the application produced from this store. Spoofing of the store itself is unticked. Repudiation is unticked: I have no evidence of missing row-level logs, only that I did not see them. Denial of service and elevation of privilege are unticked — I did not fill the disk or become a database admin.

## Uploaded files — Data store

| Category | Ticked | Notes |
| --- | --- | --- |
| Spoofing | no | See below |
| Tampering | no | See below |
| Repudiation | no | See below |
| Information disclosure | yes | See below |
| Denial of service | no | See below |
| Elevation of privilege | no | See below |

**What you found, and what you looked for and did not find**

Found: the application offers a profile picture upload (`POST /profile/image/file` exists; without a file it returned 400). The register response set `profileImage` to `/assets/public/images/uploads/default.svg`, and that path returned 200 with no login, so files in that folder are served to any browser that asks. Looked for and did not find: whether a file I actually uploaded is served back to another customer's browser, which is the fact that decides how much this store can hurt the mission. I did not upload one. Tampering is unticked for the same reason — I did not overwrite another account's image. Denial of service is unticked: I did not try a large file. The diagram now has an arrow into this store; the remaining gap is that I still have not watched a customer-supplied file cross it.
