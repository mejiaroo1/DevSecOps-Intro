# Analysis Memo 2

Finding taken from the Lab 1 (LR1) unremediated scan of Juice Shop, observation run [35016362156](https://github.com/mejiaroo1/juice-shop/actions/runs/35016362156), confirmed again on the stock v20.0.0 image used for this threat model. This is not the missing CSP header: that finding was promoted and fixed on the course fork. This memo uses a finding that was left open.

## As a vulnerability

**The finding — what is wrong**

Every response I asked for carries `Access-Control-Allow-Origin: *`. A request to `/rest/products/search?q=` with `Origin: https://evil.example` still returns the JSON body, so a page on another site can read the catalogue the shop just sent. Source on the fork is `app.use(cors())` in `server.ts`. There is no `Access-Control-Allow-Credentials`, and this image does not set a session cookie, so a credentialed cross-origin read is not what I observed.

**What it is called — a CWE or a plain name**

CWE-264 (permissions, privileges, and access controls), ZAP rule 10098, Cross-Domain Misconfiguration. A missing restriction on who may read the response, rather than a bug in the search query itself.

## As a risk

**If…**

an attacker puts a page on another site and a signed-in customer opens it while the shop is in another tab

**…then**

that page can read whatever the shop will hand to `*` — today the public catalogue; the day we start putting account or basket JSON on the same responses, it can read that too, and we will not have a list of which third-party sites saw it

**What you are not sure about**

I could not confirm that a browser actually attaches the JWT (it lives in JSON, not in a cookie) on a cross-origin call, which is the fact that decides whether this is catalogue leakage or account leakage. Lab 1 also noted there is no `Access-Control-Allow-Credentials`. I am sure about the header: curl showed `*` on `/` for this v20.0.0 run, matching the LR1 register.

## Which version goes in front of a named manager, and why?

The risk version goes in front of the course coordinator (or a shop owner deciding whether to leave `cors()` on “allow everything” for the next release). The vulnerability version tells them a scanner rule and a CWE; it does not tell them what they would have to explain to customers if basket JSON ever rides the same `*` header. I would switch to the vulnerability version only if the decision in front of that person is “do we change this ZAP rule from WARN to FAIL,” because then the CWE and the instance count are the thing they are signing. I would change my mind if we measured a credentialed cross-origin read of an order: that fact would make the risk version too mild, and I would want both — the CWE for the ticket, and the customer-notification sentence for the coordinator.
