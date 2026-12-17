<img src="assets/jashdeep-singh.svg" width="100%" alt="Jashdeep Singh · Software Engineer · Backend systems and applied AI">

I build backend services in **Java and Go** and evaluate ML models in **Python**. At Paytm Money, I made APIs safe to retry for **50,000+ mutual fund orders a month**.

**3+ years of experience** · Open to **full-time roles in India and Germany** across software engineering, applied AI, machine learning and data science.

[Email me](mailto:jashdeep188@gmail.com) · [Hugging Face](https://huggingface.co/Jash700)

## Live projects

<p align="center">
  <a href="https://jash700-datapilot-api.hf.space/?tour=1"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-review-dark.svg">
    <img src="assets/delivery-review-light.svg" width="344" alt="Open the DataPilot tour. Among 400 past orders, reviewing the 40 shortest delivery promises found 6 of 11 late orders. Logistic regression found 1."></picture></a>
  <a href="https://jashd12.github.io/forecast-arena/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/power-dark.svg">
    <img src="assets/power-light.svg" width="344" alt="Open the Forecast Arena dashboard. On 276 replayed German electricity questions, Brier scores were 0.1663 for boosted trees, 0.2378 for QLoRA-tuned Qwen and 0.2486 for base Qwen. Lower is better."></picture></a>
</p>

### DataPilot

I compared four ways to spot late deliveries. Starting with the tightest deadlines, I found 6 late orders in 40 checks. Expanding the review to 80 orders uncovered **just one more**.

<details>
<summary>DataPilot code and experiments</summary>

[Try the analyst](https://jash700-datapilot-api.hf.space/#analyst) and change the review limit from 40 to 80. You can inspect the SQL behind each count. Only 11 of the 400 orders arrived late, so this sample is too small to pick a reliable winner.

**Why I kept the rules-based planner**

On 300 synthetic questions, the rules matched 270 expected plans. LoRA-tuned Qwen2.5-0.5B matched 185 with a strict JSON prompt. The [experiment report](https://github.com/JASHD12/datapilot/blob/main/docs/PLANNER_MODEL.md) covers the mistakes and trade-offs.

- [Source code](https://github.com/JASHD12/datapilot) for the delivery analyst
- [API reference](https://jash700-datapilot-api.hf.space/docs) with interactive examples
- [Search](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/src/datapilot/analyst/retrieval.py#L124-L140) combines keyword and semantic results
- [SQL checks](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/src/datapilot/agent/sql_guard.py#L43-L89) restrict tables and limit results
- [Prediction tests](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/tests/test_serving.py#L186-L227) compare the API and browser across all 400 orders

</details>

### Forecast Arena

I designed a live benchmark that records predictions before the results come in. In a separate battery simulation, better forecasts changed estimated annual savings by **about €1**.

<details>
<summary>Forecast Arena code and experiments</summary>

**What improved in the simulation?**

Over 320 test days, a PyTorch transformer reduced quantile loss from 8.30 to 7.26 compared with LightGBM. The [battery study](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md) found no clear difference in savings.

**How the forecasts are evaluated**

The chart above compares models on [276 historical electricity questions](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/qlora-r1.md). For the live benchmark, I set the [comparison rules](https://github.com/JASHD12/forecast-arena/blob/main/lab/prereg/live-readout-r1.md) before the outcomes were known.

- [Source code](https://github.com/JASHD12/forecast-arena) for the live benchmark
- [Forecast data](https://huggingface.co/datasets/Jash700/forecast-arena) on Hugging Face
- [Scoring](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/src/arena/scoring/stats.py#L39-L77) compares models on the same questions
- [Verification](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/src/arena/ledger/verify.py#L78-L135) checks forecast deadlines and the chain of daily records
- [Tests](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/tests/unit/test_properties.py#L67-L97) detect changes to sealed forecasts

</details>

<details>
<summary>My role and how I used AI coding tools</summary>

I defined the questions, chose the baselines and reviewed the results. For [Forecast Arena](https://github.com/JASHD12/forecast-arena/blob/main/docs/HOW_THIS_WAS_BUILT.md), I wrote the specification and evaluation rules. Coding agents wrote the implementation, tests, workflows and documentation. AI tools also assisted with DataPilot’s code, evaluation examples, tests and documentation.

</details>

## Industry experience

**Paytm Money · Software Engineer** &nbsp; Jan 2025 – Sep 2026

- Built Java and Spring Boot APIs for **100,000+ monthly portfolio syncs**, with Redis caching.
- Validated Kafka events for five million accounts, ran services on AWS EKS and handled incidents and rollbacks.
- Built a text-to-SQL service used by two internal teams.

**MAQ Software · Software Engineer 1** &nbsp; Nov 2023 – Nov 2024

- Shipped a FastAPI and LangChain assistant that cited source passages. Added regression tests in CI for a separate tool-calling agent.
- Automated reporting with PySpark on Azure Databricks, saving **about 15 hours a week**.

**Advantage Club · Software Developer** &nbsp; Jan – Sep 2023

- Cut award email processing time by **60%** during my internship. I then joined full-time and built survey forms in React.

## Background

**B.E. in Computer Engineering** · Thapar Institute of Engineering & Technology<br>
Codeforces Specialist · Selected for Amazon ML Summer School<br>
English C1 · Hindi native · German A1, learning
