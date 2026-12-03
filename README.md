# Investment AI — Multi-Agent Investment Research Platform on Databricks

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![Platform](https://img.shields.io/badge/platform-Databricks-FF3621)
![Status](https://img.shields.io/badge/status-educational%20POC-orange)

> **Educational proof of concept.** *Investment AI* is a fictional investment company. Every company, fund, position, research document, figure and expected result in this repository is **synthetic**. Nothing here is investment advice.

An end-to-end, production-style **multi-agent application** built on Databricks. It answers investment questions that need **both** unstructured research (earnings reports, transcripts, filings, analyst notes) **and** structured portfolio data (funds, holdings, prices, exposure).

![Investment AI Architecture](docs/architecture/investment_ai_architecture.png)

---

## Table of contents

- [The problem this project solves](#the-problem-this-project-solves)
- [The business question](#the-business-question)
- [Architecture](#architecture)
- [Databricks capabilities used](#databricks-capabilities-used)
- [Design trade-offs](#design-trade-offs)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Notebook guide](#notebook-guide)
- [Unity Catalog layout](#unity-catalog-layout)
- [Deploying the Databricks App](#deploying-the-databricks-app)
- [Synthetic dataset](#synthetic-dataset)
- [Evaluation](#evaluation)
- [Security and governance](#security-and-governance)
- [Local development](#local-development)
- [Troubleshooting](#troubleshooting)
- [Project rules](#project-rules)
- [License](#license)

---

## The problem this project solves

Investment teams make decisions from two worlds that rarely meet:

- **Unstructured research:** earnings reports, call transcripts, filings, investor updates, analyst notes and news, arriving as PDFs, Word files, web pages and text.
- **Structured portfolio data:** funds, holdings, prices, positions and exposure, kept in tables.

Today, answering *"something changed at this company; how much does it matter to us?"* usually means an analyst reads documents, a second person queries the portfolio system, and someone combines both by hand. The result is slow, hard to repeat, and the sources are hard to trace.

A single general-purpose chatbot doesn't fix this either:

| Problem with a single chatbot | How this project addresses it |
|---|---|
| Can't read your own documents, or invents facts about them | **Retrieval (RAG) over AI Search**, with citations back to the source document |
| Calculates holdings and exposure in free text, so the numbers can be wrong | **Genie + Metric Views** produce governed SQL over the real portfolio tables |
| Applies business rules (such as "over 10% is a concentration breach") inconsistently | **Unity Catalog functions** run the rule deterministically, the same way every time |
| Has broad access to everything | **Specialized agents** each get only the data and tools for their role, governed by Unity Catalog |
| Can't be audited ("why did it say that?") | **MLflow tracing** records every routing decision, tool call and model call |
| Quality can't be measured | **MLflow evaluation** against a held-out ground truth the agents never see |
| May act on its own | **Human-in-the-loop approval**: the AI recommends, a person decides |
| Can be steered by malicious text inside documents | **Gateway guardrails** and prompt-injection testing; retrieved text is treated as data, not instructions |

The project is also a **reference architecture**. It shows how Databricks' AI features fit together in one working system rather than as separate demos.

## The business question

The flagship question the system must answer on its own:

> **Which companies lowered their outlook this quarter, why did they lower it, and how much does Investment AI own of those companies?**

Answering it means the system must:

1. **Find** guidance changes in a mixed corpus of PDF, DOCX, HTML and TXT research documents.
2. **Explain** the reason using cited evidence from primary sources.
3. **Quantify** the firm's exposure from governed portfolio data.
4. **Judge** whether the combination of signals needs escalation, and keep a human in the loop for any action.

Expected answer: **IA-SYN-01** ($220M) and **IA-SYN-02** ($85M) lowered guidance, giving a combined exposure of **$305M**.

## Architecture

The core design principle: **not everything needs to be an agent.** Each job uses the capability that suits it best.

```text
Reasoning              -> Specialized agents (Research, Portfolio) + orchestrator
Document retrieval     -> Databricks AI Search (hybrid semantic + keyword)
Business analytics     -> Genie + Metric Views
Deterministic logic    -> Unity Catalog Functions
Structured judgment    -> ai_decide
Model access           -> Unity AI Gateway (Haiku primary, Sonnet fallback)
Governance             -> Unity Catalog
Observability          -> MLflow tracing + evaluation
State and memory       -> Lakebase
User experience        -> Databricks Apps
```

Request flow in the deployed app:

```text
User question
     │
     ▼
Multi-Agent Orchestrator (LangGraph, via Unity AI Gateway)
     │
     ├── Research Agent ──► AI Search index ──► cited research evidence
     ├── Portfolio Agent ─► Genie space ──► Metric View ──► governed SQL
     └── Risk Tool ───────► UC function check_portfolio_concentration
     │
     ▼
Synthesized, cited answer  (traced in MLflow)
```

## Databricks capabilities used

| Capability | Where it is used |
|---|---|
| Unity Catalog (catalogs, schemas, volumes, functions) | Notebooks 01–03, 12 |
| `ai_parse_document` | Notebook 04 |
| `ai_prep_search` + Change Data Feed | Notebook 05 |
| Databricks AI Search (Delta Sync index) | Notebook 06, app |
| Unity AI Gateway | Notebooks 08, 17, 18, app |
| Metric Views | Notebook 09 |
| Genie | Notebook 10, app |
| `ai_decide` | Notebook 13 |
| MLflow Evaluation / Tracing / Prompt Registry | Notebooks 14, 15, 17 |
| Lakebase (Postgres) | Notebooks 16, 19 |
| Databricks Apps + Agent Bricks runtime | `databricks_app/` |

## Design trade-offs

Each design choice gains something and costs something. These are the main ones, and when you might choose differently.

### Architecture choices

| Decision | What we gain | What it costs | Consider the alternative when… |
|---|---|---|---|
| **Specialized agents + orchestrator** instead of one agent with every tool | Clear responsibilities, least-privilege access, easier testing and tracing | More moving parts, extra routing step, more latency and tokens per question | Your questions only ever touch one domain |
| **Not everything is an agent**: deterministic logic lives in UC functions and analytics in Genie | Exact, repeatable answers for rules and numbers; governed by Unity Catalog | Business rules must be coded and maintained; less flexible for new kinds of questions | Rules change daily, or answers don't need to be exact |
| **Genie for portfolio questions** instead of hand-written SQL tools | Natural-language analytics over a curated semantic layer; handles question variety | Genie is asynchronous (polling adds latency), depends on curation of the Genie space, and is set up in the UI rather than in code | You have a small, fixed set of portfolio queries; plain SQL functions are faster and simpler |
| **Metric View as the single semantic layer** | One definition of "exposure", "market value" and similar metrics, shared by Genie and tools | Extra modeling work up front | Prototyping only |
| **`ai_decide` for judgment calls** | Structured, explainable decisions that combine several signals | It is still a model output, so not guaranteed to be identical each run; must be evaluated | A clear threshold rule exists; use a UC function instead |
| **Hybrid AI Search (semantic + keyword)** | Finds both conceptual matches and exact terms (tickers, IDs, figures) | Extra index cost and tuning compared with plain semantic search | Your corpus has no identifiers or exact terms that matter |

### Model and runtime choices

| Decision | What we gain | What it costs |
|---|---|---|
| **Unity AI Gateway** in front of every model call | One place for routing, fallback, guardrails, usage tracking and model swaps without code changes | An extra network hop; one more resource to set up and permission |
| **Haiku primary, Sonnet fallback** | Lower cost and latency for most requests; resilience when the primary fails | Haiku can be weaker on hard reasoning; fallback responses may differ in style and quality |
| **Bounded retries, timeouts and output-token limits** | Predictable cost and latency; no runaway requests | Long or complex answers can be cut off; a slow request may fail instead of finishing |
| **Prompt Registry with `@staging` / `@production` aliases** | Prompt changes are versioned and can be promoted or rolled back | Another lifecycle to manage alongside code |
| **Genie runs as the signed-in user; other tools run as the app** | Users only see portfolio data they are allowed to see | Users need Genie-space access; behavior can differ between users |

### Data, safety and operations

| Decision | What we gain | What it costs |
|---|---|---|
| **Private ground truth kept out of agent schemas** | Honest evaluation: the system must find the answer itself | Evaluation data needs separate handling and discipline |
| **Human approval for consequential actions** | Safety and accountability; meets typical compliance expectations | Slower; requires someone to review the queue |
| **Guardrail policies at the gateway** | Protection on every call, whatever the client | Possible false positives that block legitimate questions; added latency |
| **Self-managed Lakebase memory** (Free Edition) instead of managed agent memory | Works in Free Edition; full control of tables | More code to own; for new production agents, Databricks-managed sessions and memory are the recommended path |
| **Notebooks for the build, `src/` and `databricks_app/` for production** | Readable step-by-step learning path plus a clean deployable app | Some logic is duplicated between notebooks and the app; changes must be kept in sync |

### Known limitations

- **Synthetic, small dataset:** 5 companies, 3 funds and 45 documents. Retrieval quality, latency and cost at real scale (thousands of documents and securities) are not demonstrated.
- **Single quarter (Q2 2026):** time-series reasoning across many reporting periods is not exercised.
- **Free Edition constraints:** one AI Search endpoint and self-managed Lakebase. A paid workspace allows separate dev/prod resources.
- **Manual setup steps:** the Genie space, gateway model service, service policies and MLflow experiment are created in the UI, not fully automated as infrastructure-as-code.
- **Mostly notebook-based tests:** `tests/unit` covers the data contract only; agent behavior is validated through MLflow evaluation in notebook 14.
- **Not investment advice:** outputs are for demonstrating architecture, not for real decisions.

## Repository structure

```text
ai-investment-databricks-agent/
├── notebooks/                  # 00–19: the step-by-step build (run in order)
├── databricks_app/             # Final deployable Databricks App
│   ├── agent/                  #   LangGraph orchestrator, tools, MCP config
│   ├── runtime/                #   Agent Bricks server, API adapter, UI hosting
│   ├── ui/                     #   Web interface (HTML/JS/CSS)
│   ├── agent.toml              #   Tool + tracing configuration
│   ├── app.yaml                #   Databricks App runtime configuration
│   ├── pyproject.toml          #   App dependencies
│   └── requirements.txt        #   Pinned dependency export
├── src/investment_ai_agent/    # Reusable code promoted from notebooks
├── data/
│   ├── documents/              #   45 synthetic research documents (5 companies)
│   ├── seed/                   #   Structured portfolio seed data (CSV)
│   └── semi_structured/        #   Excel analyst estimates and risk sources
├── evals/                      # Evaluation questions + private ground truth
├── security_test_documents/    # Prompt-injection test file (security phase only)
├── config/                     # Semantic, security and evaluation config
├── docs/                       # Architecture diagram, ADRs, data dictionary
├── setup/                      # Resource plan
├── scripts/validate_repo.py    # Repository contract check
├── tests/unit/                 # Local unit tests
├── databricks.yml              # Databricks CLI / VS Code bundle config
├── PROJECT_INDEX.md            # Notebook index
└── .env.example                # Local environment template (no secrets)
```

## Prerequisites

- A **Databricks workspace** with Unity Catalog. The project was built on **Databricks Free Edition** with serverless compute. Some notebooks note Free Edition limits, for example one AI Search endpoint and self-managed Lakebase.
- Permission to **create a catalog** (or ask an admin to create `investment_ai` for you).
- Access to Databricks-hosted **Claude** models (Sonnet / Haiku) and **AI Search**.
- A **GitHub** account, plus Git credentials configured in Databricks (*Settings → Linked accounts*).
- Optional, for local work: Python 3.11, the [Databricks CLI](https://docs.databricks.com/dev-tools/cli/), and VS Code with the Databricks extension.

## Quick start

### 1. Push to GitHub

Create an **empty** GitHub repository (no README, `.gitignore` or license), then from this folder run:

```bash
git init
git add .
git commit -m "Initial Investment AI POC"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>.git
git push -u origin main
```

### 2. Clone into Databricks

In Databricks: **Workspace → Create → Git folder**, paste the repository URL, and click **Create Git folder**.

### 3. Run the notebooks in order

Open `notebooks/00_environment_check.ipynb`, attach serverless compute, and run it. Then continue through **00 → 19** in numeric order. Each notebook validates its own output and names the next notebook.

### 4. Complete the manual steps

A few resources are created in the Databricks UI rather than in code:

| When | What to do |
|---|---|
| Before notebook 10 | Create a **Genie space** over `investment_ai.portfolio.portfolio_metrics`, then set `GENIE_AGENT_ID` in notebooks 10 and 11 |
| Before notebook 17 | Create the **Unity AI Gateway model service** `investment_ai.gateway.investment_ai_runtime` (Haiku primary, Sonnet fallback) |
| Before notebook 18 | Attach the **service policies** `block-jailbreak` and `protect-sensitive-data` to that model service |
| Before deploying the app | Create an **MLflow experiment** and copy its ID into `databricks_app/app.yaml` |

## Notebook guide

| # | Notebook | What it builds |
|---|---|---|
| 00 | `00_environment_check` | Validates the workspace, compute and permissions |
| 01 | `01_setup_unity_catalog` | `investment_ai` catalog, schemas and volumes |
| 02 | `02_land_source_files` | Copies repo data into Unity Catalog Volumes (skips private eval data) |
| 03 | `03_build_structured_delta_foundation` | Validated Delta tables + `current_positions` view |
| 04 | `04_ingest_and_parse_documents` | Parses all 45 documents into `research.parsed_documents` |
| 05 | `05_prepare_semantic_chunks` | Semantic chunks in `research.document_chunks` |
| 06 | `06_build_ai_search_index` | AI Search endpoint + Delta Sync index, retrieval tests |
| 07 | `07_build_research_agent` | Research Agent with RAG and citations |
| 08 | `08_build_research_agent_unity_gateway` | Same agent, with model calls routed through Unity AI Gateway |
| 09 | `09_build_portfolio_semantic_layer` | Portfolio Metric View with business metrics and synonyms |
| 10 | `10_programmatic_genie_portfolio_agent` | Python access to the Genie Portfolio Agent |
| 11 | `11_build_multi_agent_orchestrator` | Orchestrator that routes between Research and Portfolio agents |
| 12 | `12_governed_uc_function_portfolio_concentration` | UC function for the 10% concentration-breach rule |
| 13 | `13_ai_decide_intelligent_decision_layer` | `ai_decide` judgment across research, exposure and policy |
| 14 | `14_mlflow_agent_evaluation_and_quality` | MLflow evaluation of routing, tools, facts and citations |
| 15 | `15_mlflow_tracing_and_observability` | End-to-end MLflow traces of agent execution |
| 16 | `16_lakebase_agent_state_and_memory_LAKEBASE` | Session state and long-term memory in Lakebase |
| 17 | `17_production_agent_engineering` | Prompt Registry, aliases, gateway fallback, retries and timeouts |
| 18 | `18_security_governance_and_guardrails` | Jailbreak and sensitive-data guardrails, prompt-injection tests |
| 19 | `19_human_in_the_loop_approval` | Approval workflow: AI recommends, a human approves |

The same index, with links, is in [`PROJECT_INDEX.md`](PROJECT_INDEX.md).

## Unity Catalog layout

```text
investment_ai                         (catalog)
├── research
│   ├── raw_documents                 (volume: source documents + manifest)
│   ├── parsed_documents              (table)
│   ├── document_chunks               (table, Change Data Feed enabled)
│   └── investment_ai_research_index  (AI Search index)
├── portfolio
│   ├── seed_data, semi_structured    (volumes)
│   ├── companies, funds, holdings, prices, benchmarks ... (Delta tables)
│   ├── current_positions             (view)
│   ├── portfolio_semantic_source     (canonical source for the semantic layer)
│   └── portfolio_metrics             (Metric View)
├── agent
│   └── check_portfolio_concentration (UC function used as an agent tool)
└── gateway
    └── investment_ai_runtime         (Unity AI Gateway model service)
```

AI Search endpoint: `investment-ai-search`.

## Deploying the Databricks App

The app in [`databricks_app/`](databricks_app/) is a LangGraph orchestrator served by the Agent Bricks runtime (`uvicorn runtime.main:app` on port 8000). It includes a web UI.

1. Finish notebooks 00–19 (or at least through 17) so the index, Genie space, UC function and gateway model service all exist.
2. In `databricks_app/app.yaml`, replace `<YOUR_MLFLOW_EXPERIMENT_ID>` with your experiment ID. Creating the experiment at `/Shared/agentbricks_traces/investment-ai` matches `agent.toml`.
3. Create the app: **Compute → Apps → Create app → Custom**, and point it at the `databricks_app` folder in your Git folder. Alternatively, use the CLI:

   ```bash
   databricks apps create investment-ai
   databricks apps deploy investment-ai --source-code-path /Workspace/Users/<you>/<repo>/databricks_app
   ```

4. Give the **app service principal** access to:
   - `investment_ai.research.investment_ai_research_index` (AI Search),
   - `investment_ai.agent.check_portfolio_concentration` (`EXECUTE`),
   - `investment_ai.gateway.investment_ai_runtime` (model service),
   - the MLflow experiment (`CAN_EDIT`).

   Genie runs with the **signed-in user's** identity (`auth = "user"` in `agent.toml`), so users need access to the Genie space.

## Synthetic dataset

| Security ID | Company | Q2 2026 guidance | Investment AI exposure |
|---|---|---|---|
| IA-SYN-01 | Synthetic Compute Company 01 | **Lowered** | **$220M** |
| IA-SYN-02 | Synthetic Energy Company 02 | **Lowered** | **$85M** |
| IA-SYN-03 | Synthetic Retail Company 03 | Maintained | — |
| IA-SYN-04 | Synthetic Health Company 04 | Raised | — |
| IA-SYN-05 | Synthetic Industrial Company 05 | Maintained | — |

- **45 research documents** (9 per company) in PDF, DOCX, HTML and TXT: earnings reports, call transcripts, filings, investor updates, internal research notes, external news and prior-quarter outlook references.
- **Structured seed data**: companies, 3 funds, holdings, prices, benchmarks and a document manifest.
- **Semi-structured data**: Excel analyst estimates and portfolio risk workbooks.

File descriptions are in [`docs/data_dictionary.md`](docs/data_dictionary.md).

## Evaluation

- [`evals/evaluation_questions.jsonl`](evals/evaluation_questions.jsonl): evaluation question set.
- [`evals/expected_results/`](evals/expected_results/): expected flagship answer.
- [`evals/private_ground_truth/`](evals/private_ground_truth/): guidance labels and market events used **only for scoring**. They are never loaded into agent-accessible schemas (see [ADR 0002](docs/decisions/0002-keep-evaluation-ground-truth-private.md)).
- [`config/evaluation.yaml`](config/evaluation.yaml): quality dimensions and latency targets (portfolio 30s, research 60s, cross-domain 90s).

Notebook 14 runs the MLflow evaluation, and notebook 15 adds tracing.

## Security and governance

- **Least privilege:** research and portfolio access are kept separate, and each agent gets only the tools it needs.
- **Retrieved content is data, not instructions.** [`security_test_documents/`](security_test_documents/) contains a prompt-injection document that must **not** be indexed until the security phase (notebook 18).
- **Guardrails** are Unity AI Gateway service policies that block jailbreaks and mask sensitive data.
- **Human-in-the-loop:** consequential actions require explicit approval (notebook 19).
- **No secrets in Git:** `.env`, `.databrickscfg` and `.databricks/` are git-ignored, and authentication uses Databricks CLI profiles or the app's service principal.

## Local development

```bash
# Repository checks
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
python scripts/validate_repo.py
pytest tests/unit

# Authenticate the CLI (profile name used across the project)
databricks auth login --profile investment-ai

# Run the app locally (from databricks_app/, needs uv and Python 3.11)
cd databricks_app
cp ../.env.example .env
uv run start-server        # http://localhost:8000
```

`databricks.yml` also lets you sync the repo to your workspace with `databricks bundle deploy` or the VS Code Databricks extension.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `CREATE CATALOG` fails in notebook 01 | You lack the privilege to create catalogs. Ask an admin to create `investment_ai` and grant you `USE CATALOG` + `CREATE SCHEMA`. |
| AI Search endpoint creation fails | Free Edition allows one endpoint. Reuse `investment-ai-search` or delete an unused endpoint. |
| Notebook 02 cannot find the repo root | Run it from inside the cloned Git folder. It looks for `pyproject.toml` to locate the root. |
| Genie calls fail in notebooks 10–11 | `GENIE_AGENT_ID` is still the placeholder `<YOUR_GENIE_SPACE_ID>`. |
| App starts but traces are missing | `MLFLOW_EXPERIMENT_ID` in `app.yaml` is still the placeholder, or the service principal cannot write to the experiment. |
| App returns permission errors | Grant the app service principal the permissions listed in [Deploying the Databricks App](#deploying-the-databricks-app). |

## Project rules

- Everything in this repository is synthetic and for educational use.
- Evaluation ground truth is never exposed to production agents.
- Security-test documents are not indexed before the security phase.
- Stable code moves from notebooks into `src/` and `databricks_app/`.
- Secrets and credentials are never committed. `.env.example` is only a template.

## License

Released under the [MIT License](LICENSE).

---

**Disclaimer:** This project is for educational and technical demonstration purposes only. It is not investment advice, a financial recommendation, or a description of a real investment-management company.
