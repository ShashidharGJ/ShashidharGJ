### Hi, I'm Shashidhar 👋

Data scientist and AI/ML engineer in Bengaluru. I build LLM pipelines, RAG systems and agents on Google Cloud, and I care about the parts most demos skip: **guardrails**, **evals** and **cost**.

Everything below is MIT-licensed, tested in CI, and small enough to read in an afternoon.

#### LLM apps on real data

| project | what it does |
|---|---|
| [**bigquery-agent**](https://github.com/ShashidharGJ/bigquery-agent) | Ask a business question in plain English. The agent writes BigQuery SQL, dry-runs it against a cost cap, runs it, fixes its own errors and answers with a chart. Read-only by design, with a 50-question execution-accuracy eval. |
| [**data-onramp**](https://github.com/ShashidharGJ/data-onramp) | Onboard a customer's messy CSV and Excel exports onto your schema. Proposes the mapping as reviewable YAML with a confidence and reason per field, enforces a human sign-off, then loads clean rows and quarantines the rest. 0.99 mapping F1 on a 12-dataset benchmark with no LLM. |
| [**sqlgate-mcp**](https://github.com/ShashidharGJ/sqlgate-mcp) | MCP server that gives Claude, Cursor or any MCP client read-only SQL access to your database. Every query passes a static guard, then runs in a read-only transaction. |
| [**cloudrun-rag**](https://github.com/ShashidharGJ/cloudrun-rag) | A production-shaped RAG template: hybrid BM25 + embedding retrieval, answers with checked citations, refusals when the documents don't cover the question, a retrieval eval and a one-command Cloud Run deploy. |
| [**rag-arena**](https://github.com/ShashidharGJ/rag-arena) | A dozen RAG techniques behind one interface and one leaderboard: hybrid, rerank, MMR, chunking variants, graph expansion, HyDE, multi-query, corrective and iterative RAG on 500 HotpotQA multi-hop questions. Graph expansion lifts both-passages-in-top-10 from 87.4% to 96.2% with no LLM call. |

#### Small models

| project | what it does |
|---|---|
| [**pocket-extract**](https://github.com/ShashidharGJ/pocket-extract) | Fine-tune a 0.5B model with LoRA on a laptop (13 minutes, MLX) to turn messy customer messages into validated JSON. All 7 fields right on 48% of hand-written messages vs 4% zero-shot, compared honestly against gpt-oss on Groq. |

#### Guardrails

| project | what it does |
|---|---|
| [**sqlgate**](https://github.com/ShashidharGJ/sqlgate) | LLM-generated SQL is untrusted input. One call gives you a read-only check, table allowlist, dangerous-function block and row limit, for any dialect [sqlglot](https://github.com/tobymao/sqlglot) parses. |
| [**maskpii**](https://github.com/ShashidharGJ/maskpii) | Reversible PII masking for LLM prompts. Emails, phones, cards, Aadhaar, PAN, GSTIN and API keys become placeholders before the prompt leaves your server, and come back in the answer, even when it streams. |

#### Testing LLM apps

| project | what it does |
|---|---|
| [**goldcheck**](https://github.com/ShashidharGJ/goldcheck) | Regression tests for LLM apps. Write a gold set in YAML, get accuracy, cost and latency, and fail the pull request when a prompt or model change makes things worse. |
| [**llm-replay**](https://github.com/ShashidharGJ/llm-replay) | Record real LLM API responses once and replay them in tests, so CI is fast, free and needs no API keys. A pytest plugin that understands streaming. |

#### Analytics

| project | what it does |
|---|---|
| [**whydrop**](https://github.com/ShashidharGJ/whydrop) | "Revenue dropped 11%, why?" Finds the segments that drove a KPI change and splits ratio metrics into rate and mix effects, with numbers that add up exactly. |

#### Stack
Python · LLM agents & tool calling · RAG · LLM evaluation · LoRA fine-tuning (MLX) · MCP · BigQuery & SQL · DuckDB · pandas · FastAPI · GCP (Cloud Run, BigQuery) · Docker · GitHub Actions

#### Elsewhere
[Portfolio](https://shashidhargj.github.io) · [LinkedIn](https://www.linkedin.com/in/shashidhar-g-j-785320321) · [Résumé](https://shashidhargj.github.io/assets/Shashidhar_GJ_Resume.pdf)

Issues, ideas and pull requests on any of these repos are welcome. Each one has a few `good first issue` ideas in its roadmap.
