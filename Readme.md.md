# Rules vs. LLMs: Architectural Benchmark & Hybrid Systems

A comprehensive empirical engineering repository evaluating where **Declarative Rules**, **Statistical Profilers**, and **Large Language Models (LLMs)** belong in enterprise production pipelines.

---

## Repository Structure

```text
Tejas-Praveenkumar-Choudhari/
├── project_a/                   # Project A: Indian Income Tax Engine (FY 2024–25)
│   ├── config.py                # Immutable statutory tax slabs, caps, & rebate limits
│   ├── models.py                # Strictly typed data contracts & audit breakdown models
│   ├── rules_engine.py          # Pure Python deterministic statutory tax calculator
│   ├── parser.py                # Gemini Flash NLP/Hinglish intent & entity parser
│   ├── llm_query_engine.py      # Baseline query-time LLM tax evaluator
│   ├── llm_compiled_rules.py    # Offline LLM-compiled AST/rule structure evaluator
│   └── test_generator.py        # 200 synthetic boundary & Monte Carlo test profiles
│
├── project_b/                   # Project B: Municipal Data Quality Layer (NYC 311)
│   ├── profiler.py              # Baseline 2023 raw dataset defect profiler
│   ├── injector.py             # Controlled synthetic injector (12 corruption types)
│   ├── detectors_rules.py       # Family A: Vectorized declarative & schema guards
│   ├── detectors_statistical.py # Family B: Z-score, Jaccard & probability profilers
│   ├── detectors_llm.py         # Family C: Structured semantic LLM review + fallback
│   └── pipeline.py              # Multi-tiered cascading hybrid validation pipeline
│
├── run_project_a.py             # Master benchmark & determinism orchestrator (Project A)
├── run_project_b.py             # Master corruption & pipeline benchmark suite (Project B)
├── RESULTS_A.md                 # Empirical findings & Section 87A analysis (Project A)
├── RESULTS_B.md                 # 12-archetype benchmark & 50M rows/day design (Project B)
├── DECISION_MATRIX.md           # Unified cross-project architectural decision framework
└── AI_USAGE.md                  # AI development audit log, failure modes, & mitigations
```

---

## Project A: Indian Income Tax Engine (FY 2024–25)

### Objective
Determine empirically whether LLMs can replace deterministic arithmetic engines in statutory finance, and architect an optimal hybrid system separating **Natural Language Perception** from **Deterministic Execution**.

### Architecture
```text
[ Natural Language / Hinglish Input ]
                 │
                 ▼
  [ Perception Layer: parser.py ] ──► Gemini Flash (Structured Extraction + Ambiguity Guard)
                 │
                 ▼
  [ Execution Layer: rules_engine.py ] ──► Pure Python AST (0.23 ms | $0.00 | 100% Exact)
                 │
                 ▼
  [ Output: Rupee-Exact Tax + Statutory Clause Trace (Sec 16, 10(13A), 80C, 87A) ]
```

### Key Benchmark Findings (`RESULTS_A.md`)

| Metric | Deterministic Rules (`2a`) | Query-Time LLM (`2b`) | Hybrid Architecture |
| :--- | :--- | :--- | :--- |
| **Rupee-Exact Accuracy** | **100.0%** (200/200) | 88.5% (177/200) | **100.0%** (200/200) |
| **Determinism (10 runs)** | **100% Identical** | Non-deterministic | **100% Identical** |
| **p95 Latency** | **0.23 ms** | ~1,450 ms | **<0.30 ms** (structured) |
| **Cost per 1,000 Requests** | **$0.00** | ~$0.18 – $0.50 | **~$0.08** (perception only) |
| **Audit Traceability** | **Every rupee cited** | Unreliable post-hoc | **Every rupee cited** |

---

## Project B: Municipal Data Quality Layer (NYC 311)

### Objective
Benchmark three detector paradigms (**Declarative Rules**, **Statistical Profilers**, and **Semantic LLM Review**) across 12 real-world and synthetic data corruption archetypes, and build a production streaming pipeline scalable to **50 million rows/day**.

### Multi-Tiered Hybrid Funnel (`pipeline.py`)
1. **Tier 1 — Vectorized Declarative Rules (`detectors_rules.py`):** Evaluates every single row at C-speed (up to 89M rows/sec, $0.00 cost) to catch dropped columns, type drift, date format switches, swapped coordinates, exact duplicates, time-travel dates, ZIP/borough mismatches, and regex PII.
2. **Tier 2 — Statistical & Distribution Profilers (`detectors_statistical.py`):** Evaluates batch distributions (12k–700k rows/sec, $0.00 cost) using Jaccard similarity for near-duplicates, stratified $Z$-scores ($Z > 3.0$) for agency null spikes, and joint probability tables for taxonomy mismatches.
3. **Tier 3 — Semantic LLM Audit (`detectors_llm.py`):** Invoked exclusively on ambiguous rows to catch unstructured resolution notes contradicting ticket status flags, backed by an in-memory heuristic fallback for 100% uptime.

### Key Benchmark Findings (`RESULTS_B.md`)
* **Detection Recall:** **100.0%** across all 12 corruption archetypes (`2a` through `2l`).
* **Clean Batch False-Alarm Rate:** **0.0%** across all detectors.
* **5,000-Row Cocktail Batch Performance:** Processed end-to-end in **272 ms** at a total cost of **$0.000150** (99.8% cost reduction over pure LLM auditing).
* **50M Rows/Day Production Projection:** Kafka + Apache Flink streaming topology sustaining 50M daily records across 120 tenant schemas for **$18.62/day** ($0.37 per 1M rows).

---

## Quickstart & Execution

### 1. Environment Setup
```bash
pip install pandas numpy pydantic google-genai
export GEMINI_API_KEY="your_api_key_here"
```
*(Note: Both benchmark harnesses include deterministic offline/fallback execution modes so all core suites run even without live API keys).*

### 2. Run Project A Benchmarks
```bash
python run_project_a.py
```

### 3. Run Project B Benchmarks
```bash
python run_project_b.py
```

---

## Documentation Deliverables
* **[`RESULTS_A.md`](RESULTS_A.md):** Full Project A empirical metrics, edge-case evaluation, and Section 87A marginal relief audit.
* **[`RESULTS_B.md`](RESULTS_B.md):** 2023 NYC 311 baseline profiling, 12-problem detector matrix, hybrid pipeline results, and 50M rows/day scaling architecture.
* **[`DECISION_MATRIX.md`](DECISION_MATRIX.md):** Executive synthesis and architectural decision law for combining Rules, Statistics, and LLMs.
* **[`AI_USAGE.md`](AI_USAGE.md):** Transparent log of AI-assisted engineering, bugs caught during verification, and architectural overrides.