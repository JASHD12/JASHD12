# Jashdeep Singh

**Software Engineer · Backend Systems & Applied AI**

I build backend services in Java and Go and use Python to train and evaluate ML models. I have 3+ years of experience across fintech, enterprise AI and SaaS.

At **Paytm Money**, I owned services handling **100,000+ portfolio syncs a month** and made order APIs safe to retry for **50,000+ monthly orders**.

I'm looking for **full-time roles in India and Germany** in software engineering, AI, ML and data science.

[Email me](mailto:jashdeep188@gmail.com) · [Hugging Face](https://huggingface.co/Jash700)

## Selected projects

<p align="center">
  <a href="https://jash700-datapilot-api.hf.space/#analyst"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/datapilot-dark.svg">
    <img src="assets/datapilot-light.svg" width="345" alt="Try DataPilot. Rules matched 270 of 300 synthetic plans. Under a strict JSON prompt, Qwen2.5-0.5B matched 185 with LoRA and 0 without."></picture></a>
  <a href="https://jashd12.github.io/forecast-arena/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/forecast-arena-dark.svg">
    <img src="assets/forecast-arena-light.svg" width="345" alt="Explore Forecast Arena. On 276 replayed electricity questions, Brier scores were 0.2486 for Qwen, 0.2378 after QLoRA and 0.1663 for gradient boosting. Lower is better."></picture></a>
</p>

### [DataPilot](https://github.com/JASHD12/datapilot) · AI for delivery operations

**Which 40 of 400 orders would you review first?** Change the review limit, compare how many late orders each strategy finds and inspect the DuckDB query behind an answer.

I kept the rules-based planner as the default after testing whether fine-tuned Qwen could select the right tools and arguments under a strict JSON prompt.

`Python` `FastAPI` `LangGraph` `DuckDB` `ONNX`

[Try the analyst](https://jash700-datapilot-api.hf.space/#analyst) · [Guided tour](https://jash700-datapilot-api.hf.space/?tour=1) · [API docs](https://jash700-datapilot-api.hf.space/docs)

### [Forecast Arena](https://github.com/JASHD12/forecast-arena) · Forecasting and model evaluation

**Can an AI agent beat a classical model on tomorrow's events?** Each day, Forecast Arena records predictions in a public log before results arrive. It scores models on shared questions about electricity prices, weather and other public data.

In a separate [replay of German electricity questions](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/qlora-r1.md), QLoRA improved Qwen2.5-1.5B's probability forecasts. Gradient boosting still had the lowest error of the three models shown above.

`PyTorch` `LightGBM` `QLoRA` `LangGraph` `MCP`

[Live benchmark](https://jashd12.github.io/forecast-arena/) · [Dataset](https://huggingface.co/datasets/Jash700/forecast-arena) · [Interactive Space](https://huggingface.co/spaces/Jash700/forecast-arena)

## Engineering decisions

| Question | What the evidence shows |
| --- | --- |
| [When should an analyst use rules?](https://github.com/JASHD12/datapilot/blob/main/docs/PLANNER_MODEL.md) | Rules matched **270 of 300** synthetic plans, compared with **185** for LoRA-tuned Qwen2.5-0.5B. The evaluation also tracks inappropriate tool calls. |
| [Did better forecasts save money?](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md) | Over 320 test days, a transformer reduced quantile loss relative to LightGBM, yet estimated annual savings in a battery simulation differed by **about €1**. |
| [How do I compare forecasters fairly?](https://github.com/JASHD12/forecast-arena/blob/main/lab/prereg/live-readout-r1.md) | I specified the evaluation windows, shared questions and statistical tests before the first formal comparison. |

## Industry experience

**Paytm Money · Software Engineer**<br>
Jan 2025 – Sep 2026

- Built Spring Boot and Go services backed by PostgreSQL and Redis. My Kafka consumers validated events for **5 million accounts**.
- Built text-to-SQL tools for two teams and exposed internal APIs to AI agents through MCP servers with caching and fallback.
- Deployed services on AWS EKS and handled monitoring, on-call incidents and rollbacks.

**MAQ Software · Software Engineer 1**<br>
Nov 2023 – Nov 2024

- Shipped a chatbot that cited its sources and added a 30-question evaluation to CI to catch regressions in a tool-calling agent.
- Delivered 5+ ML models using PyTorch and Hugging Face. Automated reporting with PySpark on Azure Databricks, saving **15 hours a week**.

**Advantage Club · Software Developer**<br>
Jan 2023 – Sep 2023 · Internship followed by full-time employment

- Automated award email processing with Python and React, cutting processing time by **60%**.

## Background

**B.E. in Computer Engineering** · Thapar Institute of Engineering & Technology<br>
Codeforces Specialist · Selected for Amazon ML Summer School<br>
English C1 · Hindi native · German A1, learning

<details>
<summary>How I build and evaluate my projects</summary>

I define the requirements, design experiments and review changes. For Forecast Arena, I wrote the specification and evaluation rules. AI coding agents wrote the implementation, tests and documentation. I publish the results and limitations, including cases where a simpler model performed better.

[How Forecast Arena was built](https://github.com/JASHD12/forecast-arena/blob/main/docs/HOW_THIS_WAS_BUILT.md)

</details>
