# Joel Lalruatkima

Python Backend & AI Evaluation Engineer — deterministic LLM evaluation harnesses, Tree-sitter static analysis, and reliable FastAPI/Postgres systems.

## Flagship Systems

| Project | Stack | Shipped Scope & Verified Signal | CI Verify |
| :--- | :--- | :--- | :--- |
| **[patchbench](https://github.com/joelaah/patchbench)** | Python, pytest, Docker, AST | Zero-LLM-judge eval harness (25 tasks, isolated git worktree / `--network none` sandbox, AST anti-cheat). `search_replace` lifted strict `pass@1` from `0/75 (0.0%)` to `62/75 (82.7%)` across 275 live attempts vs. raw unified diffs (`71/75` parse/apply failures; `b=0`, McNemar `p <= 0.000004`, `+2.0%` tokens). | `pip install -e ".[dev]" && pytest -q` (`58/58` passing) |
| **[compliance-checker](https://github.com/joelaah/compliance-checker)** (`PatchGate` engine) | Python, Tree-sitter, LangGraph, MCP | Polyglot static security scanner (`24` rules: `6` AST-backed across Python `ast` & Tree-sitter JS/TS, `18` regex-only) + bounded remediation behind worktrees, blast-radius caps, HMAC approvals & `12` MCP tools. | `cortex-scan evals/fixtures` (`119` passing in `patchgate-ci.yml`) |
| **[fitness-rag-api](https://github.com/joelaah/fitness-rag-api)** / **[fitness_app](https://github.com/joelaah/fitness_app)** | FastAPI, Qdrant, Cohere, Supabase, Flutter | Two-stage RAG backend (Qdrant HNSW top-25 + Cohere `rerank-v3.5` top-3 + `gemini-3.5-flash-lite`), pre-LLM Python math, `AliasChoices` drift coercion, idempotent payments, and Supabase RLS (`11` tables, `39` policies, `11` triggers across schema + migrations). | `117/117` RAG CI · `fitness_app` CI: `199 passed, 1 skipped` Py, `678/678` Dart |
| **[grace-and-growth](https://github.com/joelaah/grace-and-growth)** ([live](https://joelaah.github.io/grace-and-growth/)) | Flutter, Supabase, Python | Offline-first scripture companion (`bible_glory`) with `helloao.org` caching, Knuth-hash daily curation, TTS, optional Supabase sync, and offline Python `gemini-2.5-flash` tagging ETL (`scripts/tag_whole_bible.py`). | `flutter analyze --no-fatal-infos && flutter test` (`351/351` passing) |

## Open-Source Contributions

- **Merged:** [AutomatosAI/automatos-ai#1901](https://github.com/AutomatosAI/automatos-ai/pull/1901) — Re-raise `HTTPException` in credential endpoints (`#1059`).
- **Open (approved):** [ImranR98/Obtainium#3647](https://github.com/ImranR98/Obtainium/pull/3647) — Allow background update checks on working VPN-only networks (`#3645`, approved by `ibrahim-iqbal`).
- **Open:** [supabase/evals#620](https://github.com/supabase/evals/pull/620) — Map Claude Code `Agent` tool calls to `agent_task`.

Credential: Application Developer – Web & Mobile (NSQF Level 5, Grade A), NASSCOM & NCVET · Portfolio: [joelaah.github.io](https://joelaah.github.io/) · Email: [joelapachuau64@gmail.com](mailto:joelapachuau64@gmail.com)
