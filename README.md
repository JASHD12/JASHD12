# Forecasting and LLM evaluation

I’m **Jashdeep Singh**, a software engineer and M.Sc. Data Science student at Philipps-Universität Marburg. At Paytm Money, I built APIs for **100K+ portfolio syncs a month**.

**Open to AI/ML and data science roles** · Working student or full-time · Gießen, Germany · [Email me](mailto:jashdeep188@gmail.com)

<a href="https://jashd12.github.io/forecast-arena/"><img src="assets/forecast-project.svg" width="322" alt="Explore Forecast Arena. In a 365-day electricity backtest, gradient boosting scored 0.1930 Brier loss against 0.2205 for the last-outcome baseline."></a>
<a href="https://jashdeep-datapilot.pages.dev/#models"><img src="assets/delivery-project.svg" width="322" alt="Train a model in DataPilot. On 19,294 held-out orders, logistic regression scored 0.686 ROC-AUC against 0.479 for the random forest."></a>

## Forecast Arena

**How likely is a spike in tomorrow’s electricity price?** For delivery on 7 December 2026, the question was whether the German day-ahead average would exceed €239/MWh. The gradient-boosted model gave it **86%**. The tool-using agent gave it **60%**. Both forecasts were locked before the result came in at **€352.60/MWh**. [Replay this forecast](https://jashd12.github.io/forecast-arena/questions/power-mean_gt-DE_LU-2026-12-07-v2.html)

I designed the benchmark and guided its implementation with AI coding agents. It runs daily across five topics. The power model turns 28 days of price history into calibrated probabilities. The LangGraph agent can retrieve earlier questions and consult tools within a fixed budget. [Power model](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/forecasters/ml_power.py) · [Agent code](https://github.com/JASHD12/forecast-arena/blob/main/src/arena/agent/graph.py)

On 320 test days, a PyTorch transformer trained from scratch had lower quantile loss than LightGBM (**7.26 vs. 8.30**). When each model scheduled a simulated home battery, their estimated annual savings were within about **€1** of each other. [Transformer study](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md) · [Live leaderboard](https://jashd12.github.io/forecast-arena/leaderboard.html)

## DataPilot

**Would you act on a late-delivery alert?** I tested delivery models on **96,470 historical Olist orders** using order value, freight cost, item count and the promised delivery window. I excluded 2,048 training orders whose outcomes were still unknown at the cutoff.

On later orders, logistic regression detected **87% of late deliveries**. At that same threshold, only **5 in 100 alerts** were true late deliveries. For a team calling customers, the second number matters as much as the first. [Full benchmark](https://github.com/JASHD12/datapilot/blob/main/docs/BENCHMARKS.md) · [Training code](https://github.com/JASHD12/datapilot/blob/main/src/datapilot/ml.py)

The browser demo lets you fit models on 1,600 orders and test them on 400 later orders. The research workspace lets you inspect the passages behind Llama 3.1 answers. A retrieval study compares keyword matching, multilingual embeddings and a combination of both. [Explore the studies](https://jashdeep-datapilot.pages.dev/#studies) · [Repository](https://github.com/JASHD12/datapilot)

## Engineering experience

**Paytm Money · Software Engineer** · Jan 2025 – Sep 2026  
Built Kafka ingestion and validation for portfolio data across **5M accounts**. Made Java and Spring Boot order APIs safe to retry across **50K+ monthly mutual fund sell and switch orders**.

**MAQ Software · Software Engineer 1** · Nov 2023 – Nov 2024  
Automated reporting from SQL Server to Power BI with Azure Databricks, saving **about 15 hours a week**. Built and tested the Python and FastAPI service behind a LangChain document assistant.

**Advantage Club · Software Developer** · Jul – Sep 2023  
Built React survey forms for slower devices. Earlier, as a **Software Development Intern** (Jan – Jun 2023), I integrated HR dashboard services and helped cut award email processing time by **60%**.

## Education and tools

**M.Sc. Data Science**, Philipps-Universität Marburg · Expected Oct 2028  
**B.E. Computer Engineering**, Thapar Institute of Engineering & Technology · 2019–2023

**ML and data** · Python, SQL, scikit-learn, PyTorch, LightGBM, LangGraph, DuckDB, Azure Databricks  
**Backend and deployment** · Java, Spring Boot, FastAPI, Kafka, MySQL, Redis, Docker, GitHub Actions

Codeforces Specialist · Global rank **433** in Round 782 (Div. 2) · Amazon ML Summer School selection · CodeChef Data Structures and Algorithms certification · English C1 (IELTS)
