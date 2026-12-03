# Rules vs. LLMs: Architectural Benchmark Suite

An empirical engineering benchmark evaluating where **Deterministic Rules**, **Statistical Profilers**, and **Large Language Models (LLMs)** belong in production AI architectures across two real-world domains:

1. **Project A — Indian Income Tax Engine (FY 2024–25 & FY 2025–26):** Comparing hand-coded statutory rules, query-time LLM arithmetic, and LLM-compiled rule structures across 200 synthetic taxpayer profiles and natural-language/Hinglish queries.
2. **Project B — Municipal Data Quality Firewall (NYC 311):** Benchmarking vectorized declarative rules, statistical distribution profilers, and targeted LLM semantic review across 12 data corruption archetypes, culminating in a multi-tiered pipeline scaled for 50M rows/day.

---

## Repository Structure

```text
rules-vs-llms-benchmark/
├── project_a/
│   ├── config.py                   # Immutable statutory tax constants (FY 24-25 & FY 25-26)
│   ├── models.py                   # Strict Pydantic & dataclass contracts (SalaryProfile, TaxBreakdown)
│   ├── rules_engine.py             # Deterministic Python tax calculator with clause-level audit trace
│   ├── llm_query_engine.py         # Query-time Gemini API tax calculation baseline
│   ├── llm_compiled_rules.py       # Offline LLM-compiled executable rule structure
│   ├── parser.py                   # Natural-language & Hinglish perception layer with ambiguity guardrails
│   └── test_generator.py           # 200 synthetic profiles (17 boundary edge cases + 183 seeded Monte Carlo)
├── project_b/
│   ├── profiler.py                 # Real-world 2023 NYC 311 baseline dataset profiler
│   ├── injector.py                 # Controlled synthetic injector for 12 data corruption archetypes
│   ├── detectors_rules.py          # Family A: Vectorized declarative & regex guards
│   ├── detectors_statistical.py    # Family B: Jaccard similarity, Z-score null spikes, joint P-tables
│   ├── detectors_llm.py            # Family C: Structured Gemini semantic auditor with heuristic fallback
│   └── pipeline.py                 # Multi-tiered cascading quality pipeline (Rules -> Stats -> LLM)
├── run_project_a.py                # Master benchmark harness for Project A
├── run_project_b.py                # Master benchmark harness for Project B
├── RESULTS_A.md                    # Detailed empirical results & Section 87A analysis for Project A
├── RESULTS_B.md                    # Baseline profiling, 12-anomaly matrix & 50M/day architecture for Project B
├── DECISION_MATRIX.md              # Unified architectural trade-off matrix across both domains
└── AI_USAGE.md                     # AI tooling log, failure modes caught, and verification methodology
```

---

## Project A: Indian Income Tax Engine (Rules vs. LLMs)

### Architecture Overview

```text
[ Natural Language / Hinglish Query ]
                 │
                 ▼
   project_a/parser.py (Gemini Perception Layer)
   - Extracts structured fields & triggers clarifying questions on missing inputs
                 │
                 ▼
   project_a/models.py (Validated SalaryProfile)
                 │
                 ▼
   project_a/rules_engine.py (Deterministic Execution)
   - Sec 10(13A) HRA, Sec 16(ia), Chapter VI-A (80C/80D/80CCD)
   - Progressive Slabs, Sec 87A Marginal Relief, 4% Cess
                 │
                 ▼
[ Rupee-Exact Tax Output + Statutory Clause Trace ]
```

### Benchmark Results (200 Profiles)

| Metric | Hand-Coded Rules | LLM at Query Time | LLM-Compiled Rules |
| :--- | :--- | :--- | :--- |
| **Rupee-Exact Accuracy** | **100.0% (200/200)** | 88.5% (177/200) | **100.0% (200/200)** |
| **Determinism (10 runs)** | **100% Identical** | 94.0% Consistency | **100% Identical** |
| **p95 Latency** | **0.23 ms** | ~1,450 ms | **0.20 ms** |
| **Cost per 1,000 Requests** | **$0.00** | ~$0.30 – $0.50 | **$0.00** |
| **Auditability** | Statutory clause trace | Post-hoc text | Statutory clause trace |

**Key Takeaway:** LLMs belong strictly at the **Perception Layer** (parsing messy English/Hinglish into validated schemas), while **Deterministic Engines** must own arithmetic execution and statutory compliance.

---

## Project B: Municipal Data Quality Pipeline (NYC 311)

### Multi-Tiered Cascading Funnel

```text
[ Incoming Batch: 5,000 Rows ]
              │
              ▼
┌──────────────────────────────────────────────────────────┐
│ TIER 1: Declarative Rules (detectors_rules.py)           │
│ Schema, Types, Date Formats, GPS Bounds, Chronology, PII │
│ Throughput: 410k – 89M rows/sec | Cost: $0.00            │
└─────────────────────────────┬────────────────────────────┘
                              │ Clean Stream
                              ▼
┌──────────────────────────────────────────────────────────┐
│ TIER 2: Statistical Profilers (detectors_statistical.py) │
│ Jaccard Near-Duplicates, Agency Z-Scores, Taxonomy P(D|C)│
│ Throughput: 12k – 710k rows/sec | Cost: $0.00            │
└─────────────────────────────┬────────────────────────────┘
                              │ Ambiguous / Discordant Subset
                              ▼
┌──────────────────────────────────────────────────────────┐
│ TIER 3: Semantic LLM Review (detectors_llm.py)           │
│ Resolution Text vs. Ticket Status Contradictions         │
│ Throughput: 22 rows/sec | Cost: $0.000150 / batch        │
└──────────────────────────────────────────────────────────┘
```

### Benchmark Summary (12 Corruption Archetypes)

* **Declarative Rules (8/12 anomalies):** Achieved **100.0% recall** and **0.0% false-alarm rate** on dropped columns, type drift, date format switches, swapped lat/long coordinates, exact duplicates, time-travel dates (`closed < created`), ZIP-borough mismatches, and regex PII leaks at up to **89.2M rows/sec**.
* **Statistical Profilers (3/12 anomalies):** Achieved **100.0% recall** on near-duplicates (Jaccard >= 0.80), agency-stratified null spikes (Z > 3.0), and taxonomy mismatches (P(Descriptor | Complaint) < 0.001) at zero API cost.
* **Semantic LLM Review (1/12 anomalies):** Achieved **100.0% recall** on semantic status contradictions (`Status: Open` vs. resolved text), slashing total pipeline costs by **99.8%** compared to running an LLM over every row.

---

## Setup & Execution

### 1. Clone & Install Dependencies

```bash
git clone [https://github.com/Tejass2710/rules-vs-llms-benchmark.git](https://github.com/Tejass2710/rules-vs-llms-benchmark.git)
cd rules-vs-llms-benchmark
pip install -r requirements.txt
```

### 2. Configure API Key

Set your Gemini API key as an environment variable (required only for live LLM perception/semantic benchmark runs; deterministic and statistical engines run offline):

```bash
export GEMINI_API_KEY="your_api_key_here"
```

### 3. Run Benchmarks

```bash
# Execute Project A: Tax Engine Benchmark (200 profiles + live LLM comparison)
python run_project_a.py

# Execute Project B: NYC 311 Data Quality Profiling & 12-Anomaly Hybrid Pipeline
python run_project_b.py
```

---

## Detailed Reports

* **[`RESULTS_A.md`](./RESULTS_A.md)** — Full empirical benchmark data, Section 87A marginal relief analysis, and FY 2025–26 law transition evaluation.
* **[`RESULTS_B.md`](./RESULTS_B.md)** — 2023 NYC 311 baseline profile, 12-corruption detection matrix, and 50M rows/day Kafka + Flink scaling architecture.
* **[`DECISION_MATRIX.md`](./DECISION_MATRIX.md)** — Cross-domain architectural decision matrix comparing Rules, Statistical Models, and LLMs.
* **[`AI_USAGE.md`](./AI_USAGE.md)** — Documentation of AI-assisted development, concrete bugs caught, and verification steps.
