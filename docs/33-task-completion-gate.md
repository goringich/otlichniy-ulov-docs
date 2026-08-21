---
title: Task completion gate — proof before “done”
type: runbook
status: current
tags: [quality, verification, operations, ai-agents, delivery]
updated: 2026-08-18
related:
  - "[[09-testing-strategy]]"
  - "[[28-stability-playbook]]"
  - "[[29-ai-knowledge-base]]"
  - "[[10-ops-runbook]]"
---

# Task completion gate

> [!important] Definition of done
> Работа считается завершённой не после изменения файла и не после локального
> теста, а после получения прямого доказательства каждого слоя, который
> относится к запросу пользователя.

## 1. Единственные terminal states

| State | Когда разрешён | Что писать пользователю |
|---|---|---|
| `COMPLETE` | Есть подтверждение всех применимых строк из таблицы ниже. | Кратко: результат, команды/наблюдения и доказанный business outcome. |
| `BLOCKED` | Нужный слой невозможно выполнить после безопасных in-scope попыток. | Точный недостающий доступ или факт, уже сделанные проверки и один узкий запрос, который разблокирует продолжение. |

Нет третьего «почти готово». Слова «готово после рестарта», «можно задеплоить»
и список неисполненных команд означают `BLOCKED`, а не `COMPLETE`.

## 2. Матрица доказательств

| Слой | Когда применим | Минимальное доказательство |
|---|---|---|
| Scope и изменение | Всегда, если менялся код/конфигурация/документ | Проверен конкретный путь и diff решает исходную причину, а не симптом. |
| Автотесты | Любое изменение поведения или кода | Узкие regression tests с реальной формой входа; для risky areas — обязательный preflight из [[09-testing-strategy]]. |
| Build / syntax | Изменён исполняемый subsystem | Соответствующий typecheck, lint, compile или build завершился успешно. |
| Deploy / migration / restart | Изменение должно работать в запущенном runtime | Фактически выполненный deploy/restart/migration на нужном окружении, без незафиксированной ошибки. |
| Live technical health | Есть runtime/API/UI/worker | Актуальный health/readiness/log/response после deploy, а не старый снимок. |
| Live business outcome | Пользователь просил изменить данные или поведение | Проверен именно эффект: например, catalog закрыт в реальной БД/API, сообщение обработано, экспорт создан или UI показывает новое состояние. |

Не подменяй строку таблицы другой: unit test не заменяет deploy; `200 /health`
не доказывает закрытие каталога; успешный restart не доказывает, что нужная
запись исправилась.

## 3. Последовательность работы

1. Сначала назвать применимые строки матрицы. Для чисто документационной задачи
   не нужны Docker/API checks; для parser/catalog/order/data-задачи обычно
   нужны все строки до live business outcome.
2. Выполнить изменение и самый узкий regression test. Исправить новую ошибку,
   а не обходить её `skip`, ослаблением expectation или чужим workaround.
3. Выполнить обязательные build/preflight checks и проверить startup, volume,
   env/subprocess paths, если они участвуют в runtime.
4. Если задача требует живого результата — применить изменение в нужном
   окружении, затем проверить health и точный business effect.
5. Если шаг заблокирован, сначала проверить безопасные доступные способы
   продолжить. Если их нет, завершить только состоянием `BLOCKED` с
   воспроизводимым доказательством блокера и минимальным запросом доступа.

## 4. Особое правило для parser / catalog / orders

Для изменения парсера или lifecycle каталога локальная suite подтверждает
только код. `COMPLETE` требует также:

- запущенный worker/admin API с новым образом;
- подтверждение, что применена нужная migration (если есть);
- проверку через фактический DB/API state именно затронутого catalog/order;
- проверку, что intake/worker сделал нужное действие, а не только вернул
  здоровый HTTP endpoint.

Пример: «закрыть каталог, который должен был закрыться 13-го» завершён только
после того, как выбранный catalog имеет закрытый intake (`closed_at`/status) в
живом источнике и новые заказы не принимаются. Новый тест и код без доступа к
этому состоянию — `BLOCKED`.

Для компактного доказательства после read-only DB/API query можно использовать
`backend/scripts/verify_catalog_lifecycle.py`. Скрипт принимает только
`catalog_id`, `status` и опциональный `closed_at`, не читает config/DB и не заменяет сам
live query. Отсутствующий `closed_at` даёт явный failed proof, а некорректная
дата отклоняется с понятной ошибкой — ни один из этих случаев не может быть
засчитан как закрытие.

## 5. Формат финального сообщения

```text
Completion state: COMPLETE | BLOCKED

Verified:
- <evidence tied to an applicable layer>

Remaining / blocker:
- <nothing, or exact missing capability and next action>
```

Не объявляй весь проект «проверенным», если проверялась только изменённая
подсистема. «Все проверки» означает все проверки, применимые к исходному
запросу, а не бесконечный запуск несвязанных suites.

## 6. Защита контракта

Запусти `make check-agent-contract` после изменения этого runbook, `AGENTS.md`,
`CLAUDE.md`, Copilot instructions или runner-а проверок. Скрипт проверяет, что
все agent entry points по-прежнему ссылаются на этот gate; он не заменяет
фактические тесты, deploy или live verification.

## 7. Anti-stall / continuation protocol

Ошибка промежуточного шага не является разрешением остановить исходную задачу.
После каждого failure агент обязан сразу определить один из трёх классов и
продолжить работу по соответствующему пути:

1. **Product defect** — исправить root cause в обычном source/test diff и снова
   пройти применимые gates. Не заменять продуктовый фикс self-modifying CI,
   который только обещает когда-нибудь создать настоящий diff.
2. **Verification/CI infrastructure** — зафиксировать конкретное доказательство
   инфраструктурного сбоя, сохранить safety boundary и использовать следующий
   доступный trusted verification path. Не переписывать продукт ради красного
   job, который не дошёл до тестируемого кода.
3. **User-only external action** — сначала выполнить все независимые действия,
   которые доступны агенту. Затем дать пользователю одну минимальную,
   copy-paste-ready команду или один точный ввод. Не выдавать общий список
   действий вместо установленного блокера.

Пока исходная acceptance matrix не закрыта, агент не должен завершать работу
на состояниях `analysis complete`, `PR opened`, `CI started`, `merged`,
`deploy requested` или `manual step documented`.

### Continuation checkpoint

Если выполнение нельзя довести до `COMPLETE` в текущем execution window, перед
финальным `BLOCKED` обязательно сохранить в repository-visible state или в
авторитетном issue checkpoint, достаточный для продолжения без нового аудита:

- исходный user-visible outcome / North Star;
- точный current source/head SHA и deployed SHA, если применимо;
- последний доказанный успешный слой;
- точный failing layer и классификация failure;
- run/job/evidence identifiers;
- `next_action` — первое исполняемое действие после возобновления;
- `blocked_by` — только реальный внешний блокер, либо `null`;
- незакрытые acceptance dimensions;
- safety constraints, которые нельзя ослаблять ради прохождения gate.

Следующий агент начинает с этого `next_action` и свежей проверки указанного
блокера. Повторный repository-wide audit допустим только если checkpoint
отсутствует, противоречит свежим evidence или сам явно помечен stale.

### Workflow authorship boundary

GitHub Actions предназначен для проверки, сборки, promotion/deploy и
операционных probes. Основной product fix должен существовать как обычный
source/test diff **до** quality gate. Временный author/bootstrap workflow
разрешён только как аварийный переходный механизм и обязан исчезнуть из
финального product diff. Нельзя считать такой workflow самим исправлением.
