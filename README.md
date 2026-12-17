<img src="assets/jashdeep-singh.svg" width="100%" alt="Jashdeep Singh · Software Engineer · Backend systems and applied AI">

I build backend services in **Java and Go** and evaluate ML models in **Python**. At Paytm Money, I made APIs safe to retry for **50,000+ mutual fund orders a month**.

**3+ years of experience** · Open to **full-time roles in India and Germany** across software engineering, applied AI, machine learning and data science.

[DataPilot tour](https://jash700-datapilot-api.hf.space/?tour=1) · [Live forecasts](https://jashd12.github.io/forecast-arena/) · [Email me](mailto:jashdeep188@gmail.com) · [Hugging Face](https://huggingface.co/Jash700)

## Live projects

<p align="center">
  <a href="https://jash700-datapilot-api.hf.space/?tour=1"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/delivery-dark.svg">
    <img src="assets/delivery-light.svg" width="344" alt="Try DataPilot. Among 400 past orders, reviewing the 40 shortest delivery promises found 6 of 11 late orders. Logistic regression found 1."></picture></a>
  <a href="https://jashd12.github.io/forecast-arena/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/power-dark.svg">
    <img src="assets/power-light.svg" width="344" alt="Open Forecast Arena. On 276 replayed German electricity questions, Brier scores were 0.1663 for boosted trees, 0.2378 for QLoRA-tuned Qwen and 0.2486 for base Qwen. Lower is better."></picture></a>
</p>

### [DataPilot](https://github.com/JASHD12/datapilot) · Which orders should a team review first?

[Try the analyst](https://jash700-datapilot-api.hf.space/#analyst) and raise the review limit from 40 to 80. Sorting by shortest delivery promise finds just **one more late order**. Inspect the SQL behind the count. The 11 late cases are too few to declare a winner.

I kept the rules-based planner after it matched **270 of 300** synthetic test plans. LoRA-tuned Qwen2.5-0.5B matched **185** under a strict JSON prompt. [Read the experiment](https://github.com/JASHD12/datapilot/blob/main/docs/PLANNER_MODEL.md)

[FastAPI docs](https://jash700-datapilot-api.hf.space/docs) · [Hybrid retrieval](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/src/datapilot/analyst/retrieval.py#L124-L140) · [DuckDB query checks](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/src/datapilot/agent/sql_guard.py#L43-L89) · [API parity test](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/tests/test_serving.py#L186-L227)

### [Forecast Arena](https://github.com/JASHD12/forecast-arena) · Do better forecasts lead to better decisions?

[Follow the live benchmark](https://jashd12.github.io/forecast-arena/) as models make predictions before the outcomes are known. I set the [comparison rules](https://github.com/JASHD12/forecast-arena/blob/main/lab/prereg/live-readout-r1.md) in advance. The chart above shows a separate [replay of German electricity questions](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/qlora-r1.md).

In a [320-day battery simulation](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md), a PyTorch transformer reduced quantile loss from **8.30 to 7.26** compared with LightGBM. Estimated annual savings differed by **about €1**, with no clear advantage for either model.

[Forecast dataset](https://huggingface.co/datasets/Jash700/forecast-arena) · [Paired scoring](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/src/arena/scoring/stats.py#L39-L77) · [Ledger verification](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/src/arena/ledger/verify.py#L78-L135) · [Tamper tests](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/tests/unit/test_properties.py#L67-L97)

<details>
<summary>My role and how I used AI coding tools</summary>

I defined the questions, chose the baselines and reviewed the results. For [Forecast Arena](https://github.com/JASHD12/forecast-arena/blob/main/docs/HOW_THIS_WAS_BUILT.md), I wrote the specification and evaluation rules. Coding agents wrote the implementation, tests, workflows and documentation. AI tools also assisted with DataPilot’s code, evaluation examples, tests and documentation.

</details>

## Industry experience

**Paytm Money · Software Engineer** &nbsp; Jan 2025 – Sep 2026

- Built Spring Boot and Go services for **100,000+ monthly portfolio syncs**, backed by PostgreSQL and Redis.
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
