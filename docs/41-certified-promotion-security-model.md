# Certified promotion security model

The delivery controller is deliberately narrower than a generic deployment runner.

## Trust separation

- CI runner: validates untrusted/review code in the existing isolated CI domain.
- Production runner: runs only the reviewed workflow from `master` and is never used for pull-request testing.
- Production state: stored outside the Git worktree and never uploaded as workflow evidence.

## Required proofs before mutation

The production job must prove all of these facts before it stages source:

1. the target is still the repository's current `master` SHA;
2. that SHA maps to exactly one merged same-repository PR against `master`;
3. the merged PR head has a non-expired exact-SHA evidence artifact;
4. the artifact belongs to a successful `Trusted self-hosted PR gate` workflow-dispatch run;
5. the artifact's exact-head file matches the merged PR head;
6. backend, admin-service, admin-web, Playwright, Gitleaks, Docker and MySQL/SLO outcomes are all `success`.

Any missing proof fails closed.

## Mutation boundary

The controller does not execute arbitrary commands supplied by a PR description, issue,
comment or runtime database row. Its only production mutation entrypoint is the tracked
`scripts/certified_production_deploy.sh`, which stages the certified source and calls the
existing `make sync` transaction.

`make sync` owns build/preflight, backup, migration, runtime recreation and live postcheck.
The production workflow does not bypass those gates.

## Credentials

The GitHub workflow token is used only for same-repository read APIs and exact checkout.
`actions/checkout` uses `persist-credentials: false`. Production application secrets remain
in the host-only state `.env` and are never added to GitHub Actions secrets or artifacts by
this controller.
