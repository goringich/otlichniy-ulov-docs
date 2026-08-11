---
title: Автономная система заказов — продуктовый аудит 2026-08-02
type: audit
status: current
tags: [orders, catalog, parser, automation, reports, performance, proof]
updated: 2026-08-02
related:
  - "[[26-catalog-source-of-truth]]"
  - "[[28-stability-playbook]]"
  - "[[32-parser-health-pipeline]]"
  - "[[33-task-completion-gate]]"
  - "[[34-collection-automation]]"
  - "[[36-production-order-reconciliation]]"
---

# Автономная система заказов: аудит и усиление

## Решение

Работа классифицирована как `product + technical + proof`. Репозиторий не
зарегистрирован в Product Operating Standard: `product doctor` возвращает
`not_product`, поэтому readiness нельзя подтверждать через product manifest.
Согласно [[33-task-completion-gate]], состояние прохода — `BLOCKED`, пока нет
deploy и прямой проверки production-заказов после запуска изменённого кода.

## Проверенный исходный снимок

Доступный sanitized parser-health snapshot содержит `821` заказ, `2330` строк:

- `1711 ok`;
- `579 unknown_item`;
- `40 bad_qty`;
- в operational каталогах `18/19`: `34 unknown_item`, `0 bad_qty`, `1 ok`.

Частые operational clusters: `инжир`, `черешня`, `филе судака на коже` и
ложный фрагмент расписания `утро ( :30–12:30) — 260$`. Первые три нельзя
автоматически превратить в SKU без operator-owned catalog truth. Последний
закрыт как общий non-order regression. Snapshot не содержит достаточной
production provenance и потому имеет fail-closed health state; это не live
доказательство текущего состояния БД.

## Что объединено в одну систему

### Автосбор и отчёты

- Worker выполняет scheduler tick в существующем runtime loop.
- Пустой получатель безопасно заменяется единственным активным владельцем,
  связанным с Telegram; неоднозначность становится `misconfigured`.
- Состояние, ошибки, последний успешный tick, reminder и report сохраняются в
  `collection_automation_state` и видны в настройках.
- После простоя отправляется только последнее актуальное напоминание.
- Daily report идемпотентен, исключает архив и видит line-level problems даже
  при ошибочно оставшемся `active` header.

### Каталог, ручной ремонт и память

- Новая/изменённая строка не может ссылаться на SKU другого каталога.
- Выбор SKU сохраняет исходное operator/customer название строки и приводит
  status к `ok` или `bad_qty` по фактическому количеству.
- После чистого ремонта order status пересчитывается; старый `partial` не
  остаётся навсегда.
- Явный ручной SKU repair обучает текущий item и `catalog_item_memory` только
  безопасному не-generic, class-compatible, unambiguous alias.
- Явное редактирование aliases заменяет, а не воскрешает удалённую историческую
  память. Повторное подтверждение alias идемпотентно.
- Клиентские сообщения не создают товар и не расширяют catalog truth.

### Parser/ML

- Price/schedule fragment больше не становится заказом с qty `30`.
- Offline gold v2 расширен до `25` реальных форм; текущий evaluator показывает
  `top-1=1.0`, `quantity/unit=1.0`, `false_confident=0`, hard-negative
  violations `0`.
- Safety gate требует минимум `50` leakage-safe operator/gold examples.
  Поэтому auto-match остаётся закрытым: 25 хороших примеров не являются
  основанием выдумать ещё 25 или ослабить порог.
- Legacy `OrderRecognizer` больше не обещает второй «будущий local ML» путь:
  его local-mode явно abstain-ится, а единственный production semantic policy
  остаётся в evaluation-gated `ai/parser_fallback.py`.

### Производительность и честность UI

- Dashboard берёт server aggregates, а не выдаёт пять preview rows за общее
  число заказов.
- Analytics больше не подменяет недоступный API demo-данными.
- Основные analytics aggregates исключают архив, считают line problems и
  сокращают повторные count-запросы.
- Settings загружает настройки, точки, чаты и каталоги параллельно.
- Orders search имеет debounce, а расширенные analytics panels не блокируют
  основные метрики.
- Delivery не дублирует запрос активной очереди при первом открытии, а Users
  после определения роли запускает basic/full выборки параллельно без stale
  closure.
- Product UI и исходящие generated messages используют plain copy без
  декоративных emoji. Единая граница очищает также edit/photo/document и
  прямые bridge-adapter маршруты; отдельные reaction actions сохраняют
  протокольное значение. Plain и старые decorated reply-кнопки одинаково
  маршрутизируются в команды. Входной `raw_text` не меняется, чтобы не
  разрушить parser/audit evidence.

## Verification evidence

- `backend/tests`: `871 passed`.
- collection automation: `9 passed`; все эти проверки также входят в полный
  backend suite.
- real message/confidence/replay targeted: `172 passed`.
- manual edit/memory: `6 passed`.
- parser-health contract: `6 passed`.
- analytics business scope: `2 passed`.
- export files: `17 passed`.
- settings allow-list/plain-copy unit scope: `15 passed`.
- touched backend/admin modules: `py_compile` passed.
- admin-web plain-copy gate: passed.
- TypeScript syntax parse: `100` files, `0` diagnostics.
- AI/RAG project index rebuilt: `394` sources, `1919` chunks; этот audit и
  изменённые automation/manual-memory/plain-copy источники присутствуют в
  индексе.
- Offline gold evaluator: `25` cases, zero failures and zero
  false-confident matches.

## Незакрытые доказательные слои

1. Health gate не смог обновить host snapshot: lock-файл runtime доступен
   только для чтения. Состояние хоста/Hyprland/GPU в этом проходе не проверено.
2. Docker socket и локальные API `8000/8010/4173` недоступны; deploy/restart и
   live business check не выполнены.
3. `make check-post-preflight` fail-fast остановился на известном deadlock
   минимального FastAPI TestClient в локальном Python `3.14.5`. Production image
   использует Python `3.12`.
4. Полная единая export-команда прошла 32 теста и зависла на первом settings
   HTTP test по той же причине; четыре export-файла отдельно прошли 17/17.
5. `npm ci` не может разрешить `registry.npmjs.org`; targeted Delivery/Users
   regressions написаны, но `npm test` не нашёл Vitest, а запущенный
   `npm run build` остановился после plain-copy gate из-за отсутствующего
   `tsc`. TypeScript dependencies остались неполными.
6. Production reconciliation, применение исправлений к реальным заказам и
   подтверждение нулевого operational backlog требуют доступного runtime и
   operator-owned решений по отсутствующим позициям каталога.

Ни один из этих пунктов нельзя заменить локальным unit test или словом
«готово».
