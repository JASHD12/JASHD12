# Engineering notes

[← Jashdeep Singh](https://github.com/JASHD12) · [OnceCall](#oncecall) · [Forecast Arena](#forecast-arena) · [DataPilot](#datapilot) · [Song Next Door](#song-next-door) · [My role](#my-role) · [Experience](#industry-experience)

A successful retry can pay the same invoice twice. A better forecast can leave savings almost unchanged. In each project, I compare a system with a simpler alternative and check what the result means for the person using it.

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

## Song Next Door

**Can listening patterns predict the next song better than sticking with the same singer?** [Pick a song](https://listen.song-nextdoor.workers.dev/) to see five suggestions. Tap a reason to see what connected two songs.

### How often was the next song in the top five?

| Method | Hit rate in the offline test |
|---|---:|
| Song Next Door | **12.8%** |
| Popular songs by the same singer | 5.0% |
| Popular songs in the same language | 1.8% |

The [held-out test](https://github.com/JASHD12/song-next-door/blob/47805837bc443c03646570ad523ead69ca5438f2/docs/RESULTS.md#L5-L27) covered **262 listeners** whose plays were excluded from training. Of 13,986 predictions, **6,535** qualified for this comparison because both songs were in the 12,000-song Indian catalogue. Each listener counted equally.

The lead over the same-singer baseline was **7.8 percentage points** (95% interval, 5.7 to 10.1). The test measured next plays. Listener satisfaction and performance on the expanded catalogue remain open questions.

### Why did this song come up?

Python counts how many different listeners played two songs within five tracks of each other in one visit. A shared film, singer or language helps when plays are scarce. TypeScript ranks candidates in the browser using the last five picks or likes, giving recent choices more weight.

A label like “often played together” requires evidence from at least three listeners. One of the five suggestions comes from a random draw of popular songs in the same language and carries its own label.

| Implementation | What to check |
|---|---|
| [Song pairs](https://github.com/JASHD12/song-next-door/blob/47805837bc443c03646570ad523ead69ca5438f2/engine/nextsong/score.py#L33-L68) | How the distance between plays changes the weight of a pair. |
| [Browser ranking](https://github.com/JASHD12/song-next-door/blob/47805837bc443c03646570ad523ead69ca5438f2/site/src/rank.ts#L146-L185) | How the strongest contribution to a score determines the reason shown. |
| [Parity tests](https://github.com/JASHD12/song-next-door/blob/47805837bc443c03646570ad523ead69ca5438f2/site/test/check.spec.ts#L39-L64) | How the browser’s picks and reasons are checked against Python on 1,110 fixed examples. |

[Source code](https://github.com/JASHD12/song-next-door) · [Full experiment report](https://github.com/JASHD12/song-next-door/blob/main/docs/RESULTS.md)

## My role

I set and reviewed the plan and task list for OnceCall. For [Forecast Arena](https://github.com/JASHD12/forecast-arena/blob/main/docs/HOW_THIS_WAS_BUILT.md), I wrote the specification and evaluation rules. Coding agents wrote the code, tests and documentation for both projects and the workflows for Forecast Arena.

For DataPilot, I chose the baselines and reviewed the results. AI tools assisted with the code, evaluation examples, tests and documentation.

For Song Next Door, I set the goal and the recommendation rules, then tried each version. An AI coding agent wrote the code.

## Industry experience

### Paytm Money

**Software Engineer** · Jan 2025 – Sep 2026 · India

#### Applied AI and machine learning

- Built an English and Hindi voice agent for order and portfolio questions. In a busy month, it handled **5,000+ conversations**, about three quarters without human help.
- Cut the wait for a data query from a few hours to **under a minute** for two teams with a text-to-SQL service. After I added table descriptions and example queries, the service answered about 9 in 10 questions correctly, up from about 7 in 10.
- Reduced **cost per LLM call by about 25%** by caching responses and using a smaller, distilled model. I tested it on new examples before switching.
- Used a machine learning model to rank fund and stock recommendations. In an A/B test, **about 10% more users** opened or chose a recommendation.

#### Backend and cloud engineering

- Built Java and Spring Boot APIs for **100,000+ portfolio syncs a month**. Moving reconciliation into the background made requests faster.
- Made sell and switch orders safe to retry after timeouts using idempotency keys in MySQL. The APIs handled **50,000+ orders a month**.
- Cut the time to find the cause of an incident from **about an hour to minutes** with tracing, dashboards and grouped alerts.
- Automated Kubernetes deployments on AWS EKS with Jenkins and Argo CD. Each release reached a few pods first, then the rest.

### MAQ Software

**Software Engineer 1** · Nov 2023 – Nov 2024 · India

- Built a demand forecast for a US client with **about 25% lower error** than the client’s previous method.
- Clients waited up to an hour for an analyst. I built an AI agent that answered their questions and ran a check before every write.
- An automated evaluation I ran in continuous integration caught a drop in answer quality before release. In production, users rated **about 9 in 10 answers** as good.
- Shipped a FastAPI and LangChain chatbot that retrieved documents and cited its sources. The client apps that included it served **1 million+ users**.
- Replaced manual reports with PySpark pipelines on Azure Databricks, saving a client’s analysts **about 15 hours a week**.

### Advantage Club

**Software Developer** · Full-time · Jul – Sep 2023 · India

- Built survey forms in React and TypeScript that stayed responsive on slower devices.

**Software Developer Intern** · Jan – Jun 2023 · India

- Cut the runtime of the Python script that imported award emails into the HR dashboard by **60%**.
