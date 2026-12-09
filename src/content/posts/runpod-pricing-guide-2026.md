---
title: "RunPod pricing 2026: Pods, Flex and startup budgets"
description: "Compare 55 verified RunPod prices and see how a cheaper B300 Secure Pod changes the Flex break-even, without confusing billed worker time with request runtime."
pubDate: "2026-07-24"
updatedDate: "2026-12-09"
category: "ai-hosting"
author: Alex Harmon
draft: false
---

*Affiliate disclosure: HostFleet may earn a commission through labeled signup links on this page. That does not change the analysis. Read our [methodology and affiliate policy](https://hostfleet.net/about/).*

**Source-backed pricing guide; costs are estimates, not measured bills.** We checked all 42 Pod prices and 13 Serverless Flex rates on **December 9, 2026**. The B300 Secure Pod lists at **$9.29 per GPU-hour**, down from **$10.49** at our November 30 check. B300 Flex remains **$13.99 per one-GPU worker-hour**. We did not rent a GPU, verify capacity, inspect an invoice or benchmark performance.

**At 40 billed worker-minutes, the cheaper option flips.** Flex costs **$9.33** in compute, less than the old **$10.49** for one Secure Pod hour but slightly more than the current **$9.29**. Count worker time, not just request runtime.

> **Rates verified:** December 9, 2026 — 42 Pod prices and 13 Flex tiers<br>
> **Serverless documentation:** December 9, 2026 — worker lifecycle, startup, endpoint settings and v2 billing schema<br>
> **Other documentation:** November 19, 2026; source conflicts and retired API-reference paths are noted below<br>
> **Assumptions:** public USD list prices before tax; one GPU; 720 allocated hours for compute comparisons; 730 hours only for illustrative storage-month conversion<br>
> **Dataset scope:** this article's checks do not advance the dataset-wide September 24 verification date.

# RunPod pricing 2026: Pods, Flex and startup budgets

**RunPod pricing depends on what stays allocated, not just how long a request takes.** Pods charge for their allocated infrastructure. Serverless Flex charges while workers run, including model loading and idle waiting. Persistent storage can bill after compute stops.

Only the B300 Secure price changed versus the November 30 card: it fell **11.44%**. The B300 Community price still lists at **$6.94/hour** in a separate supply pool. A Secure Pod price cut does not lower what Flex charges for billed startup, replacement attempts or idle time. These dates mark observations, not vendor-announced effective dates.

## Which product fits your workload?

| Workload | Surface to evaluate first | What keeps billing |
|---|---|---|
| Sustained job; you manage the container | On-demand Pod | Running allocation plus storage |
| Bursty API with real gaps | Serverless Flex | Every running worker: startup, execution and waiting |
| Endpoint that must remain warm | Active Serverless or a Pod | Allocated warm capacity even without requests; get an Active quote |
| Paused job with local data retained | Stopped Pod | Retained local volume, without a GPU reservation |
| Disposable environment after export | Terminated Pod | Separately created persistent storage can survive |

Community and Secure are different supply surfaces, not performance-equivalent offers. Record GPU variant, GPU count, host resources, region and available capacity. Our [RunPod deployment review](https://hostfleet.net/runpod-for-ai-inference-apis-and-jobs/) covers the operational split.

## Every public Pod price: Community versus Secure

**Verified December 8, 2026, from the [official pricing card](https://www.runpod.io/pricing).** Explicit Community/Secure HTML attributes agree numerically with the embedded structured offers for all 21 products. The visible default is Secure. Prices are on-demand list inputs, not account quotes or capacity guarantees.

| GPU product | Community/hr | Secure/hr | Secure premium/hr | Premium over 720 hours | Premium vs Community |
|---|---:|---:|---:|---:|---:|
| RTX A5000 | $0.16 | $0.27 | $0.11 | $79.20 | 68.8% |
| RTX 3090 | $0.22 | $0.50 | $0.28 | $201.60 | 127.3% |
| A40 | $0.35 | $0.59 | $0.24 | $172.80 | 68.6% |
| L4 | $0.44 | $0.69 | $0.25 | $180.00 | 56.8% |
| RTX A6000 | $0.33 | $0.69 | $0.36 | $259.20 | 109.1% |
| Pro 6000 MIG 24GB | $0.50 | $0.69 | $0.19 | $136.80 | 38.0% |
| RTX 4090 | $0.34 | $0.89 | $0.55 | $396.00 | 161.8% |
| RTX 6000 Ada | $0.74 | $1.09 | $0.35 | $252.00 | 47.3% |
| L40 | $0.69 | $0.82 | $0.13 | $93.60 | 18.8% |
| RTX 5090 | $0.69 | $1.39 | $0.70 | $504.00 | 101.4% |
| L40S | $0.79 | $1.09 | $0.30 | $216.00 | 38.0% |
| Pro 6000 MIG 48GB | $1.00 | $1.39 | $0.39 | $280.80 | 39.0% |
| A100 PCIe | $1.19 | $2.09 | $0.90 | $648.00 | 75.6% |
| A100 SXM | $1.39 | $2.19 | $0.80 | $576.00 | 57.6% |
| RTX Pro 6000 | $1.69 | $2.69 | $1.00 | $720.00 | 59.2% |
| H100 PCIe | $1.99 | $2.89 | $0.90 | $648.00 | 45.2% |
| H100 NVL | $2.59 | $3.19 | $0.60 | $432.00 | 23.2% |
| H100 SXM | $2.69 | $4.39 | $1.70 | $1,224.00 | 63.2% |
| H200 | $3.59 | $5.29 | $1.70 | $1,224.00 | 47.4% |
| B200 | $5.98 | $8.99 | $3.01 | $2,167.20 | 50.3% |
| B300 | $6.94 | $9.29 | $2.35 | $1,692.00 | 33.9% |

**Estimate assumptions:** one GPU allocated for all 720 hours, excluding tax, storage, credits, discounts and other charges. Percentage premium divides the rate difference by Community price. Equal GPU names do not establish equal resources, stock or throughput.

For A100 PCIe, Secure compute is **$2.09 × 720 = $1,504.80**, compared with **$1.19 × 720 = $856.80** on the Community list input: **$648.00 more** before other charges. That is $216.00 more Secure compute than the November 2 observation under identical time assumptions.

### Historical context: which Secure Pod prices increased November 2–19?

**Historical comparison only:** saved November 2 and November 19 official-card inputs, not a new November 30 change. The card's metadata says `dateModified: 2026-11-12`; that is a page-level marker, not an effective date for each price.

| Secure GPU | November 2/hr | November 19/hr | Increase | Extra over 720 hours |
|---|---:|---:|---:|---:|
| A100 PCIe | $1.79 | $2.09 | 16.76% | $216.00 |
| A100 SXM | $1.79 | $2.19 | 22.35% | $288.00 |
| H100 SXM | $3.99 | $4.39 | 10.03% | $288.00 |
| L4 | $0.59 | $0.69 | 16.95% | $72.00 |
| Pro 6000 MIG 48GB | $1.29 | $1.39 | 7.75% | $72.00 |
| RTX 5090 | $1.19 | $1.39 | 16.81% | $144.00 |
| RTX 6000 Ada | $0.99 | $1.09 | 10.10% | $72.00 |
| RTX A6000 | $0.59 | $0.69 | 16.95% | $72.00 |
| RTX Pro 6000 | $2.49 | $2.69 | 8.03% | $144.00 |

At the November 19 check, the other 12 Secure prices and all Community prices matched the November 2 baseline. B200 and B300 later differed at our November 30 check, as shown below. Compare exact variants and other providers in the [A100 rental guide](https://hostfleet.net/a100-rental-price-per-hour-2026/) and [H100 rental guide](https://hostfleet.net/h100-rental-price-per-hour-2026/); those pages retain their own verification dates.

### B200 and B300: the November 30 budget correction

**Source:** [official public rate card](https://www.runpod.io/pricing), checked November 30, 2026; prior inputs from the saved November 19 card. Secure Cloud is not Community Cloud or Cluster pricing; Serverless rows are Flex, not Active discounts.

| Surface / GPU | November 19/hr | November 30/hr | Increase | Extra over 100 billed hours |
|---|---:|---:|---:|---:|
| Secure Pod / B300 | $8.99 | $10.49 | 16.69% | $150.00 |
| Secure Pod / B200 | $7.99 | $8.99 | 12.52% | $100.00 |
| Serverless Flex / B300 | $11.99 | $13.99 | 16.68% | $200.00 |
| Serverless Flex / B200 | $10.79 | $12.19 | 12.97% | $140.00 |

On the historical November 30 card, at 100 aggregate billed hours, B200 estimated **$899 on Secure Pods** or **$1,219 on Flex**; B300 was estimated at **$1,049 on Secure Pods** or **$1,399 on Flex**. These use the November 30 card and exclude storage, tax, credits, discounts and every other charge. Twelve aggregate billed minutes instead gave B200 **$1.798 / $2.438** and B300 **$2.098 / $2.798**, Pod/Flex respectively. Those are arithmetic sensitivities, not proof a job can start, finish and release resources inside twelve minutes.

### B300 today: model the hours you actually allocate

**Compute-only estimates using the December 9 public card.** Compare one Secure Pod held for an hour with B300 Flex time summed across one-GPU workers. The crossover is **$9.29 ÷ $13.99 × 60 = 39.84 billable worker-minutes**, down from **44.99 minutes** at the November 30 Pod rate.

| Aggregate Flex worker time | Flex compute | One Secure Pod for one hour |
|---|---:|---:|
| 35 minutes | $8.16 | $9.29 |
| 40 minutes | $9.33 | $9.29 |
| 45 minutes | $10.49 | $9.29 |

For example, 38 aggregate worker-minutes of useful work plus two billable minutes of model loading or idle time lands in the 40-minute case. Two one-GPU workers running for 20 minutes each also add up to 40 worker-minutes. If you can release the Pod sooner, use its shorter allocation in the formula; this is not a one-hour minimum. The comparison excludes storage, transfer, taxes, credits and any retries outside the illustrated worker time. It does not assume equal throughput. A four-cent margin is a reason to check storage costs, runtime and your account quote, not enough to pick a platform on its own.

## Every public Serverless Flex tier

**Rates and memory labels verified December 8, 2026**, on the [official pricing page](https://www.runpod.io/pricing). These are Flex prices, not Active-worker discounts. PRO badges are shown as Pro in the labels below; pooled tiers are not exact-card reservations.

| Flex tier | Memory label | November 19/hr | December 8/hr | Observed change |
|---|---:|---:|---:|---:|
| A4000, A4500, RTX 4000, RTX 2000 | 16 GB | $0.58 | $0.58 | Unchanged |
| L4, A5000, 3090, MIG 24GB | 24 GB | $0.75 | $0.75 | Unchanged |
| RTX 4090 Pro | 24 GB | $1.34 | $1.34 | Unchanged |
| RTX PRO 4500 Blackwell | 32 GB | $1.15 | $1.15 | Unchanged |
| RTX 5090 Pro | 32 GB | $1.89 | $1.89 | Unchanged |
| A6000, A40 | 48 GB | $1.22 | $1.22 | Unchanged |
| L40, L40S, 6000 Ada, MIG 48GB | 48 GB | $1.89 | $1.89 | Unchanged |
| A100 | 80 GB | $2.99 | $2.99 | Unchanged |
| H100 Pro | 80 GB | $5.89 | $5.89 | Unchanged |
| RTX 6000 Pro | 96 GB | $3.69 | $3.69 | Unchanged |
| H200 | 141 GB | $6.99 | $6.99 | Unchanged |
| B200 | 180 GB | $10.79 | $12.19 | +12.97% |
| B300 | 288 GB | $11.99 | $13.99 | +16.68% |

Only B200 and B300 are higher than the November 19 observation; all 13 memory labels match. Historical columns are our saved observations, not announced tariff dates.

The [Serverless pricing guide](https://docs.runpod.io/serverless/pricing.md), checked December 9, describes billing from worker start until full stop, rounded up to the nearest second. Dividing an hourly card price by 3,600 is arithmetic, not an independently quoted per-second tariff.

A pooled L4/A5000/3090/MIG tier does not promise an L4 for every request. The [endpoint guide](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md), checked November 19, allows three GPU priorities and describes distribution across priorities with five or more workers. Record the actual GPU before comparing performance.

These tables extend the selected-product baseline in HostFleet's `gpu-pricing.json` to the complete current RunPod card. The [live GPU pricing table](https://hostfleet.net/gpu-pricing/) uses that dataset; this article is a dated source snapshot, not an automatic account-price lookup. Its dataset-wide date remains September 24. The [serverless GPU matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) covers the wider catalog with provider-specific dates.

## Pod versus Flex: updated break-even math

How many **aggregate Flex worker-hours** cost the same as one Secure Pod held for 720 hours? This compares compute dollars, not throughput or completed requests.

    Pod compute = Secure Pod rate × 720
    Flex break-even worker-hours = Pod compute ÷ Flex rate
    Share of 720 hours = Secure Pod rate ÷ Flex rate

**All price inputs: official rate card, verified December 8, 2026.**

| Capacity point | Secure Pod/hr | Flex/hr | Pod for 720 hours | Flex compute-only break-even |
|---|---:|---:|---:|---:|
| L4 / relevant Flex tier | $0.69 | $0.75 | $496.80 | 662.4 hours (92.0%) |
| RTX 4090 / relevant Flex tier | $0.89 | $1.34 | $640.80 | 478.2 hours (66.4%) |
| RTX 5090 / relevant Flex tier | $1.39 | $1.89 | $1,000.80 | 529.5 hours (73.5%) |
| A40 / relevant Flex tier | $0.59 | $1.22 | $424.80 | 348.2 hours (48.4%) |
| L40S / relevant Flex tier | $1.09 | $1.89 | $784.80 | 415.2 hours (57.7%) |
| RTX Pro 6000 / relevant Flex tier | $2.69 | $3.69 | $1,936.80 | 524.9 hours (72.9%) |
| A100 PCIe / relevant Flex tier | $2.09 | $2.99 | $1,504.80 | 503.3 hours (69.9%) |
| H100 PCIe / relevant Flex tier | $2.89 | $5.89 | $2,080.80 | 353.3 hours (49.1%) |
| H200 / relevant Flex tier | $5.29 | $6.99 | $3,808.80 | 544.9 hours (75.7%) |
| B200 / relevant Flex tier | $8.99 | $12.19 | $6,472.80 | 531.0 hours (73.7%) |
| B300 / relevant Flex tier | $9.29 | $13.99 | $6,688.80 | 478.1 hours (66.4%) |

**Assumptions:** one GPU per worker; no storage, tax, credits, discounts or additional charges; no performance equivalence between a pooled Flex tier and a Pod. Ten workers running for one elapsed hour consume ten worker-hours. Active workers need a separate quote.

In the earlier November 2–19 comparison, the A100 PCIe crossover rose from **473.8 to 503.3 aggregate worker-hours** because the Secure Pod increased proportionally more than Flex. In that earlier comparison, H100 PCIe moved the other way: its Pod stays at $2.89/hour while Flex rises to $5.89/hour, lowering crossover from **386.0 to 353.3 hours**. Neither result proves which option finishes your workload faster.

Compared with November 30, the B300 crossover drops from **539.9 to 478.1 aggregate Flex worker-hours** for a 720-hour Secure Pod. That Pod now estimates **$6,688.80** in compute, **$864.00 less** than the old input. B200 still crosses at **531.0 hours**.

For L4-class capacity, 100 billable Flex worker-hours cost **$75.00**, versus **$496.80** for the Secure L4 Pod held for 720 hours. Release the Pod after the same 100 allocated hours and compute would instead be **$69.00**. The apparent saving depends on avoiding unnecessary allocation, not just using “serverless.”

Use the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) to model startup, useful work, waiting, retries, teardown and retained resources. Respect its own input dates; a newly checked rate on this page does not reverify other pages.

## Startup billing: running time versus host preparation

The [Serverless pricing guide](https://docs.runpod.io/serverless/pricing.md) and [worker lifecycle guide](https://docs.runpod.io/serverless/workers/overview.md), checked **December 9, 2026**, describe compute billing while a worker is running:

| Worker phase or console state | Documented lifecycle treatment | Practical meaning |
|---|---|---|
| Initializing | Scaled down; not billed | Normal host image pulls and cached model downloads precede container startup |
| Cold start within Running | Billed | Container starts and the handler loads its model, including any in-worker model download |
| Processing within Running | Billed | Worker executes requests |
| Waiting within Running | Billed | Worker waits during the idle timeout |
| Idle | Scaled down; not billed | Different from a Running worker waiting for another job |
| Active worker with no job | Keeps running and billing | An empty queue does not stop warm capacity charges |

**This table describes the documented lifecycle, not a measured billing cutoff.** Host-side image pulls and model-cache downloads normally happen before Running and are not billed. The worker guide documents an exception: if the worker starts before the image is present on the host, the pull happens during cold start and is billed.

The [endpoint settings guide](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md), checked **December 9, 2026**, defines its initialization timeout from **Running** to **ready**. Model downloads performed by the worker during cold start count toward that timeout, and the settings guide points to the pricing breakdown for billing. The December 1 wording was broader; do not use it to classify current host-side preparation as billable.

Do not infer a billing phase from an API `INITIALIZING` label alone. Without per-worker phase timestamps, budget conservatively for uncertain startup seconds. That is a planning assumption, not an observed invoice boundary.

### Use the pricing card, not the configuration examples, for tariffs

The [endpoint-settings GPU examples](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md) and the [public pricing card](https://www.runpod.io/pricing), both checked **December 9, 2026**, disagree on these rates:

| Flex capacity point | Settings example per second | Arithmetic hourly equivalent | Public Flex card per hour |
|---|---:|---:|---:|
| L4-class | $0.00019 | $0.684 | $0.75 |
| L40/L40S/6000 Ada | $0.00053 | $1.908 | $1.89 |
| H100 Pro | $0.00116 | $4.176 | $5.89 |
| B200 | $0.00240 | $8.64 | $12.19 |

These are incompatible current tariff anchors, not discounts we have validated. This guide uses the public hourly card because the Serverless pricing guide points there for compute rates. Obtain the effective quote for your exact account and GPU tier before reconstructing charges. Do not mix the settings example's per-second rate with the card's hourly rate.

## Initialization timeout limits one attempt, not total spend

The [endpoint settings guide](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md) and [REST v2 creation reference](https://docs.runpod.io/api-reference-v2/serverless/create-a-serverless-endpoint.md), checked **December 9, 2026**, document:

| Initialization control | Documented behavior | Budget implication |
|---|---|---|
| `workers.initTimeout` | Seconds allowed to become ready; range 60–14,400 | Not a total endpoint lifetime |
| No endpoint setting | `RUNPOD_INIT_TIMEOUT` applies, then 420-second fallback | Read environment as well as endpoint settings |
| Both settings present | Endpoint initialization setting wins | Environment alone does not establish the effective timeout |
| Worker misses readiness deadline | Terminated and replaced | One timeout does not establish a finite attempt count |
| Timeout edited | Applies to workers starting initialization after the change; no rollout | Existing workers are not assumed to acquire the new deadline |

The settings guide says sending `null` on update clears the endpoint setting and restores the fallback chain. A job execution timeout is a different control: it does not cap all startup, replacement workers, idle waiting or storage. Neither does a nominal maximum of one concurrent worker bound how many sequential workers can be created.

### What startup attempts can cost on L4, B200 and B300

**Estimated, not measured.** Source inputs are the [December 1 public Flex card](https://www.runpod.io/pricing): L4-class **$0.75/hour**, B200 **$12.19/hour**, B300 **$13.99/hour**. Assume one GPU per worker, a constant rate and **all illustrated startup seconds billable**, including uncertain phases. The two-attempt column is a hypothetical sensitivity, not observed replacement behavior.

| Flex capacity point | 60 billed seconds | One 420-second attempt | Two 420-second attempts | One 14,400-second attempt |
|---|---:|---:|---:|---:|
| L4-class | $0.012500 | $0.087500 | $0.175000 | $3.000000 |
| B200 | $0.203167 | $1.422167 | $2.844333 | $48.760000 |
| B300 | $0.233167 | $1.632167 | $3.264333 | $55.960000 |

Calculation: **sum each worker's rounded-up billed seconds × its hourly rate / 3,600**. These integer-second examples add no fractional-second rounding. Storage, work after readiness, idle waiting, cleanup outside these seconds, credits, tax and other charges are excluded. Fewer billable startup seconds lower the estimate; more attempts or overlap raise aggregate exposure. The maximum supported timeout is not a forecast of startup duration.

Add a separately assumed **60 seconds of execution and 10 seconds of idle waiting** after a 420-second startup, and the 490-second compute estimates become **$1.659194 for B200** and **$1.904194 for B300**. With an illustrative **$0.25 other-cost reserve**, B300 totals **$2.154194**, already above a **$2 planning target** before any replacement. The reserve and target are editorial assumptions, not vendor fees, approved test budgets or enforced limits.

**Practical next step:** record the effective initialization setting and environment fallback before launch. Budget aggregate seconds across every worker ID and attempt, including pre-readiness failures. Start an independent observer and cleanup deadline before submitting work; readiness may never arrive. If replacement exposure, ancillary costs or shutdown behavior cannot be bounded, the proposed small-budget trial is not ready to run. No paid trial was performed for this article.

## Idle tails: console and REST v2 defaults differ

The [endpoint-settings guide](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md), checked **December 1, 2026**, distinguishes these creation defaults:

| Setting | Console default | REST v2 default documented in the guide |
|---|---|---|
| Idle timeout | 5 seconds | `workers.idleTimeout`: 10 seconds |
| Execution timeout | 600 seconds | `timeout`: 300000 milliseconds (5 minutes) |
| FlashBoot | Enabled | `flashboot`: `OFF`; set `FLASHBOOT` to enable |

The console also lists zero Active workers, three maximum workers and one GPU per worker. Do not treat a console default as the configuration of an API-created endpoint: inspect the actual returned settings. The guide says REST v2 requires `type` and `scaling`, and has no endpoint-level job TTL field.

A waiting worker remains Running and billed. At the **December 9 public Flex inputs**, with the December 9 timeout documentation, isolated tails cost:

| Flex tier | One five-second tail | 1,440 five-second tails | 1,440 ten-second tails |
|---|---:|---:|---:|
| L4-class at $0.75/hr | $0.001042 | $1.50 | $3.00 |
| A100 at $2.99/hr | $0.004153 | $5.98 | $11.96 |
| H100 Pro at $5.89/hr | $0.008181 | $11.78 | $23.56 |
| B300 at $13.99/hr | $0.019431 | $27.98 | $55.96 |

**Derived assumptions:** hourly rate × timeout seconds / 3,600; 1,440 independent, nonoverlapping worker tails. This excludes cold start, execution, retries, rounding effects, storage and discounts. Requests can share a running worker's tail; multiple workers can create multiple tails. It is not a fixed fee applied to each request. Under this scenario, doubling the configured timeout doubles the waiting component, not necessarily the full bill.

Queue-based endpoints advertise automatic retries. Turning off client retries does not prove a single provider execution. Capture request/job ID, attempt count, worker ID and process identity when measuring. The worker guide also mentions extra workers during spikes; do not treat a nominal maximum as a verified small-experiment spend cap without checking its effective behavior.

## A $0.25 L4 smoke test is a plan, not a hard cap

Using the **December 1** public L4-class Flex rate of **$0.75/hour**, ten cumulative billable worker-minutes cost:

    $0.75 × 10/60 = $0.125 of compute
    $0.125 + $0.10 assumed other-cost reserve = $0.225
    $0.25 planning target − $0.225 = $0.025 headroom

Two hypothetical fully billed 420-second startup attempts instead consume **840 aggregate worker-seconds**: **$0.175 compute + $0.10 assumed reserve = $0.275**, already over the $0.25 target. An initialization timeout therefore cannot establish this envelope. Ten billed minutes on Blackwell cost **$2.031667 for B200** or **$2.331667 for B300** compute alone at the December 1 public card; do not transfer the L4 budget unchanged.

The $0.10 reserve is an **unmeasured assumption** for all other charges, storage and cleanup. It is not a quoted fee or a proven upper bound. This envelope only holds if aggregate running time really stays within ten worker-minutes on a supported one-running-worker configuration. Ten wall-clock minutes with two concurrent workers can mean twenty worker-minutes. A nominal max-workers setting alone is not proof of that bound; the worker docs also describe extra workers during spikes.

Before any paid smoke test, confirm the account quote, endpoint/GPU identity, actual concurrency controls, all retry paths, supported shutdown action and attributable billing precision. Include handler/model startup and idle waiting in the time allowance; stop when a gate cannot be established. RunPod's documented default **$80/hour account-wide limit is not a $0.25 per-run cap**. Execution timeout limits a job, not the endpoint's entire spend.

We designed this example; we did not execute it, validate the reserve or verify a watchdog cutoff. The [billing overview](https://docs.runpod.io/accounts-billing/billing.md), checked November 19, says credits are non-refundable and evaluation can start with $10. A sub-dollar usage estimate is not a promise of a sub-dollar deposit.

## Stopping a Pod: GPU released, storage retained

The [Pod management guide](https://docs.runpod.io/pods/manage-pods.md), rechecked November 19, says stopping releases the GPU, clears the container disk and preserves the local volume normally mounted at `/workspace`. Restart depends on available capacity: the console may offer a zero-GPU start, whereas the REST start action fails with HTTP 400 when the host lacks the requested GPUs. Stop is not a reservation.

Termination deletes the Pod and its local data. A separately created network volume survives both stop and termination; if `/workspace` is backed by that network volume rather than local volume, follow the network-volume lifecycle instead.

**Storage prices and granularity: [Pods pricing](https://docs.runpod.io/pods/pricing.md), verified November 19, 2026.**

| Resource | Running Pod | Stopped Pod | After Pod termination |
|---|---|---|---|
| GPU compute | Per-second compute | Released | No Pod compute |
| Container disk | $0.10/GB-month; per second | Cleared; not charged | Deleted |
| Local volume disk | $0.10/GB-month; per second | $0.20/GB-month; per second | Deleted |
| Standard network volume below 1 TB | $0.07/GB-month; hourly | Persists independently | Persists independently |

The public documentation lists standard network storage above 1 TB at **$0.05/GB-month**. The pricing page uses “under”/“over” wording, while the storage-types overview says “first 1 TB” and “beyond.” This example stays below that boundary rather than assuming a charge at exactly 1 TB. The product-specific page and billing summary distinguish hourly network-volume billing from the billing overview's broad per-second statement; use the specific storage rule rather than applying compute granularity universally.

For **100 GB** retained for a full nominal month, the cited rates imply **$10 running local**, **$20 stopped local**, or **$7 network storage below 1 TB**. For a 160-hour pause, an illustrative 730-hour conversion gives:

    stopped local: 100 × $0.20 × 160/730 = $4.38
    network:       100 × $0.07 × 160/730 = $1.53

These are capacity-rate estimates excluding compute, tax, credits and other charges, not measured bills or storage-performance comparisons. A 730-hour divisor is an exposed planning assumption, not a newly verified provider proration rule. Back up critical data externally: RunPod's [Pods pricing guidance](https://docs.runpod.io/pods/pricing.md), checked November 19, says it is not designed for long-term cloud storage.

For Serverless, the separate [pricing guide](https://docs.runpod.io/serverless/pricing.md), checked December 9, describes container disk at **approximately $0.10/GB-month in five-minute intervals**, plus independently persistent network volumes. Zero running compute is not proof of a zero endpoint/storage bill.

## Reconcile cost using the current billing contract

The [v2 Serverless billing reference](https://docs.runpod.io/api-reference-v2/billing/get-serverless-billing-history.md), checked **December 9, 2026**, documents `GET https://api.runpod.io/v2/billing/serverless`. Filter by `serverlessId` and use explicit UTC `startTime`/`endTime` with `bucketSize=hour` for an isolated endpoint audit.

1. **Capture identity and the quote.** Save endpoint ID, actual GPU, GPU count, Active/max workers, idle timeout, FlashBoot, storage and all attempts.
2. **Collect every intersecting bucket.** The API rounds the start down and end up to bucket boundaries. Read the resolved window in `metadata.query`; records use half-open `[startTime, endTime)` ranges. Do not mix explicit dates with `lastN`, which can include an unfinished current bucket.
3. **Reconcile categories and totals.** Preserve GPU, CPU, disk and total amounts, original precision, endpoint IDs, record counts and metadata totals. `feeAmount` is deprecated and always zero; platform charges are included in GPU/CPU amounts, not another fee to add.
4. **Read time and disk size separately.** The current schema requires `timeBilledMs`: aggregate billed worker time in milliseconds for the endpoint and bucket. Divide by 60,000 for aggregate worker-minutes; overlapping workers add time. It also requires `diskSpaceBilledGb`: the largest billed worker disk size in GB for that endpoint and bucket, not summed disk usage or GB-hours. Neither field identifies individual workers or splits time into startup, execution and waiting. Request `delayTime + executionTime` cannot supply that breakdown either.
5. **Verify cleanup and finality independently.** Confirm the intended endpoint and its workers are gone and inspect persistent storage. A canceled job or empty queue does not establish teardown. Repeated unchanged cost records alone do not prove invoice-final settlement; the reference does not promise a settlement delay.

Our older v1 endpoint-billing and endpoint-deletion documentation paths now resolve to a general API overview rather than the old operation contracts. A successful page fetch is not evidence that their former billed-time fields or HTTP 204 delete contract remain current. This refresh therefore does not present those old schemas as today's documented interface. Use the current API reference and account-visible controls for cleanup; we did not execute a deletion or query account billing.

For Pods, use the separate [Pod billing history](https://docs.runpod.io/api-reference-v2/billing/get-pod-billing-history.md) filtered by `podId`. Network storage has its own [billing history](https://docs.runpod.io/api-reference-v2/billing/get-network-volume-billing-history.md). These references were checked November 19. Hourly cost buckets cannot establish a second-exact release cutoff.

## Prepaid balance and dormant endpoints are operational limits

The [billing overview](https://docs.runpod.io/accounts-billing/billing.md), checked November 19, describes prepaid credit, a minimum balance of one hour of the selected Pod configuration before deployment, billing runs every five minutes and auto-pay attempts limited to once per hour. That balance requirement is not a one-hour minimum usage charge.

The documented default spend limit is **$80/hour across all resources**, not a cumulative experiment budget. At zero balance, Pods with a network volume stop; those without one terminate and lose their data. Network-volume storage can continue charging and may eventually be deleted if unfunded. Set balance alerts and maintain payment headroom; an alert is not a substitute for teardown.

The [worker guide](https://docs.runpod.io/serverless/workers/overview.md), checked November 19, lists a default combined limit of five Flex and Active workers. Balance-based limits are account ceilings, not capacity guarantees. Check the actual account rather than planning production around a default.

Dormancy is separate from the configured worker idle timeout. The [endpoint guide](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md), checked November 19, says three days without requests reduces max workers to two and seven days sets it to zero. You must raise that value yourself before reuse. Test recovery endpoints instead of assuming the next request restores capacity.

## Verdict: choose allocation first, then check the actual quote

**Pods fit sustained allocation when the exact configuration suits your job. Flex fits real gaps between running workers. Active workers buy warm capacity with a continuing bill.** None is a benchmark winner by name alone.

At December 9 list prices, the B300 Secure price cut lowers the one-hour crossover to **39.84 aggregate Flex worker-minutes**. Below that, Flex has the lower compute estimate in this scenario; above it, the one-hour Secure Pod does. Recalculate with your actual quote and total billable resource time.

Before buying, save the available configuration and account quote. Count startup, execution, waiting and every replacement worker, then check retained storage. A per-worker readiness deadline is not a cumulative spend cap. After one isolated workload, reconcile billing categories and verify cleanup. A headline hourly price, a completed request and a small prepaid balance each answer a different question.

## Choose the next RunPod decision

- **Choosing Pods versus Serverless:** read the [RunPod deployment review](https://hostfleet.net/runpod-for-ai-inference-apis-and-jobs/) for workload fit and operating tradeoffs.
- **Comparing providers:** use the [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) with its provider-specific verification dates.
- **Estimating a workload:** use the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) and substitute your current quote where its dated input differs.

## Sources and verification notes

The complete pricing card was rechecked **December 9, 2026** and matched the December 8 capture, including the B300 Secure table, embedded offer and FAQ. Only B300 Secure changed from the November 30 baseline. Serverless startup, endpoint settings and the v2 Serverless billing schema were rechecked December 9. Pod, network-volume, account billing and storage references retain their November 19 checks.

Source coverage:

- [Public pricing card](https://www.runpod.io/pricing): all 42 Pod prices, the matching HTML attributes and structured offers, and all 13 Flex rates and memory labels. Saved November 30, November 19 and November 2 cards supply historical comparisons; page metadata is not an individual tariff effective date.
- [Pods pricing](https://docs.runpod.io/pods/pricing.md), [Pod management](https://docs.runpod.io/pods/manage-pods.md) and [storage types](https://docs.runpod.io/pods/storage/types.md): compute/storage granularity, stop versus termination, persistence and restart capacity risk. Storage examples cover ordinary local and standard network volumes, not every storage product.
- [Serverless pricing](https://docs.runpod.io/serverless/pricing.md), [worker lifecycle](https://docs.runpod.io/serverless/workers/overview.md), [endpoint settings](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md) and [REST v2 creation](https://docs.runpod.io/api-reference-v2/serverless/create-a-serverless-endpoint.md), checked December 9: billed worker lifetime, host-side preparation versus in-worker downloads, image-pull exception, initialization timeout and precedence, replacement, update semantics and channel defaults. Configuration tariff examples still differ from the live card.
- [v2 Serverless billing](https://docs.runpod.io/api-reference-v2/billing/get-serverless-billing-history.md), checked December 9: bucketed costs, aggregate worker milliseconds and maximum billed disk size; no per-phase telemetry or settlement guarantee. [Account billing](https://docs.runpod.io/accounts-billing/billing.md), [Pod billing](https://docs.runpod.io/api-reference-v2/billing/get-pod-billing-history.md) and [network-volume billing](https://docs.runpod.io/api-reference-v2/billing/get-network-volume-billing-history.md) cover prepaid behavior and separate resource costs.

Historical November 2 and November 19 rates come from HostFleet's earlier guide, preserved in the research evidence. HostFleet's `gpu-pricing.json` supplies the selected-product baseline, not the complete card or a universal fresh verification date. Its dataset-wide date remains September 24. Every total, premium, crossover and tail cost above is arithmetic under stated assumptions; no availability, throughput, invoice settlement or exact bill cutoff is implied.

*Need a self-managed GPU Pod? This labeled affiliate link supports HostFleet's research: <a href="https://hostfleet.net/go/runpod" rel="sponsored nofollow">RunPod signup (affiliate)</a>. Verify the account-visible quote and available configuration before purchase. Source citations remain direct and non-affiliate.*
