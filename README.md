# Joel Lalruatkima

Python backend engineer focused on deterministic AI evaluation harnesses, static analysis, and reliable backend systems.

## Flagship Projects

- **[patchbench](https://github.com/joelaah/patchbench)** — Zero-LLM-judge evaluation harness with diff-aware AST anti-cheat and isolated Git worktree / Docker `--network none` `pytest` grading across 25 tasks. Switching raw unified diffs to `search_replace` lifted strict `pass@1` from `0/75 (0.0%)` to `62/75 (82.7%)` across 275 live attempts (`b=0`, McNemar `p <= 0.000004`, `+2.0%` tokens). Verify: `pip install -e ".[dev]" && pytest -q` (CI: `58/58` passing).
- **[compliance-checker](https://github.com/joelaah/compliance-checker)** — Polyglot static security scanner and bounded remediation engine evaluating `24` rules (`6` AST-backed across Python `ast` & Tree-sitter JS/TS, plus `18` regex-only) behind isolated worktrees, blast-radius caps, and HMAC approvals. Verify: `cortex-scan evals/fixtures` (CI: `117` tests passing in `patchgate-ci.yml`).
- **[fitness-rag-api](https://github.com/joelaah/fitness-rag-api)** / **[fitness_app](https://github.com/joelaah/fitness_app)** — FastAPI two-stage RAG backend (Qdrant HNSW top-25 + Cohere `rerank-v3.5` top-3 + `gemini-3.5-flash-lite`) with pre-LLM Python arithmetic ("The Honest Wall"), `AliasChoices` schema-drift testing, idempotent payment routes, and Supabase RLS (`11` tables, `39` policies). Verify: `pytest -q` (`112/112` RAG CI; `fitness_app` CI: `199 passed, 1 skipped` Python, `678/678` Dart).

## Open-Source Contributions
- **Merged:** [AutomatosAI/automatos-ai#1901](https://github.com/AutomatosAI/automatos-ai/pull/1901) — Re-raise `HTTPException` in credential endpoints.
- **Open (approved by maintainer):** [ImranR98/Obtainium#3647](https://github.com/ImranR98/Obtainium/pull/3647) — Allow background update checks on working VPN-only networks.
- **Open:** [supabase/evals#620](https://github.com/supabase/evals/pull/620) — Map Claude Code `Agent` tool calls to `agent_task`.
- **Open (draft):** [pola-rs/polars#31729](https://github.com/pola-rs/polars/pull/31729) — Avoid divide-by-zero panic in `DatetimeChunked::round` fast path.
- **Open (draft):** [clap-rs/clap#6599](https://github.com/clap-rs/clap/pull/6599) — Preserve derive spans with `quote_spanned!`.

Credential: Application Developer – Web & Mobile (NSQF Level 5, Grade A), NASSCOM & NCVET · Portfolio: [joelaah.github.io](https://joelaah.github.io/) · [joelapachuau64@gmail.com](mailto:joelapachuau64@gmail.com)
