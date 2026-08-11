# Codex mission: full P0 completion for `otlichniy-ulov`

## Mission

Take the current PR branch `hardening/p0-secrets-and-system-gates-20260805` from its present state to the strongest verifiable completion state possible in one continuous engineering run.

This is not a narrow bug-fix task. Treat the repository as a production system and close the complete chain:

1. reproducible local execution;
2. architecture and implementation review;
3. parser/order lifecycle correctness;
4. database and migration correctness;
5. backend, admin service, admin web, Docker and security validation;
6. clean Git history and PR evidence;
7. production-safe deployment readiness without mutating production.

Do not stop after the first edit, first green targeted test, first environment mismatch, or first failed full suite. Continue the loop:

`inspect -> reproduce -> fix root cause -> add regression -> run narrow checks -> run broader checks -> review diff -> repeat`

Use subagents for parallel investigation where useful, but the main agent owns integration, verification and the final state.

## Mandatory first reads

Read these before editing:

- `AGENTS.md`
- `docs/_index.md`
- `docs/changelog/codex-project-memory.md`
- `docs/26-catalog-source-of-truth.md`
- `docs/28-stability-playbook.md`
- `docs/29-ai-knowledge-base.md`
- `docs/33-task-completion-gate.md`
- PR #7 description and current diff when GitHub access is available

## Starting conditions

- Work only inside the dedicated Codex worktree created by the launcher.
- The operator's original worktree contains unrelated staged, modified and untracked runtime evidence. Never reset, clean, stash, overwrite or modify that original worktree.
- Start from the latest `origin/hardening/p0-secrets-and-system-gates-20260805`, not from a hard-coded historical SHA.
- GitHub-hosted Actions may be blocked before checkout by account billing/spending limits. Do not treat those red checks as code execution evidence.
- The host currently exposes Python 3.14.6 as the default Python. The repository expects Python 3.13 in backend CI and Python 3.12 for admin service; production Dockerfiles currently use Python 3.12. Do not install project dependencies into the system Python 3.14 environment.

## Non-negotiable safety rules

- Do not access or mutate production databases, production containers, production Telegram/MAX accounts, external secrets or deployed hosts.
- Do not print secret values.
- Do not rotate credentials automatically. Report required rotations as an external action.
- Do not delete runtime evidence or unrelated files.
- Do not merge PR #7.
- Do not deploy.
- Do not weaken tests, security gates, type checks, lint rules or business invariants merely to obtain green output.
- Do not use SKU-specific parser hacks when a general rule is possible.
- Preserve canonical order history and raw source evidence.

## Required workstreams

Delegate investigation to subagents where available, then integrate centrally.

### 1. Environment and reproducibility

Audit and repair `scripts/run_local_system_integrity.sh` so it works on CachyOS even when host Python is 3.14 only.

Required properties:

- no dependency installation into system Python 3.14;
- backend CI compatibility verified under Python 3.13;
- production backend runtime compatibility explicitly verified under Python 3.12 because `backend/Dockerfile` uses 3.12;
- admin service verified under Python 3.12;
- prefer ephemeral Docker/venv execution with deterministic dependency installation;
- preserve separate logs and a machine-readable summary;
- correct signal/exit-code propagation;
- no false `PASS` when a section was skipped unexpectedly;
- explicit, documented optional skips only;
- rerunnable and idempotent;
- shell syntax and regression tests for the launcher/integrity runner.

Resolve or explicitly document the current mismatch between backend CI Python 3.13 and production backend Docker Python 3.12. Test both; do not silently pick one.

### 2. Git and worktree hygiene

- Confirm the dedicated worktree is detached from the operator's dirty worktree.
- Record starting SHA and branch state.
- Keep commits coherent by root cause.
- Never force-push.
- Before publishing, inspect the complete diff against `master` and the previous PR head.

### 3. Architectural review of PR #7

Review every changed file, not only recent additions.

Pay special attention to:

- facade/implementation splits such as `orders.py` / `orders_impl.py`, `schemas.py` / `_schemas_impl.py`, review queue/convergence wrappers, reparse wrappers and worker handler wrappers;
- module-global monkeypatch synchronization;
- FastAPI router registration and runtime global lookup;
- Pydantic validator inheritance and duplicate validators;
- circular imports;
- SQLAlchemy listener lifecycle;
- duplicated source, dead code and drift risk;
- public/private import compatibility;
- transaction boundaries and autoflush behavior;
- accidental 10k-line churn caused by file moves or wrappers.

Do not preserve a wrapper merely because it exists. If a direct, smaller implementation is safer, refactor to it while retaining regression coverage. Minimize long-term maintenance cost and review risk.

### 4. Order lifecycle invariants

Establish one explicit lifecycle matrix and enforce it consistently across ingestion, edits, reparse, repair, convergence, review queue, API responses, exports and summaries.

At minimum verify:

- `active`
- `partial`
- `needs_admin`
- `rejected`
- `canceled`
- `awaiting_delivery`
- any non-null `delivery_status`
- archived orders

Required invariants:

- stale `error_text` is audit data, not current error state;
- `rejected` remains unresolved and visible;
- `canceled` is terminal and absent from active error/review work;
- `awaiting_delivery` remains visible when truly problematic but is read-only for automated mutation;
- any order with delivery custody cannot be automatically reparsed, rebuilt, deduplicated, stem-matched or rewritten;
- explicit `order_ids`, `reason_codes` and broad scopes cannot bypass lifecycle protection;
- edited Telegram/MAX payloads cannot resurrect or rewrite protected orders;
- repeated delivery of the same edit is idempotent;
- distinct protected edits remain auditable;
- direct repository upserts cannot bypass worker-level protection;
- normal unprotected edits still work.

Search for every direct assignment to order/line status, raw text, customer metadata, delivery state and archived state. Review every mutation path, not only functions already touched by the PR.

### 5. Parser, catalog and replay correctness

- Run parser gold corpus and hard negatives.
- Run all parser/reparse/replay/ingress tests.
- Validate adversarial cases already added: fractions, OCR decimal, package multiplication, `+` separated products, phone numbers, polite tails, repeated lines.
- Add real-message regressions for any newly discovered failure.
- Verify catalog source-of-truth rules and alias mutation boundaries.
- Verify startup healing, catalog sync, MAX history sync and replay paths do not bypass lifecycle protection.
- Check idempotency and provider-aware identity for Telegram and MAX.
- Do not rewrite existing catalog-linked order semantics from message wording or export headers.

### 6. Database and migration correctness

- Verify one Alembic head.
- Run migration/model metadata checks.
- Detect duplicate indexes and hidden test workarounds.
- Test fresh schema creation and upgrade paths supported by the repository.
- Review foreign keys, uniqueness, nullable compatibility columns and MySQL/SQLite differences.
- Verify transaction rollback on failure and no partial mutation in repair/reparse jobs.
- Test idempotency keys and reruns.
- Use only local disposable databases/containers.

### 7. Backend and worker correctness

- Run targeted tests first for each fix.
- Run the complete backend suite under Python 3.13.
- Run critical production-runtime tests under Python 3.12.
- Verify worker startup, retry, exactly-once ingress, message snapshots, catalog healing, reconciliation and watchdog code paths.
- Inspect concurrency, SQLAlchemy session ownership, listener leakage, thread/process globals and retry semantics.
- Confirm destructive helpers cannot be invoked without lifecycle guards.

### 8. Admin service and API correctness

- Run full admin service pytest under Python 3.12.
- Run strict export contract as one suite.
- Verify FastAPI TestClient runtime.
- Verify list/detail error-state consistency.
- Verify `errors_only`, review queue, database summary and convergence all use the same lifecycle rules.
- Verify auth, middleware, CSRF/cookies, rate-limit buckets and mutating API contracts where affected.
- Run `make check-post-preflight` when applicable.

### 9. Admin web correctness

- Run lint, build and full unit tests.
- Run Playwright smoke tests in a reproducible environment.
- Verify UI does not show canceled orders as active errors.
- Verify real problem states remain visible.
- Check API type contracts and no stale generated artifacts are committed.

### 10. Security and repository integrity

- Run tracked secret scan and all guard tests.
- Verify deleted secrets are not reintroduced.
- Scan implementation files behind facades, not only public wrappers.
- Review env handling, Docker build contexts and generated/runtime artifacts.
- Confirm `.gitignore`, `.dockerignore`, `.llmignore` and `.copilotignore` do not hide required source or include secrets.
- Report credentials that require external rotation without exposing their values.

### 11. Docker and production-like local validation

Using disposable local resources only:

- build backend, admin service and admin web images;
- verify image Python versions and copied source paths;
- start the minimum local compose stack needed for health checks;
- run migrations against a disposable DB;
- verify service health endpoints;
- run synthetic Telegram/MAX ingress and edit canaries;
- run synthetic lifecycle/reparse/review convergence canaries;
- verify canonical raw text and protected statuses remain unchanged;
- stop and clean only resources created by this mission.

Do not connect to production volumes or networks.

### 12. Test quality and false-green prevention

- Ensure every root-cause fix has a regression test.
- Remove tests that merely duplicate implementation details without protecting behavior.
- Detect skipped tests, unexpected xfails and environment-dependent false greens.
- Preserve full logs for failed and successful runs.
- Run tests in multiple orders where global state leakage is plausible.
- Re-run the full suites after all fixes, not only targeted tests.

## Required final gates

The mission may claim repository-level completion only when all applicable gates pass on the final exact SHA:

1. agent completion contract;
2. repository guard unit tests;
3. tracked secret scan;
4. export source invariant scan;
5. ruff baseline;
6. backend compile;
7. Alembic single-head;
8. catalog alias mutation policy;
9. parser gold and hard-negative gate;
10. full backend pytest under Python 3.13;
11. critical backend production-runtime checks under Python 3.12;
12. FastAPI TestClient check;
13. admin service compile and full pytest under Python 3.12;
14. strict export tests and source invariants;
15. admin web lint, build, unit and Playwright smoke;
16. all three Docker builds;
17. disposable local migration and health smoke;
18. synthetic lifecycle/ingress/reparse canaries;
19. final complete diff review.

If one gate cannot run, exhaust safe local alternatives first. Then mark the mission `BLOCKED`, naming the exact missing capability and preserving all successful evidence.

## Evidence package

Create a final evidence directory under:

`artifacts/codex-p0-completion/<UTC timestamp>/`

Include:

- `summary.md`
- `summary.json`
- starting and final SHA;
- environment versions;
- exact commands and exit codes;
- per-gate logs;
- test counts and skipped tests;
- Docker image/runtime versions;
- local canary results;
- `git diff --stat master...HEAD`;
- remaining external blockers;
- production deployment plan, without executing it.

Do not commit large logs or generated evidence unless repository policy explicitly requires it. Keep evidence local and reference paths in the final report.

## Publishing

After all repository-level gates pass:

- create coherent commits;
- push the final commits to `origin/hardening/p0-secrets-and-system-gates-20260805` if authentication and policy allow;
- never force-push;
- update PR #7 with exact final SHA and evidence summary if GitHub access is available;
- keep PR draft because production verification and credential rotation are external unless they have actually been completed by an authorized operator.

If push is unavailable, leave clean local commits in the dedicated worktree and print the exact non-force push command.

## Final response contract

Finish with exactly one of:

- `Completion state: COMPLETE` — only if every repository-level gate above passed on the exact final SHA;
- `Completion state: BLOCKED` — if any required evidence remains unavailable.

The final response must contain:

- final SHA;
- commits created;
- root causes fixed;
- full gate table with PASS/FAIL/BLOCKED;
- evidence directory;
- whether changes were pushed;
- whether PR #7 was updated;
- external actions still required before production deployment.

Do not finish with a plan, a list of suggested commands, or “tests should pass”. Perform the work first.