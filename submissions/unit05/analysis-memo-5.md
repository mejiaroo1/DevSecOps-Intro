# Analysis Memo 5: Threat assessment versus security architecture

CPS 5981 · Unit 05 · Oscar Mejia · 2026-12-13

## The two practices

In OWASP SAMM's Design function, **Threat Assessment** identifies what can go wrong. You walk the system's elements and boundary crossings from an attacker's point of view and record each threat with a mitigation. **Security Architecture** shapes the design so that security is enforced by structure: where checks live, which components are reused, and whether every path is forced through them. The first produces a list of threats. The second decides whether the system has a place where those threats can be stopped once for every path.

## Found by threat modeling, missed by architecture review: T-20, the ruleset's own owner

An architecture review of my pipeline boundary passes it. Choke point CP-2, ruleset `protect-main`, is exactly what security architecture asks for:

- **One mechanism.** It sits on the single path F2 → F2b → F3.
- **Declarative.** It is four rules in one JSON object (`evidence/T-02/T-02-ruleset-protect-main.json`).
- **Fails closed.** N1, N2 and N3 were each refused with a message naming the rule.
- **No bypass.** The admin override (`gh pr merge --admin`, N3b) was refused with "Required status check "test" is failing". Structurally, nothing more is needed.

Threat modeling still found a threat there. Running STRIDE on the *Repository* element and asking the Repudiation question ("could someone change this and deny it, or change it unseen?") produces **T-20**. The ruleset is configuration that the repository admin can edit, set to Evaluate, or extend with a bypass entry. My own Lab 4 identity matrix says that admin is me, holding every role (ID-05), and nothing alerts on a ruleset change.

The architecture review looked at *how enforcement is structured* and found it sound. The threat model looked at *who can reach the enforcer* and found it unwatched. T-20 is in the register as Open, with a monthly ruleset-diff review as its interim mitigation (ADR-015, RR-15a), and it is the reason ADR-014 lists the ruleset as a dependency.

## Found by architecture review, missed by threat modeling: endpoints with no route line (I-7)

My threat models from Lab 2, Lab 3 and the first pass of 5.1 all drew the application as one public flow, F1, and enumerated threats against the flows I could see. That process did find the basket IDOR (Lab 3 THREAT-15, now T-01). It then marked it *Mitigated*, because a requirement (REQ-003) existed.

What no threat-model row contained was the **structural** fact the Lab 5.6 route audit exposed:

- Juice Shop's central checks verify identity, not entitlement.
- 54 of the 99 API route lines carry no guard on their own line.
- The `finale` generator creates `/api/<Model>s` and `/api/<Model>s/:id` for 14 models with **no route line at all**.

The probe confirmed the consequence (`evidence/attack-surface/auto-rest-probe.tsv`): `GET /api/Recycles/1`, which is one customer's recycling request with its address id, and `GET /api/Quantitys`, which is stock levels, both answer an anonymous caller with 200. At `server.ts:400` the guard for `PUT /api/Products/:id` is commented out, and nothing else covers that verb.

A DFD cannot show an endpoint that the code never names, so a STRIDE pass over flows will never produce a row for it. Only reading how enforcement is organised can, by classifying routes into *entitlement / identity only / deny all / own check / none* and asking what the central check actually proves. That is why I-7 is recorded as *Holds where registered · coverage Open*. The choke point fails closed, but only for routes that go through it. ADR-011's response is architectural rather than a list of more threats: one entitlement middleware, plus a registration wrapper that refuses to start the app when a route has no policy entry.

The same review explains the mismatch in finding M-4. Lab 3 marked THREAT-15 and THREAT-17 *Mitigated*. Lab 5 shows both violated in the running system (`evidence/I-1/`, `evidence/I-4/`). The threat model was correct about the threats. It was wrong about the system, because it never examined the mechanism it was counting on.

## One change to my own process

**No threat or invariant gets the status *Mitigated* until a negative test has run and its output is saved under `evidence/<ID>/`.** Until then, the strongest allowed status is *Designed*.

This would have stopped Lab 3 from marking THREAT-15 and THREAT-17 *Mitigated* on the strength of a requirement. It also forces the architecture question every time: to write a negative test, I have to name the mechanism that should refuse the request. Naming it is when I find out whether the mechanism exists, and whether every path reaches it.

I am applying the rule now. In Lab 5, T-02 is the only row marked Validated, and everything without evidence stays Open with an owner and a date.
