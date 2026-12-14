# Peer review received

CPS 5981 · Lab 5.7 · author Oscar Mejia

**Status: no review received yet. Nothing below is a finding.**

Lab 5.7 needs a classmate, assigned in minutes 0–15 of the laboratory session, to review my pull request and post at least five findings as PR review comments. This submission was prepared outside the session with no partner, so no review exists. I have not written findings on my own behalf: a self-review placed in this file would misrepresent who raised them, and the lab requires a verbatim export.

## What happens when a partner is assigned

1. The pull request is open: [mejiaroo1/DevSecOps-Intro#1](https://github.com/mejiaroo1/DevSecOps-Intro/pull/1). Add the partner as a collaborator: `gh api -X PUT repos/mejiaroo1/DevSecOps-Intro/collaborators/<partner-login>`.
2. After the partner posts their findings, replace everything below the line with the verbatim export. Do not edit it.

```bash
PR=1; REPO=mejiaroo1/DevSecOps-Intro; OUT=submissions/unit05/peer-review-received.md
gh api repos/$REPO/pulls/$PR/comments --paginate \
  --jq '.[] | "### \(.user.login) on \(.path)\n\n\(.body)\n"' > $OUT
gh api repos/$REPO/pulls/$PR/reviews --paginate \
  --jq '.[] | "### Review by \(.user.login) (\(.state))\n\n\(.body)\n"' >> $OUT
```

3. Answer every finding in `dispositions.md`.

## Where a reviewer is most likely to find something

This list is for the author's preparation. These are not findings.

- `architecture-v2.png` is a scripted render, not a Threat Dragon export (disclosed in `architecture-v2.md`).
- I-2, T-07, T-09 and T-10 have no evidence, because Lab 5.5 was not run.
- In `attack-surface.md`, EP-11, EP-17 and EP-18 are inside F1 rather than modelled as separate flows.
- C-1's control was proven on a throwaway repository, not on the course fork (M-8).

---

*(verbatim export goes here)*
