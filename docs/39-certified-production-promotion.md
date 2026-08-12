# Certified production promotion

This document defines the delivery boundary after repository certification.

## Source authority

A production deployment may start only from the current `master` commit. The
promotion workflow resolves that commit back to exactly one merged,
same-repository pull request and then requires terminal exact-SHA evidence for
the pull request head from `trusted-self-hosted-pr-gate.yml`.

The evidence artifact must:

- be named `otlichniy-ulov-exact-sha-<PR_HEAD_SHA>`;
- belong to a successful `workflow_dispatch` run of the trusted full gate;
- contain `exact-head.txt` equal to the merged PR head;
- contain `gate-summary.txt` with successful backend, admin-service, admin-web,
  Playwright, Gitleaks, Docker-build and disposable-MySQL/SLO gates.

Missing, expired, ambiguous or mismatched evidence blocks deployment.

## Production trust domain

The normal `github-runner-otlichniy-ulov` runner remains CI-only. Production
uses a different repository-scoped identity and label:

- Unix identity: `github-runner-otlichniy-ulov-prod`;
- runner label: `otlichniy-ulov-production`;
- persistent source root: `/var/lib/otlichniy-ulov-production/current`;
- persistent operational state: `/var/lib/otlichniy-ulov-production/state`;
- GitHub Environment: `production`.

The production workflow is dormant unless the repository variable
`PRODUCTION_DEPLOY_ENABLED` is exactly `true`.

## State preservation

Source convergence never owns production secrets or generated evidence.
`.env`, `runtime-reports/` and `backups/` live under the persistent state root
and are linked into the deployment checkout. Promotion uses `rsync --delete`
for source while explicitly excluding those three state paths.

A local `flock` prevents two deployments from mutating the runtime at once.

## Rollout sequence

After certification, the workflow:

1. validates the dedicated production runner identity;
2. verifies the requested SHA is still the exact current `master`;
3. resolves the unique merged PR and its head SHA;
4. validates and downloads trusted terminal evidence;
5. checks out that exact master commit without persistent GitHub credentials;
6. converges source into the persistent production checkout while preserving
   state;
7. calls `make sync` with the exact expected SHA.

`make sync` remains the only mutation entrypoint. It performs local exact-SHA
precheck, production build/prebuild checks, a verified compressed database
backup, migrations, force-recreate of all persistent app/ops services and the
live postcheck. A failed health/provenance check prevents a green deployment.

## Bootstrap boundary

The workflow does not grant itself production access. A separate host bootstrap
must register the dedicated runner, stage the existing production `.env` into
the protected state root, create/verify the GitHub `production` Environment and
only then set `PRODUCTION_DEPLOY_ENABLED=true`.

Until that bootstrap is completed, pushes to `master` cannot mutate production.
