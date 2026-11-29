# Jashdeep Singh

**Software engineer · M.Sc. Data Science student**

I’ve spent more than three years building backend services and data pipelines. I’m now using that experience to build forecasting and language-model tools. I like being able to trace a result back to the data and give someone else a way to check it.

**Gießen, Germany** · Open to working-student and full-time roles in AI/ML, data science, data engineering, and backend development · Open to relocating within Germany  
[Email](mailto:jashdeep188@gmail.com) · English C1 (IELTS)

## Selected projects

### [Forecast Arena](https://github.com/JASHD12/forecast-arena)

Can an LLM agent beat a classical forecasting model? Forecast Arena puts them on the same questions about tomorrow, from German electricity prices to weather and Wikipedia attention. It records each forecast in a public, hash-chained ledger before the question closes and scores it when the outcome arrives.

- On a **365-day German electricity backtest**, the gradient-boosted model scored **0.1930 Brier**. The persistence baseline, which carries forward the last observed outcome, scored **0.2205**. Lower scores are better.
- The data pipeline limits each model to information available at forecast time. Scheduled GitHub Actions run the forecasts and update the dashboard.
- A fixed evaluation set caught truncated JSON in an LLM forecaster. I used LangGraph for agent experiments and set daily token caps.

I designed the benchmark and directed the implementation with AI coding agents.

**[Live dashboard](https://jashd12.github.io/forecast-arena/)** · [60-second walkthrough](https://jashd12.github.io/forecast-arena/recruiters.html) · [Code tour](https://github.com/JASHD12/forecast-arena/blob/main/docs/CODE_TOUR.md)

### [DataPilot](https://github.com/JASHD12/datapilot)

A workbench for exploring historical e-commerce data, trying delivery prediction models in the browser, and following generated answers back to their sources.

- Evaluated delivery models on **96,470 delivered orders** from the Olist dataset. The holdout uses later orders, and training only uses labels that were available before the cutoff.
- Compared word and character TF-IDF on **40,423 reviews** and tested multilingual retrieval using lexical search, E5 embeddings, and reciprocal rank fusion.

**[Live demo](https://jashdeep-datapilot.pages.dev/)** · [Delivery benchmark](https://github.com/JASHD12/datapilot/blob/main/docs/BENCHMARKS.md) · [Research studies](https://github.com/JASHD12/datapilot#research-studies)

## Technical skills

**AI and language models**  
![LangGraph](https://img.shields.io/badge/LangGraph-503569?style=flat-square&logo=langgraph&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-503569?style=flat-square&logo=langchain&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-503569?style=flat-square&logo=claude&logoColor=white)  
Retrieval-augmented generation, tool use, LLM evaluation, and QLoRA experiments. [Agent code](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/agent/graph.py)

**Machine learning and data science**  
![Python](https://img.shields.io/badge/Python-205354?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-205354?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-205354?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-205354?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-205354?style=flat-square&logo=pytorch&logoColor=white)  
Time-series backtesting, probability calibration, and model comparison. [DataPilot benchmarks](https://github.com/JASHD12/datapilot/blob/main/docs/BENCHMARKS.md)

**Data engineering**  
![SQL](https://img.shields.io/badge/SQL-244871?style=flat-square) ![DuckDB](https://img.shields.io/badge/DuckDB-244871?style=flat-square&logo=duckdb&logoColor=white) ![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-244871?style=flat-square&logo=apachekafka&logoColor=white) ![Azure Databricks](https://img.shields.io/badge/Azure%20Databricks-244871?style=flat-square&logo=databricks&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-244871?style=flat-square)  
SQL analysis, ingestion pipelines, and reporting. [Forecast Arena SQL queries](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/analytics/sql.py)

**Software engineering**  
![Java](https://img.shields.io/badge/Java-3C4858?style=flat-square) ![C++](https://img.shields.io/badge/C%2B%2B-3C4858?style=flat-square&logo=cplusplus&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3C4858?style=flat-square&logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-3C4858?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-3C4858?style=flat-square&logo=react&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-3C4858?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-3C4858?style=flat-square&logo=githubactions&logoColor=white)  
REST APIs, MySQL, Redis, Git, Linux, Kubernetes manifest checks, and API smoke tests.

## Experience

**Paytm Money · Software Engineer** · Jan 2025 – Sep 2026  
Built Kafka ingestion and validation for portfolio data across **5M accounts** and Java/Spring Boot APIs for **100K+ monthly portfolio syncs**. Made retries idempotent in APIs handling **50K+ monthly mutual fund sell and switch orders**.

**MAQ Software · Software Engineer 1** · Nov 2023 – Nov 2024  
Automated SQL Server-to-Power BI reporting with Azure Databricks, saving about **15 hours of manual work per week**. Built and tested a Python and FastAPI service for a LangChain document assistant.

**Advantage Club · Software Developer** · Jul 2023 – Sep 2023  
Built React survey forms and improved responsiveness on slower devices.

**Advantage Club · Software Development Intern** · Jan 2023 – Jun 2023  
Integrated services into an HR dashboard and helped cut award email processing time by **60%**.

## Education and achievements

- **M.Sc. Data Science**, Philipps-Universität Marburg · Expected October 2028
- **B.E. Computer Engineering**, Thapar Institute of Engineering & Technology · 2019–2023
- **Codeforces Specialist** · Global rank 433, Round 782 (Div. 2)
- Selected for Amazon ML Summer School
- CodeChef Data Structures and Algorithms certification
