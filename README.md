# Jashdeep Singh

**Software engineer · M.Sc. Data Science student at Philipps-Universität Marburg**

I’ve spent more than three years building backend services and data pipelines. At Paytm Money, that meant writing Java and Spring Boot APIs to sync investment portfolios. At MAQ Software, I automated reporting in Azure Databricks and built a Python service for a LangChain document assistant. My own projects give people a way to replay a forecast or open the source behind an AI answer.

**Gießen, Germany** · Open to working-student and full-time roles in AI/ML, data science, data engineering, and backend development · Open to relocating within Germany  
[Email](mailto:jashdeep188@gmail.com) · English C1 (IELTS)

![Three figures from my work. Paytm Money portfolio APIs handle 100K+ syncs a month. Reporting automation at MAQ Software saved about 15 hours a week. DataPilot benchmarked 96,470 delivered orders.](assets/overview.png)

## Selected projects

### [<img src="assets/marks/forecast-arena.svg" width="26" height="26" align="absmiddle" alt="">&thinsp;Forecast Arena](https://github.com/JASHD12/forecast-arena)

Will tomorrow’s average German electricity price cross a given threshold? Forecast Arena asks baselines, classical models, and LLM agents for a probability. The benchmark also covers weather and Wikipedia traffic. It runs daily on GitHub Actions, records forecasts in a public, hash-chained ledger before their deadlines, and scores them as outcomes arrive.

- In a **365-day backtest** on German day-ahead electricity prices, the gradient-boosted model had a **Brier score of 0.1930**, compared with **0.2205** for a baseline that repeats the last observed outcome. Each replay uses only the data available at forecast time.
- A fixed evaluation set caught truncated JSON in an LLM forecaster. The **LangGraph agent** runs with explicit limits on tool calls and tokens.

I designed the benchmark and guided its implementation with AI coding agents.

[![German electricity backtest over 365 days and 2,190 questions. Brier score was 0.1930 for gradient boosting, 0.2205 for persistence, and 0.2466 for the base rate. Lower scores are better.](assets/forecast-arena-backtest.png)](https://github.com/JASHD12/forecast-arena#what-this-shows)

**[Live dashboard](https://jashd12.github.io/forecast-arena/)** · [60-second walkthrough](https://jashd12.github.io/forecast-arena/recruiters.html) · [Code tour](https://github.com/JASHD12/forecast-arena/blob/main/docs/CODE_TOUR.md)

### [<img src="assets/marks/datapilot.svg" width="26" height="26" align="absmiddle" alt="">&thinsp;DataPilot](https://github.com/JASHD12/datapilot)

DataPilot is a workbench for historical Olist e-commerce data. In the demo, you can train delivery models on a sample of orders in your browser, enter an order to get a prediction, and inspect the passages cited in Llama 3.1 answers.

- The delivery benchmark covers **96,470 delivered orders**. It holds out later orders and trains on orders whose delivery outcomes were known by the cutoff. For late-delivery prediction, logistic regression scored **0.686 ROC-AUC**, compared with **0.479** for a random forest.
- I compared word and character TF-IDF on **40,423 reviews**. For finding source passages, I tested keyword matching, multilingual E5 embeddings, and a combination of the two.

[![Late-delivery prediction on 19,294 held-out orders. Logistic regression scored 0.686 ROC-AUC, the majority baseline scored 0.500, and random forest scored 0.479. Higher scores are better.](assets/datapilot-delivery-benchmark.png)](https://github.com/JASHD12/datapilot/blob/main/docs/BENCHMARKS.md)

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

![Engineering roles by month. Advantage Club software internship from January to June 2023 and developer role from July to September 2023, MAQ Software from November 2023 to November 2024, and Paytm Money from January 2025 to September 2026.](assets/experience-timeline.png)

[<img src="https://play-lh.googleusercontent.com/PU-HJirvLDD4JkGRu17_1i2LmFS2GU1OYq-LqCPe9O7Lcx78vTCTqggyTufhRX4GUenIwutEU5DS6_rgzlDwnzI=s48" width="24" height="24" align="absmiddle" alt="Paytm Money">](https://www.paytmmoney.com/) **Paytm Money · Software Engineer** · Jan 2025 – Sep 2026  
Built Kafka ingestion and validation for portfolio data across **5M accounts** and Java/Spring Boot APIs for **100K+ monthly portfolio syncs**. Made retries idempotent in APIs handling **50K+ monthly mutual fund sell and switch orders**.

[<img src="https://upload.wikimedia.org/wikipedia/commons/5/55/MAQ_Software_logo.png" width="24" height="24" align="absmiddle" alt="MAQ Software">](https://maqsoftware.com/) **MAQ Software · Software Engineer 1** · Nov 2023 – Nov 2024  
Automated SQL Server-to-Power BI reporting with Azure Databricks, saving about **15 hours of manual work per week**. Built and tested a Python and FastAPI service for a LangChain document assistant.

[<img src="https://cdn.brandfetch.io/id6QNGxq75/w/400/h/400/theme/dark/icon.jpeg?c=1bxid64Mup7aczewSAYMX&amp;t=1776841160357" width="24" height="24" align="absmiddle" alt="Advantage Club">](https://www.advantageclub.ai/) **Advantage Club · Software Developer** · Jul 2023 – Sep 2023  
Built React survey forms and improved responsiveness on slower devices.

[<img src="https://cdn.brandfetch.io/id6QNGxq75/w/400/h/400/theme/dark/icon.jpeg?c=1bxid64Mup7aczewSAYMX&amp;t=1776841160357" width="24" height="24" align="absmiddle" alt="Advantage Club">](https://www.advantageclub.ai/) **Advantage Club · Software Development Intern** · Jan 2023 – Jun 2023  
Integrated services into an HR dashboard and helped cut award email processing time by **60%**.

## Education and achievements

- [<img src="https://www.uni-marburg.de/favicon.ico" width="24" height="24" align="absmiddle" alt="Philipps-Universität Marburg">](https://www.uni-marburg.de/) **M.Sc. Data Science**, Philipps-Universität Marburg · Expected October 2028
- [<img src="https://thapar.edu/images/logo.png" height="21" align="absmiddle" alt="Thapar Institute of Engineering &amp; Technology">](https://www.thapar.edu/) **B.E. Computer Engineering**, Thapar Institute of Engineering & Technology · 2019–2023
- **Codeforces Specialist** · Global rank 433, Round 782 (Div. 2)
- Selected for Amazon ML Summer School
- CodeChef Data Structures and Algorithms certification
