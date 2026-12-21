# Joel Lalruatkima

Python backend engineer focused on deterministic AI evaluation harnesses, static analysis, and reliable backend systems.

## Flagship Projects

- **[patchbench](https://github.com/joelaah/patchbench)** — Zero-LLM-judge Python evaluation harness separating async patch generation from diff-aware AST anti-cheat checks and isolated Git worktree / Docker `--network none` `pytest` grading across 25 tasks. Across 275 live attempts, switching from raw unified diffs to exact `search_replace` blocks moved strict `pass@1` from `0/75 (0.0%)` to `62/75 (82.7%)` (McNemar exact `b=0`, `p <= 0.000004` per model, `+2.0%` tokens). CI: `53/53` pytest passing.
- **[compliance-checker](https://github.com/joelaah/compliance-checker)** — Polyglot static security scanner and bounded remediation engine (`cortex_rag` + `patchgate`). Evaluates `24` rules (`4` shared JS/TS + Python AST, `1` JS/TS-AST only, `1` Python-AST only, `18` regex-only) behind isolated git worktrees, blast-radius caps, and HMAC-gated approvals. CI: `90` gate tests passing in `patchgate-ci.yml`.
- **[fitness-rag-api](https://github.com/joelaah/fitness-rag-api)** — FastAPI two-stage RAG backend (Qdrant HNSW top-25 + Cohere `rerank-v3.5` top-3) with pre-LLM Python arithmetic, Pydantic `AliasChoices` schema-drift fallbacks, and idempotent payment routes. Local: `108/108` pytest passing.
- **[fitness_app](https://github.com/joelaah/fitness_app)** — Local-first Flutter client paired with `fitness-rag-api` and Supabase Postgres RLS (`11` tables, `39` policies, `11` triggers). CI: `199 passed, 1 skipped` Python tests (`200/200` locally).

## Open-Source Contributions

- **[AutomatosAI/automatos-ai#1901](https://github.com/AutomatosAI/automatos-ai/pull/1901)** (`merged`) — Re-raise `HTTPException` in credential endpoints.
- **[supabase/evals#620](https://github.com/supabase/evals/pull/620)** (`open`) — Map Claude Code `Agent` tool calls to `agent_task`.

Credential: Application Developer – Web & Mobile (NSQF Level 5, Grade A), NASSCOM & NCVET.
Portfolio: [joelaah.github.io](https://joelaah.github.io/) · Email: [joelapachuau64@gmail.com](mailto:joelapachuau64@gmail.com)
