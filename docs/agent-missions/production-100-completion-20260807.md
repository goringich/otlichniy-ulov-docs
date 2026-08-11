# Production 100% completion mission — 2026-08-07

## Outcome

Take `goringich/otlichniy-ulov` from the current PR #7 hardening state to the strongest repository-level production-complete state that can be proven on one exact final SHA.

This mission includes every still-applicable acceptance criterion from issue #4 and PR #7. It is not complete when code merely looks correct, targeted tests pass, or a plan is written. Continue until every applicable repository gate below is PASS on the exact final SHA, or until a genuinely external capability blocks further progress.

The starting branch is `completion/production-100-20260807`, created from PR #7 HEAD `f4c16a304a6ce04ac90dda58c294e21be5976709`.

Do not discard or bypass existing PR #7 lifecycle/security/parser protections.

## Required first reads

Before editing, read:

- `AGENTS.md`
- `.github/copilot-instructions.md`
- `docs/_index.md`
- `docs/changelog/codex-project-memory.md`
- `docs/26-catalog-source-of-truth.md`
- `docs/28-stability-playbook.md`
- `docs/29-ai-knowledge-base.md`
- `docs/33-task-completion-gate.md`
- issue #4 and PR #7 when GitHub access is available
- the complete diff `master...HEAD`

Inspect the current implementation before accepting old issue text as current truth. Some issue #4 work is already present: unified collection notification digest/outbox, operator parser feedback, normal-vs-deep order search, server-side `hide_delivered`, and part of fail-closed catalog automation. Preserve working implementations and verify them instead of rewriting them without a root cause.

## Safety boundaries

- Work only in the dedicated worktree created by the launcher.
- Never reset, clean, stash, overwrite or mutate another worktree.
- Never access production databases, production containers, production volumes, production Telegram/MAX accounts, deployed hosts or real secret values.
- Never send real Telegram/MAX messages.
- Never deploy or merge a PR.
- Never rotate credentials automatically. Credential rotation is an external owner action.
- Never weaken tests, security gates, parser constraints, lifecycle guards, auth controls or completion criteria to get a green result.
- Never change canonical `raw_text` during repair/reconciliation.
- Never invent SKU, pack data or catalog truth.
- Ambiguous evidence must abstain rather than guess.
- Use disposable local databases/containers only.

## Completion loop

For every workstream repeat:

`inspect -> reproduce/measure -> identify root cause -> regression -> implement -> targeted verification -> broader verification -> diff review`

Do not stop on the first failure. Fix directly related failures within scope and rerun the relevant gates. If global state or order dependence is suspected, rerun tests in multiple orders/processes.

## Workstream A — exact current-state convergence

Build a machine-readable ledger mapping every issue #4 and PR #7 acceptance criterion to one of:

- already implemented + direct evidence;
- partially implemented + exact gap;
- missing + exact gap;
- externally blocked.

Do not use percentages as evidence. Every criterion needs a source path, test/gate, and final state.

## Workstream B — Orders API/UI performance

The main `/orders` flow must stop doing expensive work that the UI does not need.

Required properties:

- no mandatory full `COUNT(*)` on every list request;
- cursor/keyset pagination for the hot UI path using a stable `(event_at, id)` or equivalent ordering;
- no offset-only pagination on the hot path;
- indexable persisted/materialized event timestamp or an equally measurable indexable design; avoid runtime `coalesce(source_message_ts, created_at)` on the hot path;
- normal search must not scan `raw_text`; deep search remains an explicit separate mode;
- `hide_delivered` is server-side;
- line error summary and chat metadata must not require N+1 behavior or an avoidable chain of extra SQL round trips;
- request cancellation/keep-previous-data must preserve stable UI behavior;
- backward compatibility must be explicit and measured, not achieved by preserving an expensive default forever;
- migration/index changes must be safe for MySQL and supported test databases.

Performance acceptance on a disposable production-like database:

- initial `/orders` p95 < 300 ms;
- filter/pagination p95 < 200 ms;
- order detail p95 < 150 ms;
- hot list page <= 2 SQL round trips.

Measure real endpoint/database behavior. A pure function microbenchmark is not sufficient evidence.

## Workstream C — parser truth and supervised corpus

Operator corrections and parser decisions must become immutable, traceable supervised evidence.

For each relevant observation preserve enough sanitized/structured data to recover:

- catalog/version identity;
- chat/scope identity without exporting private customer data;
- fragment hash and permitted sanitized fragment representation;
- prior candidates/decision;
- chosen catalog item;
- quantity, unit and pack decision;
- source and actor class;
- timestamp;
- positive/negative outcome;
- parser/model/evaluation version where applicable.

Provide deterministic train/calibration, validation and untouched holdout partitioning that prevents leakage across catalog/chat/time boundaries.

Release/evaluation gates must report at least:

- SKU/match precision;
- segmentation errors;
- quantity/unit errors;
- duplicate-line regressions;
- wrong product class;
- silent wrong-SKU.

A parser change that worsens required holdout gates must fail closed.

## Workstream D — Memory v2

Do not use legacy flat aliases as unqualified truth.

Required model/behavior:

- product identity is separate from alias observations;
- observation provenance/source is explicit;
- confidence is explicit;
- observations can be positive or negative;
- product class/form/species/brand/unit/pack evidence is represented where available;
- first/last seen and confirmation counts are retained;
- lifecycle state includes `candidate`, `trusted`, `quarantined` or a documented equivalent;
- manual corrections create supervised observations;
- confirmed catalog imports can create observations without overriding catalog truth;
- collision/contradiction analysis prevents unsafe promotion;
- negative/conflicting evidence prevents automatic promotion;
- every promotion is auditable and reversible;
- scope is at least chat group/city + product identity where the available domain model supports it;
- memory cannot create an SKU or rewrite the operator-entered catalog source of truth.

Migration from legacy memory must be idempotent and fail closed on ambiguity.

## Workstream E — AI/ML production safety

The AI layer may rank known catalog candidates; it may not manufacture business truth.

Required properties:

- embeddings are candidate retrieval only inside the current catalog/scope;
- deterministic class/form/unit/pack constraints veto impossible matches;
- calibrated reranker uses supervised evidence and a fresh evaluation artifact;
- production auto-match cannot activate without the required fresh artifact and quality gate;
- target auto-match precision >= 99.5%;
- silent wrong-SKU = 0 on required gold/holdout;
- wrong product-class = 0;
- wrong weight/discrete conversion = 0;
- duplicate-line regression = 0;
- rollout state supports `shadow -> canary -> production` or an equivalent explicit state machine;
- drift monitoring can fail closed and automatically return the system to shadow/disabled auto-match when precision/evidence becomes invalid;
- no external LLM call is needed to run deterministic tests/evaluation.

## Workstream F — catalog lifecycle v2

Converge catalog scheduling/open/close/finalization onto one authoritative lifecycle contract rather than divergent implicit JSON state.

Required lifecycle states or documented equivalents:

`draft -> preflight_failed/ready -> scheduled -> opening -> open -> closing -> closed -> finalizing -> finalized`

Required invariants:

- next-window preparation is explicit and inspectable;
- activation uses per-chat locking/advisory or row locking as appropriate;
- replacement/open is atomic;
- operations are idempotent by durable key;
- worker downtime catch-up cannot double-open or double-close;
- blocked lifecycle exposes exact blocker reason and action;
- unchanged blocker state produces one deduplicated notification, not spam;
- closing intake remains available without erasing parser debt;
- irreversible/final export/delivery operations remain fail-closed on unresolved parser/business blockers.

Avoid a migration merely to rename existing equivalent states. Prefer the smallest normalized design that can be proven correct and maintained.

## Workstream G — historical order classification and guarded cleanup

Provide deterministic classification/reporting for existing debt:

- segmentation;
- wrong SKU;
- wrong unit/pack;
- duplicate;
- missing catalog item;
- genuine ambiguity.

Mutation tools must be:

- dry-run first;
- checksum-bound;
- drift-safe;
- backup-aware;
- preservation-diff producing;
- idempotent or explicitly resumable;
- incapable of changing canonical `raw_text`;
- incapable of mutating `canceled`, `awaiting_delivery`, any non-null delivery-custody order, or other protected states through broad or explicit scopes;
- abstaining on ambiguous catalog/lifecycle evidence.

Sanitized reports must not export provider/customer identifiers or unredacted order text.

## Workstream H — lifecycle/ingress/replay invariants

Search every mutation path, not only files already changed by PR #7.

Verify Telegram, MAX, replay, startup healing, history sync, direct repository upsert, reparse, safe sweep, review, convergence, exports and summaries.

Required semantics:

- stale `error_text` is audit history, not current error truth;
- `rejected` is unresolved and visible;
- `canceled` is terminal and absent from active repair/review work;
- `awaiting_delivery` remains visible when actually problematic but read-only for automatic mutation;
- any non-null delivery custody protects the order from automatic rewrite/repair/dedup/reparse;
- explicit IDs/reason codes/all-orders switches cannot bypass lifecycle gates;
- protected edits cannot resurrect or rewrite protected orders;
- repeated identical edits are idempotent;
- distinct protected edits remain auditable without changing canonical order state;
- Telegram/MAX identities cannot collide across providers/chats/catalogs;
- normal unprotected edits continue to work.

## Workstream I — architecture, DB and security

Review the full changed surface and directly related implementation for:

- facade/implementation splits and monkeypatch drift;
- process-global SQLAlchemy listeners and leaked test state;
- duplicate indexes/model metadata;
- circular imports and runtime global lookup;
- transaction/autoflush boundaries;
- direct mutation helpers that bypass lifecycle policy;
- dead compatibility code;
- god objects and avoidable duplicated source;
- auth/middleware/rate-limit regressions;
- tracked/generated secrets and Docker build context exposure.

Refactor only where it reduces a concrete correctness/maintenance risk and add regression evidence. Do not perform mass cosmetic rewrites.

## Required exact-SHA repository gates

The final exact SHA may be called repository-complete only when all applicable gates below PASS:

1. agent completion contract;
2. repository guard unit tests;
3. tracked secret scan;
4. export source invariant scan;
5. ruff baseline;
6. backend compile;
7. Alembic single head;
8. fresh schema creation plus supported upgrade path;
9. migration idempotency/rollback checks where applicable;
10. catalog alias mutation policy;
11. parser gold corpus;
12. production-derived hard negatives;
13. adversarial parser/ingress/replay tests;
14. supervised corpus/holdout/evaluation gates;
15. full backend pytest under Python 3.13;
16. critical backend production-runtime checks under Python 3.12;
17. FastAPI TestClient runtime check;
18. full admin service pytest under Python 3.12;
19. strict export contract;
20. applicable POST/catalog preflight gates;
21. admin-web lint;
22. admin-web typecheck;
23. admin-web full unit tests;
24. admin-web production build;
25. Playwright smoke;
26. backend Docker build;
27. admin-service Docker build;
28. admin-web Docker build;
29. disposable MySQL migrations and service health smoke;
30. synthetic Telegram ingress/edit canary without outbound send;
31. synthetic MAX ingress/edit canary without outbound send;
32. lifecycle/reparse/review/convergence preservation canary;
33. Orders performance SLO on a production-like disposable dataset;
34. test-order/random-order reruns where global leakage is plausible;
35. final complete diff review against `master` and starting SHA.

A required skipped, unavailable, stale or unexecuted gate is not PASS.

When GitHub-hosted Actions fail before checkout because no runner is allocated, record that as infrastructure evidence, not a code failure. Exhaust safe local Docker/runtime alternatives before marking a gate BLOCKED.

## Evidence package

Create a local evidence directory under:

`artifacts/production-100-completion/<UTC timestamp>/`

Include at minimum:

- `summary.md`;
- `summary.json`;
- starting SHA and final SHA;
- environment/runtime versions;
- criterion ledger for issue #4 + PR #7;
- exact commands and exit codes;
- per-gate logs;
- test counts/skips/xfails;
- migration results;
- parser/holdout metrics;
- performance measurements and dataset description;
- Docker image/runtime versions;
- synthetic canary results;
- `git diff --stat master...HEAD`;
- external production blockers only.

Do not commit bulky generated logs or private runtime evidence.

## Git publishing

After repository gates pass:

- review the complete diff;
- create coherent commits grouped by root cause/workstream;
- push only with fast-forward/non-force semantics to `completion/production-100-20260807` when authentication permits;
- create/update a draft PR to `master` with exact SHA and evidence summary when GitHub access permits;
- do not merge;
- keep credential rotation, production backup/deploy and real live canaries external until explicitly authorized and actually executed.

## Final response contract

Finish with exactly one state:

- `Completion state: COMPLETE` only if every applicable repository-level gate passed on the exact final SHA;
- `Completion state: BLOCKED` otherwise.

Report:

- starting and final SHA;
- commits created;
- root causes fixed;
- changed files grouped by workstream;
- issue #4 + PR #7 criterion ledger;
- complete gate table with PASS/FAIL/BLOCKED and direct evidence;
- test counts and runtime versions;
- parser/holdout metrics;
- Orders SLO measurements;
- evidence directory;
- whether commits were pushed and PR updated;
- only the genuinely external actions remaining before production handoff.

Do not finish with a plan, suggested commands, or an unsupported claim of success.