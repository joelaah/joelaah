# Joel Lalruatkima

Python backend engineer focused on deterministic AI evaluation harnesses, static analysis, and reliable backend systems.

## Flagship Projects

- **[patchbench](https://github.com/joelaah/patchbench)** — Zero-LLM-judge Python evaluation harness separating async multi-provider patch generation from diff-aware AST anti-cheat checks and isolated Git worktree / Docker `--network none` `pytest` grading across 25 tasks. Over 275 live attempts, switching from raw unified diffs to exact `search_replace` blocks raised strict `pass@1` from `0/75 (0.0%)` to `62/75 (82.7%)` with zero regressions (exact McNemar `p <= 0.000004` per model, `+2.0%` tokens); `53/53` pytest passing in CI. Run: `patchbench verify-tasks && pytest`.
- **[compliance-checker](https://github.com/joelaah/compliance-checker)** — Polyglot static security scanner and bounded remediation engine (`cortex_rag` + `patchgate`). Uses Tree-sitter AST rules for JS/JSX/TS/TSX (5 rules), Python `ast` checks (5 rules), and regex rules across 24 total rules, backed by isolated git worktrees, blast-radius caps, and HMAC-gated approvals (`90` CI tests passing in `patchgate-ci.yml`, `27` cortex tests verified locally). Run: `cortex-scan evals/fixtures`.
- **[fitness-rag-api](https://github.com/joelaah/fitness-rag-api) / [fitness_app](https://github.com/joelaah/fitness_app)** — FastAPI two-stage RAG backend and Flutter client enforcing deterministic validation guardrails (pre-prompt Python arithmetic, Pydantic `AliasChoices` schema-drift fallback cascade, Postgres RLS across 11 tables / 39 policies, and dual-layer payment idempotency). Verified with `108/108` RAG pytest and `199 passed, 1 skipped` Python CI tests (`200/200` locally). Run: `pytest`.

## Open-Source Contributions

- [AutomatosAI/automatos-ai#1901](https://github.com/AutomatosAI/automatos-ai/pull/1901) *(merged)* — Re-raise `HTTPException` in credential endpoints.
- [supabase/evals#620](https://github.com/supabase/evals/pull/620) *(open)* — Map Claude Code `Agent` tool calls to `agent_task`.

Credential: Application Developer – Web & Mobile (NSQF Level 5, Grade A), NASSCOM & NCVET.
Contact: [joelapachuau64@gmail.com](mailto:joelapachuau64@gmail.com) · [joelaah.github.io](https://joelaah.github.io/)
