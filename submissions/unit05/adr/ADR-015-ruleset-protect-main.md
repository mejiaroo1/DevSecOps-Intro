# ADR-015: `main` changes only through a pull request with a passing required check, enforced by a repository ruleset

**Status:** Accepted and validated (2026-12-13) on `mejiaroo1/cps5981-lab5-rulesets`, ruleset `protect-main`, id 29449438. It is still to be applied to `mejiaroo1/DevSecOps-Intro` and to the Lab 1 fork `mejiaroo1/juice-shop`, where `master` currently has **no** protection.

**Context**

- **Threat:** T-02 (Tampering on F2: unreviewed or failing code reaches `main` and is deployed by F3).
- **Invariant:** I-3.
- **Boundary and choke point:** workstation → TB-2, choke point CP-2.

Lab 1's ZAP gate and Lab 4's memo both found that "enforced" meant "enforced by habit". The workflow could fail, and nothing stopped a direct push to `master`. Lab 4's identity matrix (ID-05) records that I can push directly, edit `.zap/rules.tsv` and approve my own changes.

**Decision**

Create a branch ruleset on the default branch with:

- enforcement **Active**
- an **empty** bypass list
- **Restrict deletions**
- **Block force pushes**
- **Require a pull request before merging**, with 0 approvals (solo variant; with a partner it would be 1)
- **Require status checks to pass**, with the `test` job selected

The ruleset is created through the API, `POST /repos/{owner}/{repo}/rulesets`. The request body is kept in `evidence/T-02/ruleset-request.json`, so it can be reapplied and diffed.

**Alternatives rejected**

- **Classic branch protection.** It works, but it lets admins bypass by default unless "Do not allow bypassing" is set, and it is configured per branch rather than by pattern. Rejected in favour of rulesets.
- **Convention ("always open a PR").** This is what Lab 1 had, and it failed the Lab 4 test. Rejected.
- **Requiring one approval while solo.** It is impossible without a second account, and creating a sock-puppet reviewer would fake the control. Rejected. The PR and check requirements are kept, and the missing reviewer is recorded as RR-15a.

**Consequences accepted**

- Every change, including typo fixes, needs a branch, a PR and a green check.
- If GitHub Actions is down, nothing merges.

**Validation evidence (`evidence/T-02/`)**

- **Positive:** PR #1 "docs: positive test". `test` passed in 4 s, then it was squash-merged as `b04ed6d` at 2026-12-14T04:01:56Z.
- **N1, direct push:** `GH013: Repository rule violations found for refs/heads/main … Changes must be made through a pull request … Required status check "test" is expected.`
- **N2, force push:** `GH013 … Cannot force-push to this branch.`
- **N3, merge PR #2 whose check fails:** `Pull request … #2 is not mergeable: the base branch policy prohibits the merge.`
- **N3b, admin override:** `gh pr merge 2 --squash --admin` → `Repository rule violations found … Required status check "test" is failing.` This confirms that an empty bypass list binds the repository owner too (assumption A-7).
- **Effective rules on `main`:** `deletion`, `non_fast_forward`, `pull_request`, `required_status_checks`, all from ruleset 29449438 (`T-02-effective-rules.json`).

Each negative test failed because of the rule under test, and each message names that rule. None failed for an unrelated reason such as auth, network or a missing branch.

**Residual risk**

- **RR-15a, admin can change the control.** The repository admin can edit or disable the ruleset, or add themselves to the bypass list, so the control holds against contributors, not against a compromised admin account. Lab 4 established that the admin is me and that I own every role. **Owner:** Oscar Mejia. **Review method:** a monthly check that the ruleset JSON is unchanged (`gh api repos/{owner}/{repo}/rulesets/29449438 | diff - evidence/T-02/T-02-ruleset-protect-main.json`). This is threat T-20. **Next review:** 2027-01-13.
- **RR-15b, availability.** An Actions outage blocks merges. This is accepted.
- **RR-15c, no second pair of eyes.** With 0 required approvals, a PR proves only that the check passed, not that anyone else read the change. Owner Oscar Mejia; revisit when a collaborator exists.

**Links:** T-02, T-20 · I-3 · ADR-014 (depends on this ADR) · Lab 4 `analysis-memo-4.md`, `identity-matrix.md` ID-05.
