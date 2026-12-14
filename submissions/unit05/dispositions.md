# Dispositions

CPS 5981 · Lab 5.7 · author Oscar Mejia

**Status: no findings to answer yet.** No peer review has been received (see `peer-review-received.md`). This file has one row per finding once the export exists. Every row must follow the rules below.

- **Accepted** findings point to the commit or file that changed.
- **Rejected** findings cite an ADR or evidence file. "We disagree" is not a reason.
- **Deferred** findings become a residual-risk entry with an owner and a date.

| Finding | Disposition | Reason | Change made or ADR cited | Evidence |
| --- | --- | --- | --- | --- |
| — | — | Awaiting peer review | — | — |

## Review I owe my partner

This is also pending. When I am assigned a partner's pull request, I will post at least five findings in the lab format: `[F-n] file, ID · threat · Severity`, then Observation, Evidence and Suggested action. I will cover the lab's six checks:

1. The two-engineer sketch of their boundaries.
2. Breaking one invariant.
3. The thirteenth endpoint.
4. Negative tests failing for the stated reason.
5. Residual risk and owners.
6. At least five findings.

The two checks I can apply most sharply come from my own run:

- **Negative tests that fail for the wrong reason.** For example, a 401 for a missing token presented as proof of entitlement.
- **Endpoints that no route grep can see.** For example, auto-generated REST resources.
