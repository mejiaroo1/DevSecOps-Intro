# ADR-014: The pipeline gets Azure access only through a pinned OIDC subject, and production deploys by digest

**Status:** Proposed (2026-12-13). This was not validated: Lab 5.5 (optional, Azure for Students) was not run.

**Context**

- **Threats:** T-07 (an untrusted branch pushes an image), T-09 (a mutable tag is overwritten), T-10 (registry admin password used instead of a managed identity).
- **Invariant:** I-2.
- **Boundaries and flows:** TB-2 → TB-3 (F3) and inside TB-3, from TB-5 to TB-4 (F4). Choke point CP-3.

F3 is where a GitHub identity becomes an Azure identity. Whatever the federated credential trusts can push to the registry. Whatever F4 pulls is what runs. Lab 4 showed how easily granted and reachable access diverge: `ci-deployer` could not `get secrets`, yet it obtained every Secret by mounting one into a pod. The same gap here would be "can push to ACR" turning into "controls production".

**Decision**

1. Use a user-assigned managed identity `id-lab5-deploy` with **one** federated credential:
   - issuer `https://token.actions.githubusercontent.com`
   - subject `repo:mejiaroo1/DevSecOps-Intro:environment:production`
   - audience `api://AzureADTokenExchange`

   No wildcard subjects, and no app registration with a client secret.
2. The GitHub environment `production` allows deployment branches `main` only. Combined with ADR-015, only reviewed code that passed its check can run in it.
3. Give the identity the `AcrPush` role on **one** registry, nothing at subscription scope. App Service's own managed identity gets `AcrPull` on the same registry. The ACR admin user stays disabled (T-10).
4. App Service references the image as `registry/app@sha256:<digest>` and never as a tag. Release tags are locked (`az acr repository update --write-enabled false`) (T-09).
5. The client, tenant and subscription ids go in repository *variables*, not secrets. None of them is secret: the protection is the subject pin.

**Alternatives rejected**

- **A service principal with a client secret stored in GitHub secrets.** It is a long-lived, copyable credential that works from any branch, fork or laptop once leaked. Rejected. T-07 would be wide open.
- **Subject `repo:mejiaroo1/DevSecOps-Intro:*` or `ref:refs/heads/*`.** Any branch could deploy. In AWS, the same mistake is a `StringLike` condition on `token.actions.githubusercontent.com:sub` with a wildcard. AWS makes it easier to write, because wildcards are a normal condition operator there, whereas an Azure federated credential subject must match exactly. Rejected.
- **Deploy by tag (`:latest`).** It is convenient, but a push to the tag silently changes production. Rejected. T-09 would stay open.

**Consequences accepted**

- Rollback means redeploying a previous digest, not re-tagging.
- Every new environment needs its own federated credential.
- A workflow that forgets `environment: production` fails at token exchange. That is intentional, but it confuses newcomers. Run #413 in the lab example is that failure for the wrong reason.

**Validation evidence (designed, not run)**

- **Positive:** `oidc.yml` from `main` in `production`: login succeeds, and `az group show` on the resource group returns it.
- **N1, wrong subject:** a job without `environment:` → `AADSTS70021 no matching federated identity record`.
- **N2, wrong branch:** run from `feature/x` → blocked by the environment's deployment-branch rule before the job starts.
- **N3, wrong scope:** `az group create -n rg-should-not-exist` → `AuthorizationFailed`.
- **Digest:** push a different image under the deployed tag → `az webapp config container show` digest unchanged.

**Residual risk**

- **RR-14a.** The whole design depends on ADR-015 holding. An admin who disables `protect-main` can merge anything into `main`, and `main` can deploy (T-20). Owner Oscar Mejia; review 2027-01-31.
- **RR-14b.** No evidence exists until an Azure run produces it. I-2 stays *Unverified*. Owner Oscar Mejia; due 2027-01-31.

**Links:** T-07, T-09, T-10, T-20 · I-2 · ADR-015 · Lab 4 `identity-matrix.md` ID-01 and ID-02.
