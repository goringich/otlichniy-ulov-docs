---
title: AI agents knowledge base — current-state and RAG contract
status: current
tags: [ai, claude, copilot, codex, rag, context, knowledge-base]
updated: 2026-08-18
related:
  - "[[../AI_CONTEXT.md]]"
  - "[[state/README]]"
  - "[[_index]]"
  - "[[../AGENTS.md]]"
---

# AI-агенты и база знаний проекта

Папка `docs/` остаётся канонической базой контрактов и истории проекта, но текущий статус больше нельзя восстанавливать чтением всей базы подряд. Для этого существует компактный control plane в `docs/state/`.

## Обязательный порядок чтения

Для любой нетривиальной задачи:

1. `AI_CONTEXT.md` — правила навигации, North Star и диагностический алгоритм.
2. `docs/state/current.json` — текущий runtime/business snapshot и точный scope метрик.
3. `docs/state/problem-registry.json` — активные/закрытые проблемы, причины, evidence, next verification и closure conditions.
4. `docs/state/system-map.json` — causal routing по pipeline.
5. `AGENTS.md` — workflow и completion gate.
6. `docs/_index.md` — только после control plane, когда нужна широкая документация.
7. `docs/changelog/*` — история и объяснение эволюции, а не источник текущего статуса.

Этот порядок одинаков для Codex, Claude и Copilot.

## Поверхности

| Агент | Entry point | Первый current-state слой |
|---|---|---|
| OpenAI Codex / agent runners | `AGENTS.md` → `AI_CONTEXT.md` | `docs/state/current.json` |
| Claude Code | `CLAUDE.md` → `AI_CONTEXT.md` | `docs/state/current.json` |
| GitHub Copilot | `.github/copilot-instructions.md` → `AI_CONTEXT.md` | `docs/state/current.json` |
| Local RAG / embeddings | `scripts/build_ai_project_index.py` | priority/authority metadata puts `AI_CONTEXT.md` and `docs/state/*` first |
| Obsidian | `docs/_index.md` for browsing | `docs/state/README.md` for current-status semantics |

## Что является источником истины

При конфликте данных приоритет такой:

1. fresh sanitized production evidence с явным runtime и scope;
2. обновлённый `docs/state/current.json`;
3. `docs/state/problem-registry.json`;
4. текущий код, тесты и контрактные docs;
5. актуальные GitHub issues/PR;
6. historical changelog/audit/старые screenshots и counts.

Старый `49/32`, старый unresolved-count или давний audit не должны возвращаться в ответ, если свежий current-state определяет другой client-facing scope.

## Причинная дисциплина

Видимая проблема с заказом не равна parser bug.

Используй `docs/state/system-map.json` и двигайся по цепочке:

`provider ingress -> raw identity -> catalog resolution -> parser -> persistence -> reconciliation -> report selection -> delivery/export`

Для каждого активного problem record должны быть:

- наблюдаемый symptom;
- product impact;
- affected path;
- ближайшая доказанная причина или `unknown_*`;
- root cause или `unknown`;
- evidence;
- next verification;
- closure condition.

Если root cause не доказан, агент не имеет права превращать предположение в факт.

## Active vs expected abstain

Не вся строка attention — ошибка.

`expected_abstain` используется, когда система правильно отказывается угадывать: например authoritative catalog помечает товар stopped. Такие случаи должны оставаться видимыми владельцу, но не должны искусственно увеличивать список parser bugs.

## Scope метрик

Любая метрика качества заказов обязана называться вместе со scope. Нельзя смешивать:

- текущий Telegram-report window;
- historical backlog;
- all DB rows;
- parser-health corpus;
- dry-run/replay sample.

Сравнивать можно только like-for-like scope.

## RAG/index contract

`scripts/build_ai_project_index.py` создаёт tracked `docs/generated/ai-project-index.json` как **metadata-only retrieval manifest**.

Index v2 содержит:

- `AI_CONTEXT.md` в root sources;
- `priority` для source/chunk;
- `authority` (`current_projection`, `causal_registry`, `routing_map`, `historical_context`, etc.);
- `source_manifest_hash` и `generated_for_manifest` для воспроизводимого поколения;
- source SHA, chunk SHA и точные `path/start_line/end_line`;
- сортировку authoritative/current chunks раньше history;
- **никаких `text`/`text_preview` в tracked default output**.

Это намеренная privacy/security граница: tracked generated-файл не должен дублировать содержимое исходников и повторно протаскивать secret-shaped/personal строки через другой файл.

Для локального embedding job полный текст можно получить явно:

```sh
python3 scripts/build_ai_project_index.py --include-text --output /tmp/otlichniy-ulov-ai-embedding-input.json
```

`--include-text` запрещён для tracked default output. Такой временный файл не коммитится и удаляется/обрабатывается локальным RAG pipeline по его policy.

Retrieval consumer сначала учитывает `priority`/`authority`/tags, затем загружает актуальный исходник по `path/start_line/end_line`. Перед изменением кода источник всегда перечитывается.

Generated index никогда не является бизнес source of truth.

## Автоматическая проверка control plane

`scripts/check_ai_state.py` валидирует:

- согласованность project id;
- SHA-формат source/runtime commits;
- арифметику current KPI;
- ссылки current state на существующие problem IDs и корректные statuses;
- обязательные causal/evidence/closure поля;
- system-map graph и symptom routes;
- базовые privacy-инварианты.

Эту проверку нужно запускать вместе с AI-agent contract gate.

## Task-specific docs

После causal routing открывай только относящиеся к слою документы:

- parser/catalog/orders → `05-parsing-rules.md`, `26-catalog-source-of-truth.md`, `28-stability-playbook.md`, `32-parser-health-pipeline.md`;
- reconciliation/exactly-once → `36-production-order-reconciliation.md`;
- reporting/collection → `34-collection-automation.md`;
- export → `07-excel-export.md`, `26-export-contract.md`;
- auth/security/deploy → `27-security-runbook.md`, `38-production-hardening-contract.md`.

## Privacy

Нельзя помещать в `docs/state/*` или tracked generated AI metadata raw customer text, names, phones, provider payloads, credentials, secrets или DB dumps.

## Главный анти-паттерн

Не начинать задачу с «прочитать весь репозиторий / весь decisions-log / всю историю». Сначала current state и causal registry должны сузить задачу до конкретного pipeline layer. История читается только когда она объясняет уже локализованную проблему.
