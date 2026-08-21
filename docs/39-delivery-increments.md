---
title: Delivery Increments — готовый функционал и демонстрация
status: current
tags: [product, delivery, showcase, project/otlichniy-ulov]
updated: 2026-08-17
---

# Delivery Increments

`docs/33-task-completion-gate.md` отвечает: **техническая задача реально завершена?**

`docs/delivery-increments.json` отвечает отдельно: **какой пользовательский функционал уже можно понять, открыть, проверить и показать?**

Текущие runtime/business факты не дублируются здесь: они берутся из `docs/state/current.json`, а причинные blockers — из `docs/state/problem-registry.json`.

## Единица работы

Delivery Increment — один вертикальный пользовательский результат, а не весь проект, PR или deploy.

Для каждого increment отдельно фиксируются requirements, architecture, implementation, verification, release, showcase и feedback. Статус одного этапа нельзя автоматически переносить на другой.

## Showcase gate

`showcase_ready` нельзя выводить только из merged PR, CI, healthy containers, документации или одного screenshot.

Для UI/операционного функционала нужны:

- реальный entrypoint;
- безопасные demo-данные;
- короткий детерминированный сценарий;
- ожидаемый видимый результат;
- актуальная visual/runtime evidence;
- отсутствие известного release-blocking дефекта в границах сценария.

Абсолютное заявление «без багов» не используется. Допустимое утверждение ограничено проверенным сценарием и evidence.

## Client-safe projection

Этот репозиторий — external commissioned project. Центральная owner-система может читать только project-authored `docs/delivery-increments.json` как санитизированную проекцию.

Это **не** даёт центральной системе право:

- индексировать исходники клиента в общий RAG;
- читать runtime DB, заказы, клиентов или private business data;
- включать проект в коммерческий портфель владельца;
- менять runtime/production;
- считать sanitized projection бизнес-source-of-truth.

## Текущее состояние increments

### Контроль потерь заказов

Функциональность реализована и имеет production evidence, но formal showcase ещё требует актуального visual/demo capture.

### Каталог → распознавание → контроль → Telegram/Excel

Основной flow существует и Telegram delivery доказана на реальном наборе, но текущий production sample показывает `32/49` заказов с attention. Поэтому чистый client-ready showcase всего production flow пока блокируется `OU-P001-RECOGNITION-ATTENTION`.

Кроме того, current master уже содержит permanent fallback от пустого календарного каталога к последнему реальному непустому сбору, но source merge не считается production evidence до certified deploy.

## Правило обновления

Когда меняется реальный статус increment:

1. сначала обновить/проверить `docs/state/current.json` и problem registry;
2. затем обновить только stage/evidence соответствующего increment;
3. не переносить старые числовые snapshots как текущую истину;
4. не закрывать showcase по source-only evidence.
