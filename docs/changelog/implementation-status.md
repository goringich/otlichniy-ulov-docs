# Implementation Status

Статус: `current`

Последняя актуализация этой страницы: `2026-08-17`.

> Исторический подробный снимок от 2026-03-13 сохранён в Git history. Он больше не считается текущей картиной проекта и не должен использоваться для status/root-cause решений.

## Где теперь находится текущая правда

Для любого вопроса «что сейчас работает / что сломано / почему» читать в таком порядке:

1. [`../../AI_CONTEXT.md`](../../AI_CONTEXT.md) — компактная карта продукта и диагностический путь.
2. [`../state/current.json`](../state/current.json) — sanitized текущий runtime/business snapshot и последние доказанные факты.
3. [`../state/problem-registry.json`](../state/problem-registry.json) — активные проблемы, causal chain, evidence и условия закрытия.
4. [`../_index.md`](../_index.md) — карта подробной документации.
5. Код и точечные профильные contracts.

Эта страница больше **не дублирует** длинный список когда-то реализованных функций. Такой список быстро устаревает и создаёт для AI ложную вторую «current truth».

## Текущее состояние верхнего уровня

На последнем проверенном repository/runtime контуре:

- production/runtime инфраструктура прошла текущие trusted exact-head gates;
- Telegram same-day report умеет доставлять длинный полный список с пагинацией;
- пустой новый календарный сбор больше не должен давать ложный нулевой отчёт: regular report path имеет fallback на последний реально непустой сбор;
- source-of-truth каталога, exactly-once reconciliation, Memory v2/AI safety gates и production hardening имеют отдельные authoritative contracts в `docs/`;
- ближайшая продуктовая проблема — не transport/reporting, а качество recognition/accounting на последних реальных заказах;
- точная текущая выборка, числа и problem IDs находятся только в `docs/state/current.json` и `docs/state/problem-registry.json`.

## Как трактовать старые документы

- Дата внутри документа важнее слова `current`, если документ не входит в новую state surface.
- Старые parser counts, migration TODO, CI limitations и production blockers нельзя переносить в сегодняшний статус без повторной проверки.
- `known-issues.md`, `decisions-log.md`, старые audits, PR/issue comments и `codex-project-memory.md` — evidence/history sources, а не автоматическая текущая истина.
- Если старый документ противоречит свежему production evidence, сначала зафиксировать расхождение в problem registry, затем проверить фактический код/runtime.

## Доказательное завершение

Любое изменение считается завершённым только по `docs/33-task-completion-gate.md`:

- source change;
- relevant tests/build;
- deploy/runtime evidence, когда поведение production затронуто;
- фактический бизнес-результат, когда пользователь просил изменить реальную работу системы.

`PASS` одного слоя не переносится автоматически на остальные.
