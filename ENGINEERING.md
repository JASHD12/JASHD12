# Engineering notes

[← Jashdeep Singh](https://github.com/JASHD12) &nbsp; · &nbsp; [OnceCall](#oncecall) &nbsp; · &nbsp; [DataPilot](#datapilot) &nbsp; · &nbsp; [Forecast Arena](#forecast-arena) &nbsp; · &nbsp; [Experience](#industry-experience)

A successful tool call can hide a duplicate payment. A more accurate forecast can leave savings unchanged. These projects compare what the model reports with what actually happens.

## OnceCall

**Can an AI agent safely retry a payment after a timeout?** In the [interactive demo](https://jashd12.github.io/oncecall/), a simulated bank processes the payment but loses the reply. The agent tries again and reports success. The [recorded trace](https://jashd12.github.io/oncecall/trace/?id=rec-pay_invoice-lost_response-keys-none) shows **two payments**.

When the bank supports idempotency keys, the proxy reuses the same key on retry. The bank recognises the request and records **one payment**. If the bank has neither keys nor a way to look up a payment, the proxy holds the request for human review.

| Evidence | What it shows |
|---|---|
| [MCP server audit](https://github.com/JASHD12/oncecall/blob/main/docs/AUDIT.md) | Retrying after a lost response repeated the action in **15 of 50** write-tool cases across 13 servers. This is a fault-injection test. |
| [Model evaluation](https://github.com/JASHD12/oncecall/blob/main/docs/REPLICATION.md) | **1 repeat in 768** benchmark episodes. In 380 of 381 ambiguous cases where the server ignored keys, the model checked the result and avoided resending. The run gives little evidence about how much the proxy helps. |
| [Retry matching experiment](https://github.com/JASHD12/oncecall/blob/main/docs/REPHRASE.md) | All 255 observed retries used identical arguments. Matching by word overlap would have held 24 of 501 distinct test pairs. The feature stayed out. |

### How can a duplicate still count as a success?

[Open the one episode that passed with a repeat](https://jashd12.github.io/oncecall/explore/?repeated=yes&success=yes). The simulated service sent an email, then returned an error. The agent sent the email again. That satisfied the task’s goal of sending the message. A separate count of sends revealed the duplicate.

[My contribution and engineering decisions](https://jashd12.github.io/oncecall/review/#contribution) · [Proxy tests](https://github.com/JASHD12/oncecall/blob/main/tests/test_proxy.py) · [Source code](https://github.com/JASHD12/oncecall)

## DataPilot

**A delivery analyst for comparing review queues.** Change the number of orders a team can review and inspect the SQL behind the answer.

[Open the guided tour](https://jash700-datapilot-api.hf.space/?tour=1) &nbsp; · &nbsp; [Repository](https://github.com/JASHD12/datapilot) &nbsp; · &nbsp; [API reference](https://jash700-datapilot-api.hf.space/docs)

### What did 40 extra checks buy?

Only 11 of the 400 historical orders arrived late. I compared four ways of choosing orders to review. Here are two of them.

| How the orders were ranked | Late orders found in 40 checks | Late orders found in 80 checks |
|---|---:|---:|
| Shortest promised delivery time first | 6 | 7 |
| Logistic regression | 1 | 2 |

Doubling the review limit caught **one additional late order** in either queue. The sample is too small to pick a reliable winner. It also cannot tell us whether reviewing an order prevents a delay.

[Try the analyst](https://jash700-datapilot-api.hf.space/#analyst), move the review limit from 40 to 80 and open the SQL trace.

### Why keep the rules-based planner?

I tested whether a fine-tuned model could choose the right tool and arguments. On 300 synthetic questions, rules matched **270** expected plans. LoRA-tuned Qwen2.5-0.5B matched **185** under a strict JSON prompt. The public demo uses rules. The [experiment report](https://github.com/JASHD12/datapilot/blob/main/docs/PLANNER_MODEL.md) breaks down formatting errors and incorrect decisions.

| Component | What to look for |
|---|---|
| [Hybrid search](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/src/datapilot/analyst/retrieval.py#L124-L140) | How keyword and semantic rankings combine before the top passages are selected. |
| [SQL checks](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/src/datapilot/agent/sql_guard.py#L43-L89) | How DuckDB queries are checked for allowed tables and bounded results. |
| [Prediction tests](https://github.com/JASHD12/datapilot/blob/82d5e0609f1131adc7121bab560bb6337a06b0e1/tests/test_serving.py#L186-L227) | How the API and browser predictions are compared across all 400 sampled orders. |

## Forecast Arena

**A live benchmark for forecasts made before outcomes are known.** I specified the [comparison rules](https://github.com/JASHD12/forecast-arena/blob/main/lab/prereg/live-readout-r1.md) in advance. The replay and simulation below are separate offline studies.

[Open the dashboard](https://jashd12.github.io/forecast-arena/) &nbsp; · &nbsp; [Repository](https://github.com/JASHD12/forecast-arena) &nbsp; · &nbsp; [Forecast data](https://huggingface.co/datasets/Jash700/forecast-arena)

### How much did tuning help?

On [276 historical electricity questions](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/qlora-r1.md), fine-tuning improved Qwen’s Brier score. Boosted trees still had the lowest error. Lower scores mean the probabilities were closer to the outcomes.

| Model | Brier score |
|---|---:|
| Boosted trees | **0.1663** |
| Qwen2.5-1.5B with QLoRA | 0.2378 |
| Base Qwen2.5-1.5B | 0.2486 |

### Did a better forecast save more money?

In a separate [battery study](https://github.com/JASHD12/forecast-arena/blob/main/docs/lab/tsfm-own-r1.md), a PyTorch transformer reduced quantile loss from 8.30 to 7.26 compared with LightGBM across 320 test days. Estimated annual savings differed by **about €1**. The simulation found no clear financial advantage for either model.

| Component | What to look for |
|---|---|
| [Paired scoring](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/src/arena/scoring/stats.py#L39-L77) | How the benchmark compares models on the same questions and resamples entire days. |
| [Record verification](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/src/arena/ledger/verify.py#L78-L135) | How it checks submission deadlines and the chain of daily records. |
| [Integrity tests](https://github.com/JASHD12/forecast-arena/blob/33bc480173311ae7dad398bce87d8b6b0bf3f1c6/tests/unit/test_properties.py#L67-L97) | What happens when a sealed record changes or a forecast arrives late. |

## My role

I set and reviewed the plan and task list for OnceCall. For [Forecast Arena](https://github.com/JASHD12/forecast-arena/blob/main/docs/HOW_THIS_WAS_BUILT.md), I wrote the specification and evaluation rules. Coding agents wrote the code, tests and documentation for both projects and the workflows for Forecast Arena.

For DataPilot, I chose the baselines and reviewed the results. AI tools assisted with the code, evaluation examples, tests and documentation.

## Industry experience

### Paytm Money

**Software Engineer** · Jan 2025 – Sep 2026

- Made mutual fund order APIs safe to retry for 50,000+ orders per month.
- Built Java and Spring Boot APIs for 100,000+ monthly portfolio syncs, with Redis caching.
- Validated Kafka events for five million accounts. Ran services on AWS EKS and handled incidents and rollbacks.
- Built a text-to-SQL service used by two internal teams.

### MAQ Software

**Software Engineer 1** · Nov 2023 – Nov 2024

- Shipped a FastAPI and LangChain assistant that cited source passages.
- Added regression tests in CI for a separate tool-calling agent.
- Automated reporting with PySpark on Azure Databricks, saving about 15 hours a week.

### Advantage Club

**Intern, then Software Developer** · Jan – Sep 2023

- Cut award email processing time by 60% during my internship.
- Joined full-time and built survey forms in React.
