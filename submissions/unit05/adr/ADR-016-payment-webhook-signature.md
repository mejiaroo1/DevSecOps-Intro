# ADR-016: Payment webhooks are accepted only with a valid signature and a fresh timestamp

**Status:** Proposed (2026-12-13). Not validated, because the stand-in application has no payment webhook.

**Context**

- **Threat:** T-12 (Tampering on F6b: a forged "payment succeeded" callback is trusted as internal).
- **Boundary:** external → TB-4, across TB-7.
- **Assumption:** A-2 ("the payment API signs every webhook"). If A-2 is false, T-12 is fully open.

F6 is outbound, and its responses and callbacks are untrusted input, exactly like F1. A webhook endpoint is public by necessity, because the provider must reach it, so the only thing separating it from F1 is what the handler checks.

**Decision**

1. The webhook route verifies an HMAC-SHA256 signature over the raw body and timestamp, using the provider's signing secret. The secret is stored in Key Vault and read through the app's managed identity (F5a).
2. Reject with 401 when the signature is missing or invalid, or when the timestamp is more than 5 minutes old (replay).
3. After verification, re-fetch the payment status from the provider's API (F6). The webhook only triggers the lookup; it is not the source of truth.
4. Record each accepted and rejected webhook as an audit event on F12 (T-04).

**Alternatives rejected**

- **IP allowlisting the provider's address ranges.** Provider ranges change, and anything else hosted in the same cloud range passes the check. Rejected as the primary control. It is acceptable as an extra layer.
- **Trusting the payload because the URL is secret.** The URL ends up in logs, which Lab 5.3 showed are world-readable today (T-15). Rejected.

**Consequences accepted**

- Rotating the signing secret needs a short window in which both secrets are accepted.
- Every webhook costs one extra provider API call.

**Validation evidence (designed)**

- **Positive:** a correctly signed webhook returns 200, and the order moves to *paid* only after the API re-fetch.
- **Negative:** an unsigned body returns 401. A valid signature with the timestamp minus 10 minutes returns 401. Altering one byte of the body returns 401.
- **Evidence file:** `evidence/T-12/` (to be created).

**Residual risk**

- **RR-16a.** If the signing secret leaks, anyone can forge webhooks until it is rotated. The leak path is Key Vault scope, which is T-11. Owner Oscar Mejia; review 2027-02-28.

**Links:** T-12, T-04, T-11 · assumption A-2.
