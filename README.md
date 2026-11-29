# aikit-llm-runtime

Model runtime and serving: registry, response cache, prompt templates, streaming, token budgets and evaluation.

9 packages, one repository, one CI, one license. Every package keeps its own `src/` layout, its own tests and its own `pyproject.toml`, so any of them still installs and runs on its own. Importing them side by side is the first step: shared helpers and a common release come next.

Why one repo instead of 9: a dozen separate repositories of one module each gave no shared tests, no CI and no release. Side by side, the suite runs in one job and a change in one package can be tested against the rest.

## Packages

| Package | What it does | Python LOC | Tests |
|---|---|---:|---|
| [`context-window-optimizer`](packages/context-window-optimizer) | Context-window budget management for LLM apps: priority-ranked block selection, pinned blocks that always survive, heuristic compression for borderlin | 336 | pass |
| [`local-model-runtime`](packages/local-model-runtime) | A local LLM runtime with provider abstraction, circuit-breaker routing, and typed failure codes — run models on your own hardware without hard-wiring  | 368 | pass |
| [`ml-evaluation-kit`](packages/ml-evaluation-kit) | Regression and binary-classification metrics with typed errors, frozen reports, and model-vs-model comparison — the evaluation layer that doesn't sile | 309 | pass |
| [`model-registry-light`](packages/model-registry-light) | A lightweight ML model registry: versioned artifacts with params, tags, deprecation, and optional JSON persistence — the registry layer for local MLOp | 285 | pass |
| [`model-serving-wrapper`](packages/model-serving-wrapper) | A model serving wrapper: input validation, prediction caching, warmup, and A/B rollout — production serving concerns around any `predict()` function. | 324 | pass |
| [`offline-inference-cache`](packages/offline-inference-cache) | A local, dependency-free response cache for LLM inference: SHA-256 prompt keys, TTL expiry, LRU eviction, file-backed persistence — so identical promp | 300 | pass |
| [`prompt-template-engine`](packages/prompt-template-engine) | A strict prompt template engine for LLM apps: `{{variables}}`, `{% if %}` conditionals, `{% for %}` loops, per-variable validators, and a template lib | 318 | pass |
| [`streaming-response-handler`](packages/streaming-response-handler) | Streaming LLM response handling: typed chunk consumption, text/thinking/tool-call separation, per-chunk callbacks, first-token latency and throughput  | 293 | pass |
| [`token-budget-tracker`](packages/token-budget-tracker) | Token budget accounting for LLM apps: split a context window into category budgets (system / context / response), spend with hard exhaustion errors, r | 282 | pass |

## Run everything

```bash
make test
```

## Run one package

```bash
PYTHONPATH=packages/<name>/src python -m pytest -q packages/<name>/tests
```

## Layout

```
packages/<name>/
  pyproject.toml
  README.md
  src/<package>/
  tests/
```

Local suite at merge time: 9 of 9 packages passing on Python 3.15, Windows.

Every package is dependency-light on purpose: the standard library carries most of it, and `duckdb` is the only heavier one.

## License

MIT, see [LICENSE](LICENSE).
