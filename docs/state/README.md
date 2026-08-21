# AI current-state layer

`docs/state/` is the small, machine-readable control plane that AI agents must read before long docs, changelogs, issue archaeology, or broad code search.

It exists to answer four questions quickly:

1. What is the product North Star right now?
2. What is the latest verified production scope and metric?
3. Which problems are active, what is actually known about their cause, and what evidence would close them?
4. Which pipeline layer should be inspected first for a given symptom?

## Files

- `current.json` — latest sanitized project/runtime/business projection. Keep it compact and scoped.
- `problem-registry.json` — causal problem records. A symptom is not a root cause; unknown causes stay `unknown` until evidence proves otherwise.
- `system-map.json` — stable routing graph from provider ingress to report/export. It is not production state.

## Authority order

When sources disagree, use this order:

1. fresh sanitized production evidence tied to an exact runtime/scope;
2. `current.json` after it has been refreshed from that evidence;
3. `problem-registry.json` for causal status and closure criteria;
4. current code/tests/contract docs;
5. current GitHub issues and pull requests;
6. historical changelogs, old audits, old counts, screenshots and one-off experiments.

Historical data is useful for explaining how a problem evolved. It must not override a fresher live measurement.

## Scope discipline

Every numeric KPI must name its scope. For order quality, do not mix:

- the current client-facing Telegram report window;
- historical backlog;
- all database rows;
- parser-health samples;
- dry-run/replay samples.

A smaller scoped count is not automatically an improvement; compare only like-for-like scopes.

## Problem lifecycle

An active problem should contain:

- `symptom` — what is observed;
- `product_impact` when relevant;
- `affected_path` — candidate system layers;
- `direct_cause` — nearest proven cause or `unknown_*`;
- `root_cause` — proven root cause or `unknown`;
- `evidence` — source/test/synthetic/production evidence;
- `next_verification` — the smallest observation that can narrow or close it;
- `closure_condition` — user-visible or invariant-based success criterion.

Use `expected_abstain` for intentionally unresolved business states such as a stopped catalog item. Do not inflate parser-bug counts with correct fail-closed behavior.

A problem becomes `closed` only with `closure_evidence`. A merged PR alone is source evidence, not production closure.

## Freshness protocol

Before answering a broad status question or starting a large fix:

1. read `AI_CONTEXT.md`;
2. read `current.json`;
3. read `problem-registry.json`;
4. route the symptom through `system-map.json`;
5. compare `current.json.as_of` and its runtime/source SHAs with newer production evidence, issue #4 and relevant PRs;
6. refresh the state files first if newer evidence changes the answer.

Do not reconstruct current state from the large `decisions-log.md` unless the control-plane files explicitly send you there.

## Privacy

Only sanitized facts belong here. Never store raw customer text, names, phones, chat identifiers, provider payloads, tokens, credentials, database dumps or secrets in `docs/state/`.
