---
title: Production hardening contract — orders, lifecycle, memory, AI
status: current
tags: [production, orders, lifecycle, parser, memory, ai, safety]
updated: 2026-08-11
---

# Production hardening contract

Этот документ фиксирует инварианты P0-hardening. Это не заявление о production deploy: код считается repository-complete только после exact-SHA gate из [[33-task-completion-gate]], а live production — только после backup, миграций, canary и post-deploy evidence.

## Заказы и historical truth

- `raw_text` — неизменяемый источник исторического сообщения; repair/reparse/cleanup не переписывают его.
- `error_text` — исторический audit, а не current error truth. Текущая проблема определяется статусом заказа и проблемными `order_lines`.
- `canceled`, `awaiting_delivery`, `not_delivered`, archived orders и любой order с delivery custody не мутируются обычным line editor/автоматическим repair/reparse/convergence.
- Hard-delete заказа запрещён: пользовательское delete создаёт soft archive и сохраняет `raw_text`, строки и deliveries.
- Hard-delete каталога запрещён: пользовательское delete переводит каталог в archive semantics.
- Catalog item, на который уже ссылается хотя бы одна историческая строка заказа, нельзя физически удалить или bulk-clear.
- После первой исторической ссылки matching identity позиции (`SKU/item_code`, title, unit, pack, aliases) immutable; новая продуктовая истина создаётся новой позицией/версией каталога.
- `replace_existing` каталога запрещён после появления первого заказа. Для новой продуктовой истины создаётся новая версия/clone каталога.
- Historical cleanup идёт только `dry-run plan -> SHA256 -> drift check -> atomic apply`. Любой drift abort'ит всю транзакцию.

## `/orders` hot path

- Нормальный UI использует keyset/cursor pagination с `(event_at, id)` и `include_total=false`.
- `event_at` — persisted/generated indexable timestamp; `COALESCE(source_message_ts, created_at)` разрешён только как compatibility fallback до миграции.
- Cursor ordering и predicate обязаны иметь одинаковый tie-break: ASC/ASC или DESC/DESC.
- Нормальная cursor-page использует максимум два SQL round-trip: один индексируемый page query и один batched problem-line count только для ID текущей страницы. Глобальная агрегация всей `order_lines` запрещена.
- Pickup-admin scope входит в page SQL через `EXISTS`; он не добавляет отдельный production round-trip.
- Catalog window в list hot path — `$[opened_at, closed_at)$` и не требует отдельного round-trip.
- Обычный search не включает тяжёлый `raw_text`; это только explicit `deep_search`.
- Admin-web abort'ит устаревший cursor request, кеширует reference data и инвалидирует cache после mutation.
- Production-like SLO gate измеряет оба SQL вместе на disposable MySQL 8.4 с 100k orders и сохраняет `EXPLAIN FORMAT=JSON` для page и page-line-count запросов.

## Catalog lifecycle v2

Authoritative states:

`draft -> ready -> scheduled -> opening -> open -> closing -> closed -> finalizing -> finalized`

Дополнительный fail-closed state: `preflight_failed`.

Инварианты:

- Любой manual create/clone/open/close проходит через lifecycle events в той же транзакции, что legacy `catalogs.status` projection.
- Per-chat/catalog row locks защищают concurrent open/replace.
- `closed_at` — exclusive intake boundary.
- `finalized` terminal. Lifecycle-v2 archive нельзя unarchive; для повторного использования создаётся новая версия каталога.
- Archive разрешён только после `finalized`. Historical closed catalog, который finalizer сознательно зарегистрировал как baseline без replay, получает terminal transitions с reason `baseline_existing_closed_no_replay`.
- Existing legacy `archived` rows при первой lifecycle migration bootstrap'ятся как `finalized`, а не `draft`.

## Memory v2

- Product identity хранится отдельно от alias observations.
- Observation содержит provenance, confidence, polarity и state.
- States: `candidate`, `trusted`, `quarantined`, `rolled_back`.
- Operator correction SKU создаёт trusted negative для старого SKU и trusted positive для нового; старое доверие отзывается до collision check нового.
- Confirmed catalog title — trusted positive observation.
- Historical/automatic aliases из catalog import — только candidate до подтверждения.
- Legacy `catalog_item_memory.aliases` — compatibility projection только trusted positive observations; candidate не может попасть в production matcher через legacy поле.
- Cross-identity collision и trusted negative evidence fail-closed переводят конфликт в quarantine.

## Parser truth и AI rollout

- Operator edits создают immutable parser resolution/operator examples.
- Evaluation использует deterministic temporal split `70% train / 15% validation / 15% untouched holdout`.
- Production auto-match gate: holdout precision `>= 99.5%`, false-confident rate `<= 0.1%`, hard-negative violations `= 0`, malformed shadow `= 0`.
- Valid evaluation не активирует AI автоматически. Rollout: `validated_candidate -> shadow -> canary -> production`.
- Artifact scoped минимум по `catalog_id` + `catalog_version`; scoped artifact без явного `catalog_id` или artifact соседнего каталога fail-closed.
- Matcher и runtime/health flags используют один rollout authority; unscoped legacy observability предпочитает false-negative activation status ложному positive.
- Drift guard пересчитывает только examples текущего catalog scope и при safety regression переводит artifact в `rolled_back`; runtime немедленно fail-closed.

## Historical classification

`backend/scripts/classify_historical_bad_orders.py` read-only классифицирует каждый current bad order в один основной класс:

- `parser_error` — catalog/lifecycle consistent, текущий parser всё ещё требует review;
- `catalog_mismatch` — assigned catalog/chat/provider/window не согласованы;
- `historical_corruption` — структурный state drift или текущий parser уже разрешает старую problem-line.

Protected orders всё равно входят в отчёт, но получают `mutation_eligible=false`.

## Release gates

Обычный PR validation разделён на два слоя, чтобы полный release gate не использовался как debugger:

1. `trusted-fast-pr-gate.yml` автоматически запускается из trusted base workflow definition и после проверки same-repository PR + exact current head выполняет только затронутые subsystem checks. Для draft PR это terminal fast-validation step текущей итерации.
2. Когда PR переведён в ready-for-review, fast-green ещё раз проверяет live head SHA и автоматически dispatch'ит `trusted-self-hosted-pr-gate.yml` на тот же exact SHA. Ручной `gh workflow run ... -f pr_number=... -f expected_head_sha=...` остаётся только recovery/bootstrap механизмом, а не нормальным рабочим циклом.

Новый commit на PR отменяет смысл старого validation evidence: concurrency прекращает старый fast run, а terminal full gate разрешён только после повторной exact-head проверки. Fork/cross-repository head не допускается в trusted self-hosted execution.

Repository release evidence обязано включать:

- tracked secret guard + exact current-tree Gitleaks;
- ruff/compile/full backend/admin-service/admin-web suites;
- single Alembic head;
- fresh MySQL 8.4 `upgrade head -> downgrade -1 -> upgrade head`;
- parser gold/hard negatives/holdout gates;
- admin-web build/Vitest/Playwright;
- Docker builds;
- disposable MySQL health/migration verification;
- production-like `/orders` benchmark and EXPLAIN;
- final complete diff review on one exact SHA.

Skipped/unrun gate не является PASS. Если GitHub runner завершает job до checkout (`steps=null`), это infrastructure `BLOCKED`, а не failure или success кода.

## Production boundary

Repository verification не разрешает автоматически:

- rotation реальных credentials;
- production DB backup или mutation;
- deploy/migration/restart;
- Telegram/MAX outbound/live canary.

Эти действия выполняются отдельно и только с production backup, exact verified SHA, before/after evidence и rollback readiness.
