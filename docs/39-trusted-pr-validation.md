---
title: Trusted PR validation — automatic fast-to-terminal flow
type: runbook
status: current
tags: [ci, github-actions, validation, release]
updated: 2026-08-11
related:
  - "[[33-task-completion-gate]]"
  - "[[38-production-hardening-contract]]"
---

# Trusted PR validation

Нормальный PR lifecycle не требует ручного `gh workflow run` с копированием номера PR и SHA.

## Draft iteration

Каждый same-repository PR автоматически попадает в `Trusted fast PR gate`. Controller читает PR metadata через GitHub API, проверяет open state, base `master`, same-repository head и точный current head SHA до checkout.

После этого запускаются только затронутые fast lanes:

- backend — lint + backend tests;
- admin-service — lint + compile;
- admin-web — один Playwright container с одним `npm ci`, затем lint, production build, unit и E2E;
- contracts/docs/workflows — deterministic source contracts.

Новый commit отменяет предыдущую fast iteration через concurrency. Старый SHA не может автоматически перейти в terminal release validation.

## Ready-for-review transition

После перевода PR из draft в ready-for-review trusted fast gate запускается снова. Только после fast-green controller повторно читает live PR metadata и требует тот же exact head SHA.

Если head не изменился, controller сам dispatch'ит `trusted-self-hosted-pr-gate.yml` с `pr_number` и `expected_head_sha`. Этот full gate остаётся terminal repository certification и включает полный backend/admin/web regression, Playwright, Gitleaks, Docker, MySQL migration rollback и Orders SLO.

## Когда нужен ручной dispatch

Ручной `workflow_dispatch` сохранён для recovery/bootstrap и диагностики GitHub Actions control plane. Он не является штатным этапом разработки.

Если normal automatic flow требует постоянного ручного dispatch, это считается regression самого delivery control plane, а не обычной операторской процедурой.

## Safety boundary

`pull_request_target` используется только как trusted controller definition из base branch. PR source не исполняется до same-repository/base/exact-head проверки и после checkout запускается только в bounded containers без GitHub workflow token.

Repository validation по-прежнему не разрешает production deploy/restart, DB mutation, credential rotation, Telegram/MAX outbound или сетевые изменения. Такие действия требуют отдельного production gate и соответствующего evidence.
