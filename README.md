# Hi there, I'm Joel Lalruatkima 👋

Full-Stack & AI Systems Engineer specializing in bounded AI remediation agents (LangGraph, MCP), production RAG pipelines (FastAPI, Qdrant, `pgvector`), polyglot static analysis (SAST/AST), deterministic LLM evaluation harnesses, cross-platform apps (Flutter), and client-side cryptography.

[![GitHub](https://img.shields.io/badge/GitHub-joelaah-181717?style=flat-square&logo=github)](https://github.com/joelaah)
[![Portfolio](https://img.shields.io/badge/Portfolio-joelaah.github.io-blue?style=flat-square)](https://joelaah.github.io/)
[![Email](https://img.shields.io/badge/Email-joelapachuau64%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:joelapachuau64@gmail.com)
[![Location](https://img.shields.io/badge/Location-Aizawl%2C%20India-green?style=flat-square)](https://maps.google.com)

---

## ⚡ Featured Flagship Projects

### 🧪 [PatchBench – Deterministic SWE-bench-Style LLM Evaluation Harness](https://github.com/joelaah/patchbench)
**[📊 Live Benchmark Results](https://github.com/joelaah/patchbench#live-benchmark-results-200-attempts-25-tasks)** | **[💻 Source Code](https://github.com/joelaah/patchbench)**

*Zero-LLM-judge Python evaluation harness decoupling async multi-provider patch generation from isolated `git apply`, diff-aware AST anti-cheat guards, and `pytest --junitxml` oracle grading across **25/25** verified tasks and **53/53** passing CI tests.*

- **5-Layer Decoupled Architecture & Two-Layer Oracle**: Combines 3 reproducible pure-stdlib Git repos (`mini_sec_api`, `mini_data_engine`, `mini_async_worker`), async Gemini/Groq/OpenRouter runners with RPM/TPM pacing and SHA-256 idempotency, `GitWorktreeSandbox` + hardened `--network none` `DockerSandbox`, and offline re-grading via immutable `predictions.jsonl` artifacts.
- **Diff-Aware AST Anti-Cheat & Zero-Leakage Scaffolds**: Blocks test-file tampering, syntax errors, and newly added `except: pass`, `sys.exit`, `pytest.skip`, or `eval`/`exec`; supports `zero_shot`, `exec_feedback` (public `PASS_TO_PASS` only), and v1.1 `search_replace` scaffolds synthesizing strict unified diffs.
- **Live Free-Tier Findings (200 Attempts) & Exact Stats**: Pure-stdlib Codex unbiased `pass@k`, seeded bootstrap 95% CI, and exact two-sided McNemar's test revealed unified-diff hunk-count errors drove most failures (`qwen/qwen3.8-27b`: `0%` strict vs. **`60.0%`** `--recount`; `gemini-3.5-flash-lite` `pass@3`: `8.0%` → **`72.0%`**; `4.0×` feedback compute yielded no significant lift, `p=0.7905`).

---

### 🛡️ [ComplianceShield & PatchGate – Polyglot SAST & Bounded LangGraph Remediation](https://joelaah.github.io/compliance-checker/)
**[🌐 Live React Showcase](https://joelaah.github.io/compliance-checker/)** | **[📖 Case Study](https://joelaah.github.io/project-compliance-checker.html)** | **[💻 Source Code](https://github.com/joelaah/compliance-checker)**

*Polyglot static security & compliance auditing paired with PatchGate—a cyclic 10-node LangGraph remediation engine converting findings into minimal, sandbox-verified patches behind a mandatory HMAC HITL gate.*

- **Polyglot SAST & 8-Node Corrective Policy RAG**: Evaluates 23 security/compliance rules across 14+ languages (`stage1_scanner.py`), 7 regulatory packs (SOC 2, HIPAA, GDPR, COPPA, DPDP, PCI-DSS, CCPA), a 195-nation matrix (`195/195` verified), and hybrid LanceDB + Supabase `pgvector` RRF (`k=60`).
- **PatchGate 10-Node Cyclic Remediation & Deterministic Wall**: Executes inside isolated git worktrees with cycle breakers, canonical path-jail, test-tampering protection, blast-radius caps (`<= 3` files / `<= 120` LOC), `ast.parse()`, secret denylist, and SAST re-scan.
- **Isolated Verification, 12 MCP Tools & HITL PR Gate**: Runs `pytest` in a `--network=none` sandbox, routes through a 4-tier LLM fallback cascade, exposes 12 typed MCP tools, and verifies **118/118** offline pytest tests + **1/1** Flutter dashboard test + React/Vite build.

---

### ⚡ [PulseFit AI – Fitness Marketplace, Two-Stage RAG & E2EE Chat](https://joelaah.github.io/fitness_app/)
**[🌐 Live Demo](https://joelaah.github.io/fitness_app/)** | **[📱 Flutter Client Repo](https://github.com/joelaah/fitness_app)** | **[⚡ FastAPI RAG Backend Repo](https://github.com/joelaah/fitness-rag-api)** | **[🛡️ Security & Testing Case Study](https://github.com/joelaah/fitness_app/blob/main/MARKETPLACE_SECURITY_AND_TESTING.md)**

*Two-stage grounded RAG fitness copilot, trainer marketplace, split payments, and E2EE chat verified across **677/677** Flutter/Dart tests, **108/108** RAG unit tests, and **200/203** Python integration tests.*

- **Two-Stage Grounded RAG & Pre-Prompt Python Math**: Decouples tonnage, 1RM, BMR/TDEE, and Shannon volume balance into pure Python (`fitness_math.py`) before Qdrant Cloud HNSW (`RETRIEVAL_TOP_K=25`), Cohere `rerank-v3.5` (`RERANK_TOP_N=3`), and `gemini-2.5-flash` synthesis.
- **Signal-Protocol E2EE Chat & Razorpay Split Payments**: Client-side X25519 ECDH + HKDF-SHA256 + AES-256-GCM encryption alongside dynamic fee calculation and dual-layer idempotency guards backed by Supabase PostgreSQL (11 tables, 39 RLS policies).
- **Concurrency Benchmark (Local Mock)**: Locust swarm test against `mock_supabase_server.py` recorded 676.17 req/s across 20,002 requests (`310ms` p95, `0.04%` failures).

---

### 🔍 [JOB SeArCh – Autonomous Semantic Job Hunter & Matcher](https://joelaah.github.io/Job-Searcher/)
**[🌐 Live Web Application](https://joelaah.github.io/Job-Searcher/)** | **[💻 Source Code](https://github.com/joelaah/Job-Searcher)**

*Privacy-first career discovery engine projecting candidate resumes and live postings into a 768-dimensional `pgvector` latent space, verified across **36/36** Flutter tests and **28/28** backend server tests.*

- **Semantic Matching & Dual-Stage AI**: Supabase `pgvector` HNSW cosine indexing (`match_jobs_for_user`), `fastembed` / Gemini embeddings, Groq / Gemini outreach pitch generation, and swipe-signal weighting.
- **SSRF-Protected ATS Scraping & RAM Vault**: Scrapling + Playwright adapters for Ashby, Greenhouse, and Lever with `is_safe_url` checks, SlowAPI rate limits, and a client-side in-memory `LocalCredential` vault.

---

### 📖 [Grace & Growth – Offline-First Scripture Companion & Daily Curation](https://joelaah.github.io/grace-and-growth/)
**[🌐 Live Web App](https://joelaah.github.io/grace-and-growth/)** | **[💻 Source Code](https://github.com/joelaah/grace-and-growth)**

*Zero-onboarding Flutter scripture reader and daily verse companion verified by **342/342** automated Flutter tests with 0 analyzer issues.*

- **Deterministic Daily Curation & Mood Discovery**: Anchored on `HomeStageScreen` and `StagePalette` light/dark theming, combining Knuth PRNG daily rotation (`DailySelectionEngine`), mood matching (`MoodMatchingEngine`), and `MysteryBoxEngine`.
- **Offline Chapter Reader, TTS & Optional Sync**: Caches full chapters from `bible.helloao.org`, integrates cross-platform TTS playback, runs an offline corpus tagging pipeline (`scripts/tag_whole_bible.py`), and supports optional Supabase cloud sync.

---

## 🛠️ Technical Arsenal

- **Languages:** Python 3.11/3.12 (AST, asyncio), Dart (Flutter), TypeScript / JavaScript (ES6+), SQL (PostgreSQL)
- **AI, RAG & Agents:** LangGraph (cyclic `StateGraph` + SQLite checkpointer), Model Context Protocol (MCP), Qdrant Cloud HNSW, Supabase `pgvector`, LanceDB, Cohere Rerank, FastEmbed, Gemini, Groq, OpenRouter
- **Backend & Cloud:** FastAPI, Pydantic v2, Uvicorn, Supabase (RLS, Triggers, RPC), Docker (`--network=none` sandboxing), GitHub Actions
- **Frontend & Mobile:** Flutter (Web WASM & Mobile, BLoC, Provider), React 19, Vite, Tailwind CSS
- **Security & Testing:** Pytest (`--junitxml`, `pass@k`/McNemar), Flutter Test, Stage 1 Regex/AST SAST, HMAC-SHA256 HITL Gating, X25519 + AES-256-GCM, Anti-SSRF Validation

---

## 📜 Certifications & Foundations

- **Application Developer – Web & Mobile (NSQF Level 5, Grade A)** | IT-ITeS SSC NASSCOM & NCVET (Govt. of India)
- **CS50 AI: Introduction to Artificial Intelligence with Python** | Harvard University / edX

---

*Open to remote Backend, Full-Stack, and AI Systems Engineering roles.*
