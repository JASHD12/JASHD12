# Jashdeep Singh

**Software engineer working on forecasting and LLM evaluation.** At Paytm Money, I built APIs that handled **100K+ portfolio syncs a month**. I’m now an M.Sc. Data Science student at Philipps-Universität Marburg. My projects test what a model can predict with the information available at the time.

Gießen, Germany · Open to working-student and full-time AI/ML and data science roles across Germany

**[See today’s forecasts](https://jashd12.github.io/forecast-arena/)** · **[Train a delivery model](https://jashdeep-datapilot.pages.dev/#models)** · [Email me](mailto:jashdeep188@gmail.com)

## Forecast Arena

Every day, an AI agent, a gradient-boosted model and simple baselines answer the same questions about electricity, weather, Wikipedia traffic, currencies and crypto. Each probability is locked in a public ledger before the outcome is known. Open the chart to see what each forecaster knew and why their answers differed.

[![On 7 December 2026, the ML model gave an 86% chance that German power prices would average above €239/MWh. The tool-using agent gave 60%. The average was €352.60/MWh.](assets/forecast-arena-case.svg)](https://jashd12.github.io/forecast-arena/questions/power-mean_gt-DE_LU-2026-12-07-v2.html)

- **In a 365-day electricity backtest**, gradient boosting scored **0.1930** on Brier loss, ahead of **0.2205** for repeating the last outcome. Lower is better. The replay restricts each model to information available at forecast time. [Backtest results](https://jashd12.github.io/forecast-arena/backtests.html)
- **Would a better forecast change a decision?** On 320 test days, a PyTorch transformer trained from scratch had lower quantile loss than LightGBM (7.26 vs. 8.30). The two produced similar savings when used to schedule a simulated home battery. [Transformer study](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md)

I designed the benchmark and guided its implementation with AI coding agents. The LangGraph agent retrieves comparable past questions, uses read-only tools within a budget, and publishes its tool calls and forecast rationale. [Agent implementation](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/agent/graph.py) · [Repository](https://github.com/JASHD12/forecast-arena)

## DataPilot

**Can you flag a late delivery when the customer places the order?** I tested that question on 96,470 historical Olist deliveries. I excluded 2,048 orders from training because their delivery outcomes were still unknown at the cutoff.

On 19,294 later orders, logistic regression ranked late deliveries better than the random forest (**0.686 vs. 0.479 ROC-AUC**). At the tested threshold, only about **5% of its alerts** were true late deliveries. That distinction matters if someone has to follow up on every alert. [Delivery benchmark](https://github.com/JASHD12/datapilot/blob/main/docs/BENCHMARKS.md)

In the demo, train models on 1,600 orders, test them on 400 later orders, or inspect the passages behind a Llama 3.1 answer. I also compared English and Portuguese retrieval using TF-IDF, multilingual E5 embeddings and rank fusion. [Interactive studies](https://jashdeep-datapilot.pages.dev/#studies) · [Repository](https://github.com/JASHD12/datapilot)

## Engineering experience

| Team and role | Work |
| --- | --- |
| **Paytm Money** · Software Engineer<br>Jan 2025 – Sep 2026 | Built Kafka ingestion and validation for portfolio data across **5M accounts**. Made retries safe for APIs handling **50K+ mutual fund sell and switch orders a month**. |
| **MAQ Software** · Software Engineer 1<br>Nov 2023 – Nov 2024 | Automated SQL Server-to-Power BI reporting with Azure Databricks, saving **about 15 hours a week**. Built a Python and FastAPI service for a LangChain document assistant. |
| **Advantage Club** · Software Developer<br>Jul – Sep 2023 | Built React survey forms and improved responsiveness on slower devices. |
| **Advantage Club** · Software Development Intern<br>Jan – Jun 2023 | Integrated services into an HR dashboard and helped cut award email processing time by **60%**. |

**ML and data** · Python, SQL, scikit-learn, PyTorch, LightGBM, LangGraph, DuckDB and Azure Databricks.  
**Backend and deployment** · Java, Spring Boot, FastAPI, Kafka, MySQL, Redis, Docker and GitHub Actions.

## Education and achievements

**M.Sc. Data Science**, Philipps-Universität Marburg · Expected Oct 2028  
**B.E. Computer Engineering**, Thapar Institute of Engineering & Technology · 2019–2023

Codeforces Specialist, global rank **433** in Round 782 (Div. 2) · Amazon ML Summer School selection · CodeChef Data Structures and Algorithms certification · English C1 (IELTS)
