<h1 align="center">NL2Report</h1>

<p align="center">
  <b>A multi-agent natural-language-to-SQL evaluation workbench</b><br/>
  Turns analytical questions into SQL, runs them on the right engine, and scores the answers — across four benchmarks and three model backends.
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
  <img alt="OpenAI" src="https://img.shields.io/badge/GPT--4o-412991?style=flat-square&logo=openai&logoColor=white">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-191919?style=flat-square&logo=anthropic&logoColor=white">
  <img alt="Ollama" src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white">
</p>

---

## Overview

NL2Report converts natural-language analytical questions into executable SQL, retrieves the relevant schema context, runs the query against the correct database engine, compares the result to gold SQL where available, and surfaces everything in a Streamlit UI.

It is built as an **evaluation workbench** rather than a demo: every component is swappable, every run is resumable, and every answer is scored twice — once by deterministic execution comparison and once by an LLM judge.

**Model backends:** `openai` (GPT-4o) · `anthropic` (Claude) · `goapi` (Claude via OpenAI-compatible endpoint) · `ollama` (local, default `llama3.1:8b`)

**Benchmarks:** BIRD · TPC-H · M5 · BEAVER

---

## Architecture

```mermaid
flowchart TD
    Q[Natural-language question] --> P[Planning Agent]
    P -->|sub-questions| V[Vector Filter]
    SC[(Schema vectors)] --> V
    V -->|top-K tables| M[Model backend<br/>GPT-4o · Claude · Ollama]
    M -->|generated SQL| C[Single-grain compiler<br/>validate / repair]
    C --> E{Engine router}
    E -->|duckdb| D[(DuckDB)]
    E -->|sqlite| S[(SQLite)]
    D --> R[Result set]
    S --> R
    R --> EV[Evaluation layer]
    G[(Gold SQL)] --> EV
    EV --> EA[Execution accuracy]
    EV --> LJ[LLM judge]
    EA --> UI[Streamlit UI]
    LJ --> UI
```

**The flow:** a question is optionally decomposed into sub-tasks, the schema is trimmed to the top-K relevant tables, the model generates SQL, the compiler validates it as read-only, the engine router executes it on DuckDB or SQLite, and the evaluation layer scores the result against gold SQL and an LLM judge.

---

## My Contributions

> I worked on this project as part of a four-person team. Much of my work was **pair-programmed with [@ThejaEadadhala](https://github.com/ThejaEadadhala)**, written collaboratively and pushed from his machine, so the commit graph does not reflect the split of the work. The components below are the ones I built or co-built.

### Evaluation pipeline

The scoring layer that turns raw model output into comparable numbers.

- **Batch evaluation** (`pipeline/batch_eval.py`) — resumable runs over a full question set, so a crashed or rate-limited run resumes instead of restarting. Writes per-question detail and roll-up summaries.
- **Execution accuracy** (`evaluation/sql_evaluator.py`) — compares the generated query's result set against gold SQL, with near-miss detection for answers that are structurally right but differ in ordering or column shape.
- **LLM-as-judge** (`evaluation/report_evaluator.py`, `evaluation/run_eval.py`) — a second scoring pass where GPT-4o grades each answer `correct` / `partially correct` / `incorrect`, catching semantically-correct queries that exact comparison marks wrong.

Dual scoring matters because execution accuracy alone is misleading — on the M5 compound set, execution accuracy was **52%** while the judge scored **67.5%** correctness, and the gap is almost entirely queries that were right but shaped differently from gold.

### Schema retrieval — `pipeline/vector_filter.py`

Large benchmarks break naive prompting: BEAVER databases carry **97–175 tables**, far more schema than fits usefully in a prompt.

This module applies pre-computed schema vectors to select the **top-K most relevant tables** per question (default K=25) using hash-based embeddings with TF-IDF-style term weighting — no embedding API call, no external vector service, deterministic across runs. It degrades to a no-op when no vector file exists for a dataset, so small-schema benchmarks run unchanged.

### Execution engines — `engines/`

The pluggable layer that runs generated SQL safely.

- **`base_engine.py`** — the abstract interface plus `validate_read_only()`, which rejects anything that isn't a single `SELECT` or `WITH`. Blocks `DROP`, `DELETE`, `INSERT`, `ATTACH`, `PRAGMA` and friends, and refuses stacked statements. This is the guardrail that makes it safe to execute LLM-generated SQL at all.
- **`duckdb_engine.py`** — DuckDB execution with dataset-driven path resolution from `config/engine_config.json`, falling back to `.sqlite` when a `.duckdb` file hasn't been built yet.
- **`sqlite_engine.py`** — the SQLite counterpart.

Engine selection is config-driven, so adding a dataset is a JSON entry rather than a code change.

### M5 dataset pipeline — `scripts/generate_m5_duckdb.py`, `scripts/generate_m5_schema.py`

The M5 retail-forecasting benchmark ships as raw CSVs, not a queryable database. These two scripts build the benchmark:

- **`generate_m5_duckdb.py`** — loads the raw M5 data into a DuckDB database the engine layer can query directly.
- **`generate_m5_schema.py`** — introspects the built database and emits `m5_schema.json` in exactly the shape `base_model.format_schema()` expects: tables, row counts, typed columns with primary-key flags, foreign-key edges, and hand-written human-readable column descriptions (which measurably improve generation quality — the model needs to know that `id` means `HOBBIES_1_001_CA_1_validation`).

### M5 evaluation track — [PR #4](https://github.com/ThejaEadadhala/NL2Report/pull/4) *(merged upstream)*

My largest single merged contribution — 4,805 additions:

- **`models/goapi_model.py`** — a Claude backend over GoAPI's OpenAI-compatible endpoint, implementing `_generate()`. Without it `BaseModel` raised `NotImplementedError`, `PlanningAgent` silently swallowed the exception, and **planning never fired at all** — the agent appeared to work while doing nothing. Diagnosing that silent failure was the substance of the fix.
- **Planning Agent integration** (`pipeline/run_analysis.py`) — wiring the decomposition step into the main pipeline.
- **DuckDB evaluation fixes** for the M5 engine path.
- **The full M5 result set** — 100-question compound and standard runs, execution-accuracy and LLM-judge outputs, and master summaries.

---

## Benchmark results

M5 retail-forecasting benchmark, Claude Sonnet via GoAPI, DuckDB engine, GPT-4o as judge — 100 questions per run:

| Run | Execution accuracy | Valid SQL | Near-miss | Judge correctness | Avg time/question |
|---|---|---|---|---|---|
| **M5 standard** | 68.0% | 98.0% | 10.0% | **72.7%** | 2.6 s |
| **M5 compound** *(Planning Agent active)* | 52.0% | 92.0% | 31.0% | **67.5%** | 10.3 s |

The compound set deliberately uses multi-goal questions that require decomposition. Lower execution accuracy with a high near-miss rate is the expected signature: the model gets the analysis right but returns it in a different shape than gold SQL.

---

## Project layout

```text
pipeline/
  run_analysis.py           # single-question pipeline
  batch_eval.py             # resumable batch evaluation + automatic LLM judging
  planning_agent.py         # analytical sub-task decomposition
  vector_filter.py          # hash-based schema retrieval for large schemas
  single_grain_compiler.py  # SQL validation / repair layer

models/
  base_model.py             # shared interface + schema formatter
  openai_model.py           # GPT-4o
  anthropic_model.py        # Claude via Anthropic SDK or compatible API
  goapi_model.py            # Claude via GoAPI OpenAI-compatible endpoint
  ollama_model.py           # local models
  prompts.py

engines/
  base_engine.py            # abstract interface + read-only SQL guard
  duckdb_engine.py
  sqlite_engine.py

evaluation/
  sql_evaluator.py          # execution-accuracy comparison
  report_evaluator.py       # LLM-judge scoring
  run_eval.py               # evaluation entry point

scripts/
  generate_m5_duckdb.py     # build M5 DuckDB from raw CSVs
  generate_m5_schema.py     # emit M5 schema JSON
  generate_tpch_duckdb.py   # TPC-H equivalents
  generate_schema_vectors.py
  extract_schema.py
  extract_beaver_schema.py

ui/
  app.py                    # Streamlit evaluation UI

config/
  engine_config.json        # dataset → engine mapping
```

---

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Set the API key for whichever backend you're using:

```bash
export OPENAI_API_KEY=...      # openai
export ANTHROPIC_API_KEY=...   # anthropic
export GOAPI_KEY=...           # goapi
```

For local inference, install [Ollama](https://ollama.com) and pull a model:

```bash
ollama pull llama3.1:8b
```

### Running

```bash
# single question
python pipeline/run_analysis.py --dataset m5 --model goapi

# full benchmark run, resumable
python pipeline/batch_eval.py --dataset m5 --model goapi --engine duckdb

# Streamlit UI
streamlit run ui/app.py
```

### Building the M5 benchmark

```bash
python scripts/generate_m5_duckdb.py    # raw CSVs -> DuckDB
python scripts/generate_m5_schema.py    # DuckDB   -> schema JSON
```

---

## Team

Built by [@ThejaEadadhala](https://github.com/ThejaEadadhala), [@devanshishah2023-del](https://github.com/devanshishah2023-del), [@navneetkaurbhargav](https://github.com/navneetkaurbhargav), and [@arsh-git777](https://github.com/arsh-git777).

This is my fork. The upstream repository is [ThejaEadadhala/NL2Report](https://github.com/ThejaEadadhala/NL2Report).
