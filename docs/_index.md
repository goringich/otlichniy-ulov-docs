---
title: Otlichniy Ulov — Map of Content
type: moc
status: current
tags: [moc, hub, project/otlichniy-ulov]
updated: 2026-08-20
---

# Otlichniy Ulov — карта документации

> [!info] Где смотреть
> Эти документы живут в репозитории `otlichniy-ulov/docs/` и одновременно отображаются в Obsidian под `/Отличный улов/docs/` через [[obsidian-repo-mounts]] (bind-mounts, не копии и не симлинки).

> [!important] Правила работы с базой знаний
> 1. Для текущего состояния сначала читать `../AI_CONTEXT.md`, `state/current.json`, `state/problem-registry.json` и `state/system-map.json`. Длинные changelog/audit документы не считаются current truth автоматически.
> 2. После causal routing открывать только контрактные docs затронутого слоя. `changelog/codex-project-memory` — история/continuation context, а не обязательный первый файл.
> 3. Не строить догадки о бизнес-логике из шаблона Excel или текста клиента — authoritative truth у каталога и контрактов.
> 4. Любая правка поведения/контракта обновляет соответствующий документ; новая production evidence обновляет `state/*`, если меняется текущий ответ.
> 5. Любая метрика качества должна иметь scope. Historical backlog, all-DB и client Telegram-report — разные срезы.

## 🧭 Точка входа

- `../AI_CONTEXT.md` — компактная AI-карта, status-answer algorithm и диагностическая цепочка.
- `state/current.json` — sanitized текущий runtime/business snapshot и scoped KPI.
- `state/problem-registry.json` — причинный реестр `active / expected_abstain / closed` проблем.
- `state/system-map.json` — machine-readable pipeline graph и symptom router.
- `state/README.md` — authority, freshness, scope и lifecycle control-plane файлов.
- [[00-project-brief]] — зачем продукт существует, основной сценарий, входы.
- [[01-requirements]] — обязательные инварианты.
- [[02-glossary]] — словарь терминов.
- [[25-project-handbook]] — справочник по компонентам.
- [[30-user-flows]] — пользовательские потоки по ролям.
- [[39-delivery-increments]] — клиентские вертикальные результаты/showcase gates.
- `delivery-increments.json` — machine-readable client-safe delivery projection.

## 🏗 Архитектура и данные

- [[03-architecture]] — gateway / worker / admin / web разделение.
- [[39-order-interpretation-architecture]] — полный lifecycle заказа: ingress, catalog binding, typed interpretation, AI fallback, provenance, review, replay и reporting boundary.
- `architecture/order-interpretation.json` — machine-readable ownership/invariants/root-cause routing для order pipeline.
- [[04-data-model]] — таблицы `chats / catalogs / catalog_items / orders / order_lines / order_deliveries / bot_settings`.
- [[19-bot-architecture]] — структура Telegram-бота.
- [[06-telegram-integration]] — Telegram integration/worker/ответный канал.
- [[38-production-hardening-contract]] — authoritative P0-инварианты orders/lifecycle/memory/AI и release boundary.

## 📦 Каталог и парсер

- [[39-order-interpretation-architecture]] — stage ownership и границы extraction / catalog resolution / quantity semantics / validation.
- [[05-parsing-rules]] — что распознаём, что нет, лимиты количества.
- [[26-catalog-source-of-truth]] — каталог как authoritative product truth.
- [[32-parser-health-pipeline]] — typed parser, diagnostics, shadow AI, repair queue, reparse и preflight.
- [[38-production-hardening-contract]] — Memory v2, catalog-scoped AI rollout, terminal lifecycle и historical preservation.
- [[changelog/codex-project-memory]] — historical/continuation memory; dated sections не переопределяют fresh state.

## 📝 Заказы и reconciliation

- [[28-stability-playbook]] — правила стабильности заказов.
- [[34-collection-automation]] — расписание сборов, напоминания и ежедневный отчёт.
- [[36-production-order-reconciliation]] — provider-to-report completeness, exactly-once, retry и безопасный backfill.
- [[37-autonomous-order-system-audit-2026-08-02]] — исторический аудит, не current-state KPI.
- [[38-production-hardening-contract]] — no-hard-delete, checksum-bound cleanup и runtime boundary.
- [[08-admin-flows]] — операционные сценарии.
- [[12-admin-panel]] — карта `admin-web`, разделы и роли.

## 📤 Excel-экспорт

- [[07-excel-export]] — обзор режимов и реализации экспорта.
- [[26-export-contract]] — строгий контракт strict/distribution экспорта.
- [[changelog/known-issues]] — evidence/history известных проблем; сверять со fresh state.

## 🔐 Безопасность

- [[11-security]] — базовые требования по секретам и окружению.
- [[24-admin-auth-and-integration-security-runbook]] — auth/CSRF/cookie runbook.
- [[27-security-runbook]] — чек-лист для PR в auth/middleware/export.
- [[31-rate-limit-buckets]] — карта рейт-лимитов middleware.

## 🛠 Эксплуатация

- [[10-ops-runbook]] — запуск, обновления, проверки.
- [[11-restart]] — короткий рестарт-чеклист.
- [[23-provider-bridge-runbook]] — мост к провайдерам.
- [[38-production-hardening-contract#release-gates]] — exact-SHA repository gates и production boundary.

## 🌐 Интеграции и API

- [[13-integration-api]] · [[14-api-reference]] · [[15-endpoint-consumers-matrix]]
- [[17-admin-service-endpoints-manual]] · [[18-integration-overview]]
- [[20-api-and-business-flows-for-mobile-integration]]
- [[22-messenger-agnostic-integration-spec]]

## 🤖 AI агенты, state и RAG

- [[29-ai-knowledge-base]] — current-state-first/RAG contract.
- `architecture/order-interpretation.json` — machine-readable карта полного order pipeline и causal routing.
- `state/README.md` — authority/freshness/problem lifecycle.
- `../scripts/check_ai_state.py` — consistency/privacy/causal graph gate.
- `../scripts/build_ai_project_index.py` — vector-ready index generator с priority/authority metadata.
- [[33-task-completion-gate]] — доказуемое завершение задачи.
- [[38-production-hardening-contract]] — инварианты, которые нельзя ослаблять рефакторингом.
- `../AGENTS.md` — global agent runbook.
- `../.github/copilot-instructions.md` — инструкции GitHub Copilot.
- `../CLAUDE.md` — точка входа Claude Code.

## 🧪 Качество и тесты

- [[09-testing-strategy]] — обязательные тесты по подсистемам.
- [[28-stability-playbook#тестовый-минимум]] — pre-merge чек-лист.
- [[33-task-completion-gate]] — terminal gate перед заявлением «готово».
- [[38-production-hardening-contract#release-gates]] — Gitleaks, migration rollback, holdout, Docker, SLO/EXPLAIN и exact-SHA evidence.

## 📜 История и решения

- [[changelog/codex-project-memory]] · [[changelog/decisions-log]] · [[changelog/implementation-status]] · [[changelog/known-issues]]
- [[PRODUCTION_ROADMAP]] · [[PRODUCTION_UPGRADE_v2.0]]

---

> [!tip] Соглашения этой базы
> - Заголовки секций — `## 🏷 Название` для быстрого визуального скана.
> - Связки — Obsidian-style `[[имя-файла]]`.
> - Frontmatter — `title / type / status / tags / updated`.
> - Имя файла — `NN-kebab-case.md`, где `NN` — стабильный префикс. Не переименовывай существующие без необходимости.
