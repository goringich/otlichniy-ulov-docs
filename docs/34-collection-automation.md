---
title: Автосбор — расписание, напоминания, каталог и ежедневный отчёт
type: spec
status: current
tags: [catalog, orders, telegram, automation, schedule, reports]
updated: 2026-08-11
related:
  - "[[26-catalog-source-of-truth]]"
  - "[[28-stability-playbook]]"
  - "[[30-user-flows]]"
  - "[[changelog/codex-project-memory]]"
---

# Автосбор заказов

> [!important] Бизнес-инвариант
> Сборы идут недельными окнами с понедельника по воскресенье. Цикл может
> повторяться каждую неделю или раз в две недели. По умолчанию новый сбор
> открывается в понедельник в `09:15`, закрывается в воскресенье в `18:00`,
> часовой пояс — `Europe/Moscow`.

## Authoritative lifecycle

Время и состояние сбора сходятся одним backend-контуром. Admin API не имеет
права самостоятельно открывать `scheduled`-каталог при чтении страницы. Он
делегирует активацию/закрытие backend lifecycle-v2, включая preflight.

Для каждого настроенного рабочего чата scheduler поддерживает:

- максимум один `open` catalog;
- точный exclusive cutoff `closed_at`;
- текущий scheduled-slot, если рабочее окно наступило, но готового каталога ещё
  нет;
- следующий scheduled-slot в 7-дневном окне подготовки перед его стартом;
- durable `collection_schedule_state` с текущим/следующим окном и временем
  последнего reconcile.

Состояния lifecycle-v2 остаются каноническими:

`draft -> ready -> scheduled -> opening -> open -> closing -> closed -> finalizing -> finalized`

`preflight_failed` — fail-closed состояние. Legacy `catalogs.status` — только
compatibility projection.

## Что автоматизировано

1. В `Настройки → Каталог → Автосбор и отчёты` владелец задаёт:
   - ответственного в Telegram: связанный `@username` либо числовой Telegram ID;
   - один или несколько рабочих чатов;
   - периодичность: `1` или `2` недели;
   - опорную дату двухнедельной фазы;
   - день/время начала и окончания;
   - день и несколько времён напоминаний;
   - время ежедневного отчёта.
2. Если `collection_anchor_date` отсутствует или повреждён, runtime один раз
   фиксирует known-good фазу `2026-06-29`. Явная валидная настройка владельца
   всегда имеет приоритет и не перезаписывается.
3. Worker на startup и затем на обычной cadence выполняет schedule reconcile:
   - восстанавливает missing cutoff у старого `open` из правил расписания;
   - закрывает просроченные и лишние `open`;
   - восстанавливает пропущенное текущее окно после downtime;
   - материализует текущий due-slot сразу, если для текущего окна нет `open`;
   - материализует следующий scheduled-slot, когда до старта осталось не более
     7 дней;
   - пытается открыть due-slot только через catalog readiness/preflight.
4. В неделю перед следующим сбором worker отправляет ответственному несколько
   напоминаний. Пустой auto-created slot считается только placeholder и не
   глушит reminder. После появления реальных активных позиций дальнейшие
   reminder-слоты для этого каталога прекращаются.
5. Ответственный публикует полный текст ассортимента в соответствующем рабочем
   чате. Используется существующий подтверждённый admin-post ingress:
   произвольное клиентское сообщение каталог не меняет.
6. Обычная admin-публикация во время текущего `open` продолжает обновлять
   текущий каталог. В будущий slot публикация маршрутизируется только при
   explicit reminder checkpoint. Если после downtime due-slot уже наступил и
   `open` отсутствует, подтверждённый admin-post заполняет именно этот due-slot.
7. В момент `opened_at` lifecycle открывает только готовый каталог. Если
   preflight не прошёл, система предпочитает **0 открытых каталогов**, а не
   продолжение intake в устаревший ассортимент.
8. В момент `closed_at` intake прекращается независимо от parser debt.
9. Auto-slot, который так и не достиг состояния `open`, не считается
   завершённой раздачей и не попадает в finalizer: пустой итоговый workbook для
   никогда не открывавшегося placeholder запрещён.
10. Один раз в день ответственному отправляется отчёт по настроенным чатам.
    В него попадают только неархивированные и неотменённые заказы, чей
    `source_message_ts` (с fallback на `created_at`) лежит внутри точного окна
    `opened_at <= event_ts < closed_at`.

Получателя можно оставить пустым только когда в системе ровно один активный
владелец, связанный с Telegram: worker безопасно выберет его автоматически.
Ноль или несколько подходящих владельцев считаются явной ошибкой конфигурации,
а не поводом угадывать адресата.

## Source of truth и безопасность каталога

- Новый slot не наследует прошлый ассортимент автоматически.
- Operator-owned catalog post остаётся единственным источником товарной истины.
- Клиентский заказ, unresolved queue и похожее название из другого product
  class не создают и не переопределяют SKU.
- Для повторяющейся позиции SKU/подтверждённая память могут переиспользоваться
  только по существующим catalog-memory правилам.
- Если текущий due-slot пуст, UI должен показать `Нужен каталог`; это штатный
  fail-closed сигнал, а не причина открыть старый catalog.
- Закрытая историческая строка с тем же `opened_at` не считается живым slot и
  не может скрыть восстановление текущего окна.

## Расписание и ручная настройка

Значения по умолчанию:

| Параметр | Значение |
|---|---|
| Периодичность | каждые 2 недели |
| Начало | понедельник, `09:15` |
| Окончание | воскресенье, `18:00` |
| Preparation horizon | 7 дней до старта |
| Напоминания | пятница, `10:00`, `15:00`, `19:00` |
| Ежедневный отчёт | `20:00` |
| Часовой пояс | `Europe/Moscow` |
| Fallback anchor | `2026-06-29` |

Уже созданный `scheduled`-каталог можно вручную поправить в `CatalogsPage`:
его `opened_at/closed_at` остаются runtime-окном этого конкретного catalog.
Явный `collection_anchor_date` определяет фазу следующих циклов.

## Telegram-ограничение

> [!warning]
> Бот не может начать личный диалог только по произвольному `@username`.
> Ник должен принадлежать активному сотруднику, связанному с `tg_user_id` в
> админке. Пользователь также должен хотя бы один раз открыть бота в личных
> сообщениях. Числовой Telegram ID можно указать напрямую.

## Идемпотентность

- Отправленные reminder/report слоты фиксируются в
  `bot_settings.collection_automation_state`.
- Schedule convergence фиксируется отдельно в
  `bot_settings.collection_schedule_state`.
- Один worker tick не отправляет один и тот же reminder/report повторно.
- После каждого успешно отправленного reminder/report marker фиксируется
  отдельным commit до следующей внешней отправки.
- После простоя worker отправляет только последнее актуальное напоминание, а
  более ранние просроченные слоты помечает использованными.
- Повтор reconcile не создаёт новый живой slot с тем же окном.
- Повтор каталожного сообщения обновляет тот же scheduled/current catalog и не
  создаёт дубли товаров.

## Наблюдаемость в UI

`Каталоги` показывают отдельный read-only блок **Автосбор**. Он читает факты из
общей БД и не выполняет lifecycle mutation при открытии страницы.

Блок показывает:

- `Автосбор работает` только при свежем reconcile и соблюдённом инварианте
  `open_count <= 1` для каждого рабочего чата;
- `Нужен каталог`, если текущее окно наступило, но due-slot ещё не готов;
- stale heartbeat, misconfiguration или invariant failure как warning/error, а
  не ложный green;
- текущий `open`, реальные `scheduled` rows, item count, current/next window,
  anchor и возраст последнего reconcile.

Основная таблица CatalogsPage продолжает показывать те же реальные строки:
старые каталоги становятся `Закрыт`, готовый текущий — `Открыт`, future-slot в
7-дневном окне подготовки — `Запланирован`.

## Куда смотреть в коде

| Слой | Файл |
|---|---|
| Расчёт reminder/report | `backend/app/services/collection_automation.py` |
| Authoritative schedule reconciliation | `backend/app/services/collection_schedule_controller.py` |
| Фаза/anchor | `backend/app/services/collection_schedule_rules.py` |
| Маршрутизация admin-post в due/future slot | `backend/app/services/collection_schedule_routing.py` |
| Worker wiring | `backend/app/worker/__init__.py`, `backend/app/worker/loop.py` |
| Приём admin-post | `backend/app/worker/catalog_heal.py` |
| Активация/закрытие lifecycle | `backend/app/catalog_lifecycle.py` |
| Finalizer guard | `backend/app/services/collection_finalizer_guard.py` |
| Admin API lifecycle compatibility | `admin_service/app/catalog_lifecycle.py` |
| Read-only UI evidence API | `admin_service/app/api/routers/collection_schedule.py` |
| Настройки API | `admin_service/app/api/routers/settings.py` |
| UI evidence | `admin-web/src/pages/catalogs/AutosborStatusCard.tsx` |
