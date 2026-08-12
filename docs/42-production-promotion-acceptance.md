# First certified deployment acceptance

The first deployment through the dedicated production runner is a bootstrap acceptance run,
not evidence until the complete transaction finishes.

Required evidence from one workflow run:

- `CERTIFIED_MASTER=PASS` with current `master`, source PR/head and trusted run id;
- exact checkout verification;
- `PRODUCTION_PRECHECK=PASS` on the persistent deployment checkout;
- a non-empty, gzip-valid MySQL backup created before migration;
- migration to the canonical Alembic heads;
- all intended persistent services recreated;
- Telegram poller state `running` and Docker health `healthy`;
- reconciliation watchdog, MAX history sync and historical catalog autopilot health `healthy`;
- API/admin health and `/orders` + `/catalogs` live route probes pass;
- final `PRODUCTION_POSTCHECK=PASS`;
- final `CERTIFIED_PRODUCTION_DEPLOY=PASS sha=<current-master>`;
- `/var/lib/otlichniy-ulov-production/state/last-deployed-sha` equals the deployed master SHA.

A failed or cancelled bootstrap run leaves automatic deployment enabled only if the host
bootstrap owner explicitly keeps the repository variable enabled; operationally it should
be disabled again until the failure is resolved.
