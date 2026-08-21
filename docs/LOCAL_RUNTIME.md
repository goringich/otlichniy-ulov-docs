# Local runtime vs production

The local admin UI is a **local development/operations surface** by default. In the standard compose setup it reads the local `admin_service`, which reads the local persistent MySQL volume (`tg_orders_mysql_data`). It is not a live view of the production database.

This distinction matters most on **Orders -> Problems**: that tab requests `errors_only=true` across the local database, so its page count is a local historical-backlog metric. It must not be interpreted as the error count of the current production collection.

## Supported local loop after pulling source

The compose application services use code baked into Docker images; they do **not** bind-mount the repository source. Therefore `git pull` alone does not update the code served by the already-running local API, worker, admin API, or admin web.

After pulling new source, run:

```bash
git pull
bash scripts/local_runtime_refresh.sh
```

`local_runtime_refresh.sh` rebuilds/recreates the application services, deliberately excludes the `mysql` service, waits for the runtime to become ready, and then runs the status command. The persistent `tg_orders_mysql_data` volume is preserved.

Hard-refresh the browser after the refresh completes so the admin UI cannot keep an old static bundle in the current tab.

## One-command status

Run from the repository root:

```bash
bash scripts/local_project_status.sh
```

It prints:

- local branch/SHA;
- exact dirty worktree entries, including untracked files;
- the production runtime SHA recorded in `docs/state/current.json`;
- tracked current-live order/attention/problem-line metrics separately from historical backlog;
- relevant container status;
- local total active orders;
- local problem orders and pages at 20 rows/page;
- local problem-line status counts;
- local orders missing authoritative provider identity;
- newest local order timestamp, data age/freshness, and recent local catalogs.

A local DB with `local_db.data_freshness=stale` is not evidence about the quality of the current live parser even if its historical backlog is large.

## Metric vocabulary

Use these names consistently:

- **current live attention** — unresolved/expected-attention rows in a named current collection/report scope;
- **production historical backlog** — all non-archived historical problem orders in production;
- **local historical backlog** — the same kind of all-history query, but against the local MySQL volume;
- **expected abstain** — a visible fail-closed state such as `item_stopped`, not a parser mistake.

Never compare two counts unless their data source and scope are the same.

## When local and production disagree

Check, in order:

1. `bash scripts/local_project_status.sh`;
2. if source was just pulled, `bash scripts/local_runtime_refresh.sh`;
3. exact `source.dirty.*` entries;
4. `local_db.data_freshness` and newest local order timestamp;
5. `docs/state/current.json` freshness and `production_runtime_commit`;
6. fresh production evidence in issue #4 when production truth is required.

If direct local SQL and the local UI disagree after a runtime refresh, inspect the refreshed `/orders?errors_only=true` `X-Total-Count`; do not attribute the discrepancy to production.
