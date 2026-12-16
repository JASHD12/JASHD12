# Software engineering, applied AI and machine learning

I’m **Jashdeep Singh**, a software engineer with 3+ years building backend services and AI applications in Java, Go and Python. At Paytm Money, I owned services that handled **100,000+ portfolio syncs a month**.

**Open to full-time roles in India and Germany** in software engineering, AI, ML and data science. I’m also open to working student roles in Germany. [Email me](mailto:jashdeep188@gmail.com)

<p align="center"><a href="https://jashd12.github.io/forecast-arena/"><img src="assets/forecast-project.svg" width="345" alt="Explore Forecast Arena. On 276 replayed electricity questions, Brier scores were 0.2486 for Qwen, 0.2378 after QLoRA and 0.1663 for gradient boosting. Lower is better."></a> <a href="https://jash700-datapilot-api.hf.space/"><img src="assets/delivery-project.svg" width="345" alt="Open DataPilot. In a historical sample of 400 orders, reviewing the 40 shortest delivery promises surfaced six of eleven late orders. Logistic regression surfaced one."></a></p>

## [Forecast Arena](https://github.com/JASHD12/forecast-arena)

**Can an AI agent beat a forecasting model?** Each day, both forecast the same events, from German electricity prices to tomorrow’s weather. Each model sees only data available at prediction time. A public, hash-chained log records forecasts before outcomes arrive.

- Track the [live leaderboard](https://jashd12.github.io/forecast-arena/leaderboard.html) or explore the [public dataset](https://huggingface.co/datasets/Jash700/forecast-arena) in the [Hugging Face Space](https://huggingface.co/spaces/Jash700/forecast-arena) with SQL and five read-only MCP tools.
- In an [offline replay](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/qlora-r1.md) of 276 German electricity questions, [QLoRA tuning](https://huggingface.co/Jash700/forecast-arena-qwen2.5-1.5b-qlora) lowered Qwen2.5-1.5B’s Brier score from 0.2486 to 0.2378. Gradient boosting had the lowest error at **0.1663**.

I designed the benchmark and experiments, then [reviewed the code written by AI agents](https://github.com/JASHD12/forecast-arena/blob/main/docs/HOW_THIS_WAS_BUILT.md).

<details>
<summary>Did better forecasts save money?</summary>

On 320 test days, a PyTorch transformer trained from scratch achieved lower quantile loss than LightGBM (7.26 vs. 8.30). When the forecasts controlled a simulated home battery, their estimated annual savings differed by **about €1**. [Read the battery study](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md)

</details>

## [DataPilot](https://github.com/JASHD12/datapilot)

**Which 40 of 400 orders should a team review first?** In a historical Olist sample, reviewing the shortest delivery promises first caught **6 of 11 late orders**. Ranking by logistic regression caught **1**. [Change the review limit](https://jash700-datapilot-api.hf.space/) to compare the queues.

- The [analyst](https://github.com/JASHD12/datapilot/blob/main/docs/ANALYST.md) uses FastAPI and LangGraph to choose from six tools. Inspect the DuckDB query behind a count or the passage retrieved by multilingual search.
- I kept the [rules-based planner](https://github.com/JASHD12/datapilot/blob/main/docs/PLANNER_MODEL.md) in the app. It matched **270 of 300** expected tool plans on synthetic test questions, compared with **185** for LoRA-tuned Qwen2.5-0.5B.

<details>
<summary>See where late orders appeared in each queue</summary>

[![Late orders appear at positions 7, 11, 23, 27, 34 and 38 for the shortest promise and at position 22 for logistic regression.](assets/datapilot-queues.svg)](https://jash700-datapilot-api.hf.space/)

The 400 orders come from a [chronological test set](https://github.com/JASHD12/datapilot/blob/main/docs/BENCHMARKS.md). The simulation measures what a reviewer would see. It cannot establish how many delays a review would prevent. [Evaluation dashboard](https://jash700-datapilot-api.hf.space/#evaluations)

</details>

## Engineering experience

### Paytm Money · Software Engineer · Jan 2025 – Sep 2026

- Made order APIs safe to retry for **50,000+ monthly orders** and built Kafka consumers that validated events for 5 million accounts.
- Built text-to-SQL tools for two teams and exposed 5+ internal APIs to AI agents through MCP servers with caching and fallback.
- Shipped ten features on AWS EKS and handled on-call incidents and rollbacks for Spring Boot and Go services.

### MAQ Software · Software Engineer 1 · Nov 2023 – Nov 2024

- Shipped a FastAPI and LangChain chatbot that cited its sources. Built an agent using Claude and OpenAI with a 30-question CI check to block regressions.
- Shipped 5+ ML models with PyTorch and Hugging Face, tracking experiments in MLflow.
- Saved **15 hours a week** by automating reporting with PySpark on Azure Databricks.

### Advantage Club · Software Developer · Jan 2023 – Sep 2023

- Joined as an intern and continued full-time. Cut award email processing time by **60%** with Python parsing and React forms.

## Education and competitive programming

**B.E. in Computer Engineering** · Thapar Institute of Engineering & Technology · 2019–2023

Codeforces Specialist · Global rank **433** in Round 782 (Div. 2) · Selected for Amazon ML Summer School · CodeChef DSA certification

English (C1) · Hindi (native) · German (A1, learning)
