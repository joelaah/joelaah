# Joel Lalruatkima

Python backend & AI evaluation engineer focused on evaluation harnesses, RAG pipelines, and static analysis. Flagship proof point: **[PatchBench](https://github.com/joelaah/patchbench)** — a zero-LLM-judge harness where `search_replace` lifted strict `pass@1` from `0/75` to `62/75` (`82.7%`, `b=0`, McNemar `p <= 0.000004`, `+2.0%` tokens) across 275 live attempts.

## Flagship Systems

| Project | Stack | Local Command | Latest Green CI Run |
| :--- | :--- | :--- | :--- |
| **[PatchBench](https://github.com/joelaah/patchbench)** — deterministic LLM eval harness (`25` tasks, AST anti-cheat, `--network none` sandbox) | Python, pytest, Docker, AST | `pytest -q` | [CI `51559256968`](https://github.com/joelaah/patchbench/actions/runs/51559256968) (`58/58` pytest, `25/25` oracle, `2026-12-24`) |
| **[PatchGate](https://github.com/joelaah/compliance-checker)** (`compliance-checker` repo) — `24`-rule polyglot SAST (`6` AST, `18` regex) + bounded LangGraph remediation & `12` MCP tools | Python, Tree-sitter, LangGraph, MCP | `cortex-scan evals/fixtures` | [CI `52495924359`](https://github.com/joelaah/compliance-checker/actions/runs/52495924359) (`119` gate tests, `2026-12-29`) |
| **[PulseFit AI](https://github.com/joelaah/fitness-rag-api)** (`fitness-rag-api` backend + [`fitness_app`](https://github.com/joelaah/fitness_app) Flutter client) — two-stage RAG, pre-LLM math, idempotent payments & Supabase RLS | FastAPI, Qdrant, Cohere, Supabase, Flutter | `pytest -q` / `flutter test` | [API CI `52495951198`](https://github.com/joelaah/fitness-rag-api/actions/runs/52495951198) (`117/117`, `2026-12-29`) · [Client CI `52495977718`](https://github.com/joelaah/fitness_app/actions/runs/52495977718) (`678` Dart, `199 passed / 1 skipped` Py, `2026-12-29`) |
| **[Grace & Growth](https://github.com/joelaah/grace-and-growth)** ([live](https://joelaah.github.io/grace-and-growth/)) — offline-first scripture companion with `helloao.org` caching, Knuth daily curation & optional Supabase sync | Flutter, Supabase, Python | `flutter test` | [CI `52493505381`](https://github.com/joelaah/grace-and-growth/actions/runs/52493505381) (`353` tests, `2026-12-29`) |

## Open-Source Contributions

- **Merged (`2026-12-11`):** [AutomatosAI/automatos-ai#1901](https://github.com/AutomatosAI/automatos-ai/pull/1901) — Re-raise `HTTPException` in credential endpoints (`#1059`).
- **Open (awaiting maintainer review):** [ImranR98/Obtainium#3647](https://github.com/ImranR98/Obtainium/pull/3647) — Allow background update checks on working VPN-only networks (`#3645`; reviewed/approved by contributor `ibrahim-iqbal`).
- **Open (review required):** [supabase/evals#620](https://github.com/supabase/evals/pull/620) — Map Claude Code `Agent` tool calls to `agent_task`.

Credential: Application Developer – Web & Mobile (NSQF Level 5, Grade A), NASSCOM & NCVET · Portfolio: [joelaah.github.io](https://joelaah.github.io/) · Email: [joelapachuau64@gmail.com](mailto:joelapachuau64@gmail.com)
