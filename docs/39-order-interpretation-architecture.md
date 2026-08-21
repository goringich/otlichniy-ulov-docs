# Order Interpretation Architecture

This document is the canonical architectural map for the order-recognition path. It complements the business rules in `docs/05-parsing-rules.md`, catalog authority in `docs/26-catalog-source-of-truth.md`, parser health in `docs/32-parser-health-pipeline.md`, and reconciliation in `docs/36-production-order-reconciliation.md`.

The implementation is **not** a single parser. It is a staged interpretation system with immutable ingress, catalog-scoped resolution, explicit abstention, structured diagnostics, operator resolution, and preservation-gated replay.

## 1. North Star

Every real order-like message from every configured production provider must be accounted for exactly once, interpreted only against the authoritative catalog that applied to that source message, preserved with immutable source evidence, and included exactly once in the correct final report.

A parser improvement is useful only if it improves this business path without increasing silent wrong SKU, quantity, unit, pack conversion, duplication, or source loss.

## 2. Current providers and transport boundary

Current order ingress is provider-based, primarily Telegram and MAX. Provider adapters normalize transport identity before business interpretation.

Email is **not** a current first-class order-ingress provider in this architecture. Do not infer an IMAP/email parser path from reporting or notification code. If email order ingestion is added later, it must implement the same immutable provider-event contract, idempotency rules, and typed interpretation entrypoint instead of bypassing them.

High-level path:

```text
Telegram / MAX
  -> provider adapter / poller / webhook
  -> immutable provider identity and payload snapshot
  -> ingress acceptance / deduplication
  -> catalog routing
  -> typed order interpretation
  -> orders + order_lines
  -> parser diagnostics
  -> reconciliation / operator resolution / targeted replay
  -> collection/report selection
  -> Telegram report / Excel export
```

## 3. Immutable ingress and exactly-once identity

The first invariant is source fidelity, not parsing quality.

Relevant persistence:

- `TgUpdate` stores provider event identity, payload hash/payload JSON, processing status and retries.
- `MessageSnapshot` preserves source-message evidence for audit/replay paths.
- `Order.raw_text` preserves the order source text after order creation.
- `Order.source_event_key` and provider identities prevent duplicate business orders for the same source event.

Transport deduplication is not semantic matching. Two similar customer messages are not duplicates merely because their text is similar. Exactly-once identity must be grounded in provider/source identity.

Never mutate raw source text to make a later parse look correct.

## 4. Catalog binding precedes product truth

Catalog/operator-owned state is the only product source of truth.

Before product resolution, the source message is bound to the catalog/window that applies to its chat/provider context. The parser must not search another catalog merely because another catalog contains a stronger lexical match.

The catalog contract includes:

- SKU/title/aliases;
- unit semantics;
- pack semantics when explicitly known;
- active/stopped lifecycle state;
- historical catalog/window provenance.

Orders may contribute review evidence or safe alias-memory signals, but they may not manufacture a new SKU, pack size, unit, or product-class truth.

## 5. Typed interpretation stages

The common production entrypoint is:

`backend/app/order_processing.py::run_order_pipeline_with_db`

Do not create a second production parser beside it. Worker, import, replay, and reparse paths should converge on this typed entrypoint or a deliberately shared lower-level contract.

The logical stages are:

### 5.1 Normalization

Owner: `backend/app/domain/order_domain.py` plus low-level helpers in `backend/app/parser/text_parser.py`.

Purpose:

- normalize whitespace and harmless textual variants;
- preserve the original source text separately;
- expose whether normalization changed the working text.

Output evidence is represented by `ParserStageResult`.

### 5.2 Intent classification

Purpose: distinguish order-like messages from non-orders without forcing every source message into an `Order`.

The result carries an explicit intent and confidence. A weak/non-order intent is a classification outcome, not a reason to invent product lines.

### 5.3 Metadata extraction

Purpose: extract only source-supported order metadata such as customer/pickup fields and then canonicalize them through DB-owned business state.

Missing metadata remains an explicit required action. It must not be filled with guessed values.

### 5.4 Product segmentation

Purpose: split an order-like message into candidate product lines while preserving source offsets.

Segmentation errors are distinct from catalog-resolution errors. A later product mismatch must not be diagnosed as extraction failure until the segment itself is proven wrong.

### 5.5 Quantity and explicit unit extraction

Low-level owner: `backend/app/parser/text_parser.py`.

Purpose: record what the customer literally expressed: raw quantity, parsed value, and explicit unit when present.

This stage must not decide the product merely to make a quantity conversion possible.

### 5.6 Catalog candidate generation and deterministic resolution

Owner: `backend/app/repo/catalog_repo.py` and domain matching helpers.

Purpose:

1. generate candidates only from the bound authoritative catalog;
2. rank exact title/alias/phrase/token evidence;
3. calculate score and margin;
4. detect unit, product-class, form, lifecycle, and alias conflicts;
5. abstain when evidence is insufficient or contradictory.

The output is `CatalogMatchResult`, not merely a selected SKU. Candidate list, score, margin, strategy, conflicts, abstention reason, reason code and decision source are all part of the decision.

### 5.7 Semantic/AI fallback

Owner: `backend/app/ai/parser_fallback.py` plus the catalog resolver.

AI is a constrained fallback/reranker, not the source of business truth.

Current safety contract:

- retrieval is catalog-scoped;
- deterministic conflicts cannot be silently overridden;
- a nearest embedding is not evidence that an absent SKU exists;
- automatic AI promotion is gated by evaluation/rollout policy;
- constrained LLM fallback is not a universal parser replacement;
- provider/catalog/unit invariants remain deterministic after AI proposes evidence.

The preferred architecture is therefore:

```text
deterministic fast path
  -> if unresolved but eligible: semantic retrieval/rerank
  -> if still unresolved and explicitly enabled: constrained fallback
  -> deterministic validator / abstention gate
```

Do not send every order to a large generative model and persist its answer directly.

### 5.8 Quantity/unit semantic normalization

Product resolution and quantity interpretation are separate decisions even when implemented in one typed call path.

Pack or weight/discrete conversion is allowed only when authoritative catalog semantics justify it. An incorrect SKU must not cascade into a confident quantity conversion.

Strong explicit unit conflict is fail-closed: retain the product evidence for diagnosis, but do not substitute a different weaker SKU merely because its unit happens to match.

### 5.9 Order validation and status mapping

The final status is derived from the complete typed result.

Typical outcomes:

- fully resolved order;
- partial order requiring review;
- needs-admin/review outcome;
- rejected/non-order classification;
- stopped/unavailable product as an expected fail-closed business state.

The validator records unresolved reason codes and required operator actions instead of hiding uncertainty.

## 6. Provenance and diagnostics

`ParserRun` is the immutable order/message-level diagnostic envelope.

It records:

- parser version;
- catalog ID and catalog content version;
- provider;
- salted message hash;
- optional model version;
- intent and strength;
- final status;
- stage trace;
- unresolved reasons;
- latency;
- top-level decision source.

`ParserLineDecision` is the line-level provenance record. It carries source offsets, quantity evidence, selected catalog item, reason code, strategy, score, margin, conflict flags, top candidates, AI shadow evidence, resolution state, and manual lock state.

### Stage-trace contract

`backend/app/domain/interpretation_trace.py` defines `order-interpretation-v1`.

The trace persists, without customer text:

- architecture/parser version;
- ingress acceptance;
- per-parser-stage reason + confidence + allow-listed details;
- catalog binding + catalog version;
- aggregate catalog-resolution completeness;
- deterministic versus semantic usage count;
- conflict count;
- final validation/review state.

Raw text remains in the source/order storage where it belongs. Diagnostic stage metadata must not duplicate PII/customer payloads.

This makes the failure layer observable without reconstructing it from the current implementation after the fact.

## 7. Operator resolution is supervised evidence

Admin corrections are not merely manual cleanup. They are durable supervision.

Relevant records include:

- `ParserResolutionEvent`;
- `ParserOperatorExample`;
- `manual_lock` on line decisions;
- catalog-memory/alias evidence subject to catalog safety policy.

An operator-confirmed correction may inform future matching and evaluation, but a later automatic reparse must not silently overwrite manually protected business truth.

## 8. Replay and reparse

Raw/source-preserving architecture allows deterministic replay against a newer parser or catalog interpretation layer.

Replay is not permission to mutate production broadly.

Required sequence for a risky parser change:

1. reproduce the source problem;
2. add/identify regression evidence;
3. run targeted or broad dry-run on the same measured scope;
4. compare preservation metrics and business output;
5. apply only when the preservation gate passes;
6. remeasure the same scope after application.

The existing reparse path is fail-closed. It must block application when it loses matched quantity, drops source lines, changes matched SKU without justified evidence, changes segmentation unexpectedly, violates raw-source invariants, or otherwise regresses preservation.

A global backlog is therefore not a license for a global reparse.

## 9. Historical debt versus current parser quality

A visible backlog mixes multiple parser/catalog eras. Diagnose it by provenance before deciding what to change.

For every problem cluster ask, in this order:

1. which parser version produced it;
2. which catalog/version was bound;
3. whether the raw/provider identity is intact;
4. whether the failure is segmentation, quantity extraction, catalog coverage, catalog conflict, lifecycle state, unit semantics, reconciliation, or stale historical debt;
5. whether a current dry-run improves the exact same source without collateral regression.

Do not report total historical `unknown_item`/`bad_qty` counts as the error rate of the current parser.

Dynamic counts and current P0 blockers belong in `docs/state/current.json`, `docs/state/problem-registry.json`, and fresher sanitized production evidence such as issue #4. This document intentionally contains no copied live baseline.

## 10. Root-cause routing

Use the earliest failing layer:

| Symptom | First layer to verify | Do not patch first |
| --- | --- | --- |
| missing real message | provider ingress / configured-chat coverage | parser regex |
| duplicate order | provider identity / order upsert / reconciliation | semantic similarity |
| wrong product | bound catalog + candidate evidence + conflicts | quantity conversion |
| right product, wrong qty | explicit qty/unit extraction + pack semantics | catalog aliases |
| `no_candidates` | catalog coverage/window before fuzzy matching | lower global threshold |
| `catalog_conflict` | candidate provenance and catalog truth | force top candidate |
| stopped item | lifecycle truth | parser suppression |
| historical unresolved row | parser/catalog provenance + dry-run preservation | global apply |
| report misses a correct order | collection/report selection | parser |

## 11. Parallel parser work boundary

Parser/catalog quality work may continue independently while architecture/provenance evolves.

To avoid collisions:

- do not fork `typed-v3` into a second parser;
- keep deterministic extraction/matching fixes in their existing modules;
- keep catalog truth/lifecycle fixes in catalog-owned modules;
- keep AI changes behind the existing evaluation/rollout gates;
- keep architecture telemetry additive and backward-compatible;
- rebase architecture work on the latest parser branch before integration if both touch the same file;
- never resolve merge conflicts by discarding newer P0 catalog/parser behavior.

## 12. Where to read code

Start here instead of repository-wide search:

- Common typed entrypoint: `backend/app/order_processing.py`
- Typed decision models: `backend/app/domain/types.py`
- Domain parse/evaluation: `backend/app/domain/order_domain.py`
- Low-level text extraction: `backend/app/parser/text_parser.py`
- Catalog resolver: `backend/app/repo/catalog_repo.py`
- AI fallback/reranker: `backend/app/ai/parser_fallback.py`
- Diagnostic persistence: `backend/app/repo/parser_diagnostics_repo.py`
- Stage provenance: `backend/app/domain/interpretation_trace.py`
- ORM/event model: `backend/app/models.py`
- Worker ingestion/handling: `backend/app/worker/`
- Replay/reparse: search `ParserReparseJob`, targeted reparse, and replay tooling/tests
- Parser health: `backend/app/parser_health_report.py`
- Business rules: `docs/05-parsing-rules.md`
- Catalog truth: `docs/26-catalog-source-of-truth.md`
- Parser health/AI gates: `docs/32-parser-health-pipeline.md`
- Reconciliation: `docs/36-production-order-reconciliation.md`

## 13. Architectural decision

The system should continue evolving as a hybrid **Order Interpretation Engine**, not as a larger regex file and not as an unconstrained LLM parser.

The stable contract is:

```text
immutable source
  -> exactly-once ingress
  -> authoritative catalog binding
  -> typed extraction
  -> deterministic catalog resolution
  -> constrained AI fallback when eligible
  -> unit/pack semantics
  -> validator + explicit abstention
  -> immutable provenance
  -> operator supervision
  -> preservation-gated replay
  -> reconciled order
  -> exact report selection/delivery
```

Improvements are accepted when they make this complete business path more correct and measurable without weakening its fail-closed invariants.
