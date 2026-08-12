# Production runner bootstrap checklist

This checklist is intentionally host-only. It contains no production secrets.

A bootstrap is accepted only when all of the following are true:

- the dedicated Unix identity is `github-runner-otlichniy-ulov-prod`;
- the repository-scoped runner is online with label `otlichniy-ulov-production`;
- the runner cannot read `/home/goringich/.ssh` or `/home/goringich/.config/gh/hosts.yml`;
- `/var/lib/otlichniy-ulov-production/state/.env` exists, is owned by the production identity and is not tracked by Git;
- persistent `runtime-reports/` and `backups/` state directories exist under the same state root;
- the repository GitHub Environment `production` exists;
- `PRODUCTION_DEPLOY_ENABLED` remains false/missing until all previous checks pass;
- after enablement, the first deployment is an explicit `workflow_dispatch` for the exact current `master` SHA;
- `CERTIFIED_MASTER=PASS`, `PRODUCTION_PRECHECK=PASS`, database backup success,
  `PRODUCTION_POSTCHECK=PASS`, and `CERTIFIED_PRODUCTION_DEPLOY=PASS` all appear in the same deployment run;
- only after that first accepted run is automatic push-to-master promotion considered active.

The normal `github-runner-otlichniy-ulov` CI identity must not be reused for this purpose.
