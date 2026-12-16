# Software engineering, applied AI and machine learning

I’m **Jashdeep Singh**, a software engineer. At Paytm Money, I built APIs for **100K+ portfolio syncs a month**.

**Open to software development, AI/ML, and data science roles** · Working student or full-time · [Email me](mailto:jashdeep188@gmail.com)

<a href="https://jashd12.github.io/forecast-arena/"><img src="assets/forecast-project.svg" width="322" alt="Explore Forecast Arena. In a 365-day electricity backtest, gradient boosting scored 0.1930 Brier loss against 0.2205 for the last-outcome baseline."></a>
<a href="https://jash700-datapilot-api.hf.space/"><img src="assets/delivery-project.svg" width="322" alt="Open DataPilot. At a review limit of 40 orders, the shortest delivery promise surfaced six late orders and logistic regression surfaced one."></a>

## Forecast Arena

**Would the German day-ahead electricity price average more than €239/MWh?** Both forecasters logged their probabilities before the result came in. Open the chart to compare their answers and inspect the original forecast.

[![Forecast for 7 December 2026. The ML model assigned an 86% probability and the tool-using agent assigned 60%. The observed daily average was €352.60/MWh.](assets/forecast-arena-case.svg)](https://jashd12.github.io/forecast-arena/questions/power-mean_gt-DE_LU-2026-12-07-v2.html)

I designed the benchmark and guided its implementation with AI coding agents. It runs daily across five topics. The power model turns 28 days of price history into calibrated probabilities. The LangGraph agent can retrieve earlier questions and consult tools within a fixed budget. [Power model](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/forecasters/ml_power.py) · [Agent code](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/agent/graph.py)

On 320 test days, a PyTorch transformer trained from scratch had lower quantile loss than LightGBM (**7.26 vs. 8.30**). When each model scheduled a simulated home battery, their estimated annual savings were within about **€1** of each other. [Transformer study](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md) · [Live leaderboard](https://jashd12.github.io/forecast-arena/leaderboard.html)

## DataPilot

**If you can review only 40 orders, which 40 do you choose?** On a sample of 400 historical Olist orders, sorting by the shortest promised delivery time surfaced **6 of 11 late deliveries**. Logistic regression surfaced **1**. [Change the review limit](https://jash700-datapilot-api.hf.space/) to see how the comparison changes.

[![Blue marks show late deliveries among the first 40 orders in each queue. Shortest promise found six and logistic regression found one.](assets/datapilot-queues.svg)](https://jash700-datapilot-api.hf.space/)

The analyst uses FastAPI and LangGraph to select from six tools. You can inspect the DuckDB query behind a count or the passage behind a citation. On 300 synthetic test questions, a rules-based planner matched **270** expected tool plans, compared with **185** for a LoRA-tuned Qwen model. The live app uses the rules.

[Live demo](https://jash700-datapilot-api.hf.space/) · [Evaluation dashboard](https://jash700-datapilot-api.hf.space/#evaluations) · [Planner experiment](https://github.com/JASHD12/datapilot/blob/main/docs/PLANNER_MODEL.md) · [Source code](https://github.com/JASHD12/datapilot)

## Engineering experience

![Engineering timeline from the Advantage Club internship and developer role in 2023, through MAQ Software in 2023–2024, to Paytm Money in 2025–2026.](assets/experience-timeline.png)

**Paytm Money · Software Engineer** · Jan 2025 – Sep 2026  
• LLM features for a 6M+-user app: Built OpenAI and Gemini (Vertex AI) services that turn messy PDFs into
schema-validated JSON, rejecting malformed output before it reaches product APIs.

• MCP tool servers: Let LLM agents call internal APIs safely by exposing 5+ of them as typed MCP tools, with response
caching, per-call cost tracking and fallback to a second model, so a provider outage never reached users.

• Microservice design: Shipped 10 new microservice features end to end: wrote HLD and LLD (API contracts, data model,
sync gRPC or async SQS/Kafka), then built and ran them on AWS (EC2, ECS, Lambda, Step Functions).

• Core services: Owned Spring Boot sync services (100K+ a month, partner APIs, Redis caching), idempotent order APIs
(50K+ a month) and Kafka streaming checks for 5M accounts; primary on-call, ETL automation.

Tech: Java, Spring Boot, Go, Kafka, Spark, gRPC, GraphQL, Redis, Cassandra, EKS, SQS, Step Functions

**MAQ Software · Software Engineer 1** · Nov 2023 – Nov 2024  
• RAG chatbot for apps with 1M+ users: Shipped a production LangChain chatbot for US clients that cites the passage
behind every answer, traces each LLM step and blocks jailbreak prompts with guardrails.

• Analytics agent: Gave client teams self-serve answers from their data: an LLM agent acting through client APIs, with one
interface over two LLM providers (Claude, OpenAI) and a 30-question CI eval that blocks bad deploys.

• Lakehouse and support: Designed Databricks and Power BI pipelines (15 hours a week saved), fixed client issues.

Tech: Python, FastAPI, LangChain, Django, Flask, MongoDB, Azure Databricks, Delta Lake, MLflow, Azure

**Advantage Club · Software Developer** · Jul – Sep 2023  
• HR SaaS automation: Cut award e-mail processing time 60% with Python parsing, CSV imports and React forms.
Tech: Python, JavaScript, React, HTML, CSS

## Education and tools

**B.E. Computer Engineering**, Thapar Institute of Engineering & Technology · 2019–2023

**ML and data** · Python, SQL, scikit-learn, PyTorch, LightGBM, LangGraph, DuckDB, Azure Databricks  
**Backend and deployment** · Java, Spring Boot, FastAPI, Kafka, MySQL, Redis, Docker, GitHub Actions

Codeforces Specialist · Global rank **433** in Round 782 (Div. 2) · Amazon ML Summer School selection · CodeChef Data Structures and Algorithms certification · English C1 (IELTS)
