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

## Experience

**Paytm Money · Software Engineer** · Jan 2025 – Sep 2026  
Built Kafka ingestion and validation for portfolio data across **5M accounts** and Java/Spring Boot APIs for **100K+ monthly portfolio syncs**. Made retries idempotent in APIs handling **50K+ monthly mutual fund sell and switch orders**.

**MAQ Software · Software Engineer 1** · Nov 2023 – Nov 2024  
Automated SQL Server-to-Power BI reporting with Azure Databricks, saving about **15 hours of manual work per week**. Built and tested a Python and FastAPI service for a LangChain document assistant.

**Advantage Club · Software Developer** · Jul 2023 – Sep 2023  
Built React survey forms and improved responsiveness on slower devices.

**Advantage Club · Software Development Intern** · Jan 2023 – Jun 2023  
Integrated services into an HR dashboard and helped cut award email processing time by **60%**.

## Technical skills

| Area | Tools and methods |
| --- | --- |
| Programming and backend | Python, Java, C++, Spring Boot, FastAPI, REST APIs, MySQL, Redis, Kafka |
| Data and ML | SQL, Azure Databricks, Power BI, scikit-learn, LightGBM, PyTorch, time-series backtesting, calibration |
| LLM applications | LangChain, LangGraph, retrieval-augmented generation, LLM evaluation, QLoRA |
| Testing and delivery | Git, GitHub Actions, Docker, Linux, Kubernetes manifest checks, API smoke tests |

## Education and achievements

- **M.Sc. Data Science**, Philipps-Universität Marburg · Expected October 2028
- **B.E. Computer Engineering**, Thapar Institute of Engineering & Technology · 2019–2023
- **Codeforces Specialist** · Global rank 433, Round 782 (Div. 2)
- Selected for Amazon ML Summer School
- CodeChef Data Structures and Algorithms certification
