---
title: "Baseten pricing 2026: GPU rates, replica minutes and stopping spend"
description: "Compare Baseten GPU rates and warm replicas, and estimate the extra compute cost of rerunning successful async jobs when webhook results are lost."
pubDate: "2026-07-26"
updatedDate: "2026-12-28"
category: "ai-hosting"
author: Alex Harmon
draft: false
---
**Source-backed pricing guide; estimates are labeled.** On **December 27, 2026**, HostFleet checked Baseten's public Dedicated Inference card, exact instance reference, T4 retirement notice, and workspace price API documentation. The listed one-GPU L4 is now `L4:8x32` at **$0.02833 per replica-minute**; the older `L4:4x16` rate is historical, not a quote for a new deployment. Lifecycle checks retain the dates below. HostFleet did not query a workspace, run a paid test, or measure availability, latency, or billing. See the [HostFleet methodology](https://hostfleet.net/about/).

> **Listed rates, public GPU memory, T4 retirement and workspace price API documentation checked:** December 27, 2026
> **Scheduled prewarming checked:** December 17, 2026
> **Synchronous request lifecycle checked:** December 10, 2026
> **Async result delivery and exact L4 rate for the rerun example checked:** December 28, 2026
> **Workload metering and startup phases rechecked:** December 17, 2026
> **Billing API and standard autoscaling checked:** December 9, 2026
> **Other lifecycle and CLI docs checked:** November 7, 2026
> **Rate evidence:** public Dedicated Inference pricing table and exact instance reference; historical L4 selector shown separately
> **Evidence mode:** sourced behavior with transparent arithmetic; no paid test

# Baseten pricing 2026: GPU rates, replica minutes and stopping spend

Start with the exact SKU price, then decide how many replica-minutes the workload will need. That matters for both a T4 migration and an endpoint that stays warm.

A deployment with **min_replica: 0** can eventually reach zero running-replica charges, but by default the next synchronous request waits for a replica, up to the parking timeout. A deployment with one warm replica avoids the scale-from-zero path but creates a fixed 30-day floor of about **$1,223.86 for L4:8x32**, and **$7,185.46 for B200**. A two-replica redundancy floor doubles those estimates before traffic-driven scaling or image builds.

The other easily missed cost is the descent from a burst. Baseten's documented standard defaults wait 15 minutes and remove at most 50% of running replicas at each step, resetting the timer after every removal. Once the autoscaler's windowed average has fallen below the scale-down threshold, an eight-replica deployment can retain **225 replica-minutes** across the eight-to-four, four-to-two, two-to-one, and one-to-zero stages. At the current H100 list rate, that staged reserve is about **$24.37**.

Those are different decisions: the minimum replica count sets the recurring floor, while scale-down settings shape the bill after a burst. This guide calculates both and shows how to check the eventual deployment charge against billed minutes. It also distinguishes an idle endpoint from a stopped deployment: **scale-to-zero can wake again; deactivation releases replicas and rejects requests.** Single-deployment deletion is not always available, so cleanup needs a concrete fallback.

For the cross-provider view, use [HostFleet's serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/). For product fit beyond the rate card, read [Baseten for AI inference APIs and jobs](https://hostfleet.net/baseten-for-ai-inference-apis-and-jobs/). If the immediate decision is whether to hold a small endpoint warm, compare Baseten's floor with [Modal and Replicate's warm-endpoint tradeoffs](https://hostfleet.net/baseten-vs-modal-vs-replicate-warm-inference-endpoint/) before treating the lowest GPU rate as the lowest operating cost.

## Baseten pricing: the short answer

| Deployment choice | Cost boundary | Operational consequence |
|---|---|---|
| **min_replica: 0**, no traffic | No running-replica charge after scale-down finishes | By default, the next synchronous request waits for capacity and can fail with 500 if its parking timeout expires |
| **min_replica: 1** | One instance rate runs continuously | Avoids scale-from-zero, but replicas added during scale-out still cold-start |
| **min_replica: 2** | Two instance rates run continuously | Adds a warm redundancy floor at twice the one-replica cost |
| Replicas above the floor after a burst | Every replica remains billable until its termination step | The 50% removal cap can create several full delay periods |
| Image build | Separate billable builder workload after it comes up | Repeated heavy or failed builds can add cost before a model serves traffic |
| Workspace budget reached | Dedicated deployments continue running | The budget is an alert for Dedicated Inference, not a GPU kill switch |

The practical budgeting unit is **replica-minutes**, not successful prediction seconds. If short workloads frequently start and stop, the other variable is where the meter rounds: the same runtime can produce a different estimate if each lifetime rounds separately.

## Baseten GPU rates checked December 27, 2026

The [public Dedicated Inference card](https://www.baseten.co/pricing/) lists one L4 at **$0.02833/min** with 24 GiB VRAM, but does not name its selector or host resources. The [exact instance reference](https://docs.baseten.co/deployment/resources.md#instance-type-reference) lists the same rate and VRAM for `L4:8x32`, with **8 vCPU and 32 GiB host RAM**. The December 17 capture listed `L4:4x16` (4 vCPU and 16 GiB host RAM) at **$0.01414/min**. The older selector was absent from the December 24 capture and the December 27 reference. These are different shapes, not a confirmed price increase for the old SKU. Public omission does not show whether an existing workspace can still select it or what that workspace pays.

The December 15 observations recorded **$0.01052/min** for Dedicated Inference T4 and **$0.06667/min** for A100. These are historical reference points, not current quotes: neither Dedicated Inference rate was reconfirmed in the new sources. The instance reference says T4 is deprecated and stops being available after **January 11, 2027**. The same reference still names A100 in its GPU specs, but neither the current instance-price table nor the Dedicated Inference card quotes its tracked shape. That does not establish that A100 is unavailable.

These are Baseten Dedicated Inference rates, not GPU-only components to add to a separate host bill. VRAM is accelerator memory; it is not host RAM. Hourly equivalents below are the raw rates multiplied by 60, not a separate hourly tariff.

| GPU | Exact instance SKU | vCPU / RAM | VRAM | Public USD/min | USD/hour equivalent |
|---|---|---|---|---:|---:|
| L4 | `L4:8x32` | 8 / 32 GiB | 24 GiB | $0.02833/min | $1.6998/hr |
| A10G | `A10Gx4x16` | 4 / 16 GiB | 24 GiB | $0.02012/min | $1.2072/hr |
| H100 | `H100` | 16 / 118 GiB | 80 GiB | $0.10833/min | $6.4998/hr |
| B200 | `B200` | 16 / 224 GiB | 180 GiB (instance docs); 192 GiB (pricing page) | $0.16633/min | $9.9798/hr |

Baseten documents rounding up partial minutes when a replica dies mid-request; normal scale-down rounding is not specified in the same billing reference. Larger CPU/RAM shapes can cost more; a fractional H100 MIG is not a whole H100. This table covers rechecked offers for the tracked GPUs, not every instance in Baseten's catalog. The B200 sources agree on price, not on memory. Do not treat either figure as a measured capacity guarantee. A list price does not establish GPU stock, account access, throughput, or cold-start duration.

### Where the B200 memory listings disagree

The [Dedicated Inference price card](https://www.baseten.co/pricing/) gives the B200 **192 GiB VRAM**; the [instance type reference](https://docs.baseten.co/deployment/resources#instance-type-reference) gives the `B200` shape **180 GiB VRAM** with 16 vCPU and 224 GiB of host RAM. Both still list **$0.16633 per replica-minute** as of December 27, 2026. HostFleet’s December 10 and December 14 price-card captures show the advertised label moving from 180 to 192 GiB without a tariff change. The same captures show the A10G description moving from “24 GiB VM” to “24 GiB VRAM,” also without a rate change. These are changes to public listings, not evidence that a device or configuration changed.

**Budget with the verified rate; size with the exact deployment.** At the listed rate, one continuously allocated B200 replica for 30 days is an estimated **$7,185.46** in compute before builds, surcharges, credits or tax. That estimate is the same under either memory label. If the deployment choice depends on the extra 12 GiB, confirm the exact instance and units in the account selector or with Baseten before committing to a warm floor. On an existing deployment, check device-visible memory and peak allocation under representative context lengths and concurrency; model weights alone do not account for the KV cache or runtime buffers. If the account and deployed device have not been checked, treat usable capacity as unverified, not as 192 GiB.

## Baseten T4 migration: compare L4 and A10G by billed minutes

**Retirement notice and replacement prices checked December 27, 2026.** The [instance reference](https://docs.baseten.co/deployment/resources.md#instance-type-reference) says T4 stops being available after **January 11, 2027** and recommends moving to L4 or A10G before then. Start the cutover ahead of the deadline; don't rely on T4 as a fallback past it.

| Exact Dedicated Inference SKU | GPU memory | Host resources | Documented USD per replica-minute |
|---|---:|---|---:|
| `L4:8x32` | 24 GiB | 8 vCPU, 32 GiB RAM | $0.02833 |
| `A10Gx4x16` | 24 GiB | 4 vCPU, 16 GiB RAM | $0.02012 |

Both rows allocate one GPU, but the listed L4 has twice the host CPU and RAM of the listed A10G. Don't assume the same model image fits or starts the same way. Baseten documents a [read-only workspace price endpoint](https://docs.baseten.co/reference/management-api/instance-types/gets-instance-type-prices.md), `GET /v1/instance_type_prices`. Match the exact instance ID, GPU count, host CPU/RAM, and USD per minute before relying on a rate. HostFleet did not call the authenticated endpoint or verify stock.

At these rates, **A10G can use about 40.8% more billed replica-minutes than L4:8x32 and still break even on compute** for the same successful work. Divide the L4 rate by the A10G rate: $0.02833 ÷ $0.02012 ≈ 1.408. If L4 uses 10 billed replica-minutes, it costs **$0.28330**. A10G costs **$0.28168** at 14 minutes but **$0.30180** at 15. The older 29.72%-fewer-minutes threshold compared A10G with the historical `L4:4x16`, not with this listing. These are tariff estimates, not measured speed or spend; they assume equal successful work and exclude builds, surcharges, credits and taxes.

Before moving traffic, check model and image compatibility on both shapes. If you run a pilot, replay the same representative requests with the same scaling settings. Require comparable output quality and success rates, and reject any candidate that misses your latency target. Then compare compute cost per successful request using billed replica-minutes, including warm-up and idle time—not just request duration. Recalculate the threshold if your workspace rates differ. Validate the new deployment before cutting over, and keep a rollback option that doesn't depend on T4 remaining available.

## What one or two warm replicas cost for 30 days

A warm floor is the cleanest recurring estimate because it does not depend on request volume. One 30-day replica contains 43,200 billable minutes; two contain 86,400.

| GPU | One warm replica | Two warm replicas |
|---|---:|---:|
| L4:8x32 | $1,223.86 | $2,447.71 |
| A10G | $869.18 | $1,738.37 |
| H100 | $4,679.86 | $9,359.71 |
| B200 | $7,185.46 | $14,370.91 |

**Estimate assumptions:** public USD per-minute rates checked December 27; 43,200 minutes per replica for a 30-day month; one Baseten instance per replica; no traffic-driven replicas, image builds, model distribution surcharge, negotiated discount, credit, tax, or partial-month usage. Totals are rounded to cents only after multiplication.

This table does not say that two replicas are always necessary. Baseten's autoscaling guidance says one or more warm replicas avoid scale-from-zero, while two or more provide replica redundancy. The right floor depends on the service-level requirement. A development endpoint may accept zero. A latency-sensitive production endpoint may justify one. A service that must retain a warm replica while another fails or restarts may require two.

The [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) can vary the allocated-time assumption. Keep the unit straight: one replica for 100 hours and two replicas for 50 hours both consume 100 replica-hours before separately billed builder work.

## Baseten bills the workload lifecycle, not just inference

Baseten's [billing documentation](https://docs.baseten.co/organization/billing), rechecked December 17, says Dedicated Inference is metered by the minute while a workload runs on a node.

| Lifecycle phase | Billed? | Planning implication |
|---|---|---|
| Scheduling before a workload starts | No | Queue time before node work is outside the metered window |
| Image pull onto the node | No | Container transfer before start is unmetered |
| Model loading and engine initialization | Yes | Cold-start minutes count after the replica comes up |
| Request execution | Yes | Normal serving time |
| Idle warm replica | Yes | Readiness has a per-minute price even with no requests |
| Autoscaling termination window | Yes, until termination | Scale-down delay and staged removal belong in the forecast |
| Replica crash or OOM mid-request | Yes, until termination | Failed work can still consume paid minutes |
| Failed boot where the replica never came up | No | Zero running workload means zero replica minutes |
| Draining, cleanup, and node recycling after termination | No | Post-termination platform work is outside metering |
| Scaled to zero with no traffic | No | This is the zero-running-replica state |
| Development deployment (`baseten model push --watch`) | No, per billing reference | Do not extrapolate this exception to a published deployment |

An image build is a separate billable workload. Baseten meters the builder after that workload comes up, so a build failure inside a running builder is billed until it stops even if the serving replica never starts.

Baseten says deployment usage updates hourly. That is useful for reconciliation, but it is not an instant cost cutoff. Preserve deployment and instance identifiers, and account for image-builder workloads separately from serving replica-minutes.

## How to check a dedicated deployment's bill

**Billing API contract verified December 9, 2026; walkthrough not account-tested.** A forecast is not a meter reading. Baseten's [billing usage summary API](https://docs.baseten.co/reference/management-api/billing/gets-billing-usage-summary-for-a-date-range) exposes a per-deployment breakdown for dedicated usage, including billed minutes and compute cost. Use it to check the hardware charge without confusing credits with GPU efficiency.

### 1. Pin the instance and deployment

Record the exact SKU, published deployment ID, environment, and UTC test window. For the L4 row above, the exact SKU is `L4:8x32`. A similarly named instance with more CPU or RAM may have a different rate.

Export usage before and after the workload. If the deployment already has traffic, keep baseline activity separate; a fresh deployment makes attribution simpler. Record model-ready and termination times as well as request times, because startup and warm idle minutes are billable.

### 2. Retrieve a UTC calendar-day usage window

The documented read-only endpoint requires Bearer authentication and both `start_date` and `end_date`. The interval is **start-inclusive and end-exclusive**, and both dates are **normalized to midnight UTC**. It cannot exceed 31 days or begin before January 1, 2026 UTC. Supplying a 25-minute timestamp range does not create a 25-minute meter export; query complete UTC days and isolate the deployment instead. With an existing API key in `BASETEN_API_KEY`, this example exports one UTC day:

```bash
curl --fail --silent --show-error --get \
  'https://api.baseten.co/v1/billing/usage_summary' \
  --header "Authorization: Bearer ${BASETEN_API_KEY}" \
  --data-urlencode 'start_date=2026-11-06T00:00:00Z' \
  --data-urlencode 'end_date=2026-11-07T00:00:00Z' \
  --output baseten-usage.json
```

Replace the dates with UTC day boundaries covering your completed observation window. A test crossing midnight needs both days. Do not interpret a day-normalized export as a sub-hour billing trace. This command only retrieves usage; it does not launch or stop a deployment. HostFleet has not authenticated to this endpoint for this guide.

Select `dedicated_usage.breakdown[]` by the exact `billable_resource.id` and `kind: MODEL_DEPLOYMENT`, not just a friendly name. The resource record includes `is_deleted` and can carry `model_id`, `instance_type`, and `environment_name`. Those optional fields help disambiguate records; verify the SKU independently if it is absent. Do not add training or other usage categories to the dedicated deployment's hardware meter.

### 3. Keep compute, surcharges, and credits separate

| Export field | What it tells you | How to use it |
|---|---|---|
| Per-deployment `minutes` | Integer billed usage minutes | Multiply by the applicable exact per-minute instance rate |
| Per-deployment `compute_cost` | Compute charge for that resource | Compare with the minute-based estimate |
| Per-deployment `surcharge_cost` | Model distribution surcharge | Keep separate; the docs' example is not a universal surcharge percentage |
| Per-deployment `subtotal` | Subtotal for that resource | Read alongside compute and surcharge, not as an isolated GPU meter |
| Category `total`, `credits_used`, `subtotal` | Dedicated-usage total, credits applied, and post-credit subtotal | Separate gross usage from the amount left after credits |
| Per-deployment `daily[]` | Daily minute and cost breakdown | Split the observation by date when needed |

The documented amount fields can be numbers or decimal strings. Use decimal arithmetic for reconciliation rather than binary floating-point, and use an account-specific contracted rate if applicable.

**Worked estimate:** assume one `L4:8x32` deployment reports exactly 25 billable minutes, with no instance changes or discounts. At the December 27 exact instance-reference rate, its expected compute component is:

**25 × $0.02833 = $0.70825**, or about **$0.71** rounded to cents.

This is not a measured invoice or an all-in cost. Add any applicable distribution surcharge and separately attributable build work; apply credits separately. Compare at the precision returned by the API before rounding a display total to cents. If the exported compute amount differs, check the query window, SKU, negotiated rate, other replicas, and partial-minute rounding before assuming the provider overcharged.

### 4. Wait for usage refresh, but do not use it as a kill switch

Deployment usage updates hourly. After teardown, export the same window after an update and again after a later update. Unchanged exports are a useful operational check, not a documented final-settlement guarantee.

The documented summary has integer minutes and daily rows. It does not expose per-replica second-level meter events or establish the exact scale-down cutoff. Aggregate billed minutes can help attribute cost, but cannot prove cold-start latency or a second-exact idle tail. Keep lifecycle logs for those questions.

For a bounded test, use a separate wall-clock watchdog and the exact-deployment deactivation procedure below. Neither an hourly usage export nor Baseten's workspace budget provides an immediate hard spend cap for dedicated deployments.

## Short runs: check what rounds before pricing a burst

The [replica billing reference](https://docs.baseten.co/organization/billing#replica-lifecycle), checked December 9, says a replica that dies mid-request bills through termination and rounds up partial minutes. It also says a normally autoscaled replica bills through termination, but does not state whether ordinary partial minutes round per lifetime or how they aggregate. Don't apply the crash rule to every clean scale-down by default.

**Compute-only example, not measured:** Suppose one H100 deployment has ten nonoverlapping replica lifetimes, each lasting 16 minutes and 5 seconds from workload start to normal termination, within the same UTC day. This is total replica time, including startup and idle tail, not 16 minutes of predictions. Compare with one uninterrupted 2-hour, 40-minute, 50-second lifetime: both schedules total 9,650 assumed billable seconds.

| Hypothetical rounding model | Ten lifetimes | One uninterrupted lifetime |
|---|---:|---:|
| Round each lifetime up to a whole minute | 170 min / $18.42 | 161 min / $17.44 |
| Pool the deployment's seconds and round once for this window | 161 min / $17.44 | 161 min / $17.44 |

At the **December 17 H100 rate of $0.10833 per replica-minute**, the two models differ by **nine minutes, or about $0.97** before rounding the displayed totals. Neither row is a confirmed rule or an invoice bound. Both exclude builds, surcharges, credits, taxes, overlaps, crashes, and replacement replicas. If you haven't measured the time from workload start to termination, the rounding calculation is less useful than getting that window right: a ready timestamp misses billable initialization, while the last response misses the idle tail.

**Check existing history before paying for a test.** Look for a deployment with one SKU, a UTC day with no unrelated traffic or overlapping replicas, and existing lifecycle records for multiple normal terminations. Export the exact deployment's daily `minutes` and `compute_cost` after the usage refresh. Compare them with both calculations using the recorded lifetimes and your actual rate. A match is evidence for that deployment and day, not a universal billing rule: the API returns deployment totals, not per-replica meter events. If records lack actual workload-start or termination timestamps, or both calculations give the same total, the export cannot distinguish the models. Ask Baseten what it rounds before using a one-minute difference to justify a policy change.

## Default autoscaling settings create both a floor and a ceiling

Baseten's [autoscaling reference](https://docs.baseten.co/deployment/autoscaling/overview), checked December 9, publishes these standard defaults:

| Setting | Standard default | Cost or capacity effect |
|---|---:|---|
| Minimum replicas | 0 | Allows eventual scale-to-zero |
| Maximum replicas | 1 | Prevents a new deployment from adding a second replica until changed |
| Concurrency target | 1 | Initial target is one in-flight synchronous request per replica |
| Target utilization | 70% | Scaling uses request-slot occupancy, not GPU utilization |
| Autoscaling window | 60 seconds | Decisions average one minute of in-flight request load |
| Scale-down delay | 900 seconds | Replicas wait 15 minutes before each removal step |
| Maximum scale-down rate | 50% | No more than half of running replicas disappear per step |

These are standard defaults, not universal engine defaults: the current reference gives BIS-LLM a 300-second scale-down delay and 20% maximum scale-down rate. Development deployments have a fixed 0–1 replica range. Read back the actual deployment settings before applying the examples below.

The default **max_replica: 1** is easy to overlook. A deployment can have autoscaling enabled while still being unable to add a second replica. Raising that ceiling expands both capacity and the possible bill.

The autoscaler estimates desired replicas from average in-flight synchronous requests divided by concurrency target times target utilization, rounded up. Async requests are not included in that in-flight count. Raising concurrency can reduce replica count only if the model and engine have actually demonstrated that concurrency on the selected instance.

## One idle replica and an eight-replica burst are different tails

At the default 900-second delay, a one-replica deployment that has already crossed the scale-down threshold retains a nominal 15-minute reserve:

| GPU | One-replica 15-minute reserve |
|---|---:|
| L4:8x32 | $0.42 |
| A10G | $0.30 |
| H100 | $1.62 |
| B200 | $2.49 |

An eight-replica deployment is not eight times that single delay. With the default 50% maximum scale-down rate, the documented sequence retains eight replicas for 15 minutes, then four, then two, then one.

| Stage after the first timer begins | Replicas retained | Replica-minutes |
|---|---:|---:|
| First 15 minutes | 8 | 120 |
| Second 15 minutes | 4 | 60 |
| Third 15 minutes | 2 | 30 |
| Fourth 15 minutes | 1 | 15 |
| **Total** | — | **225** |

The resulting staged reserve is:

| GPU | 225-replica-minute reserve |
|---|---:|
| L4:8x32 | $6.37 |
| A10G | $4.53 |
| H100 | $24.37 |
| B200 | $37.42 |

**Estimate assumptions:** eight replicas were needed immediately before load fell to zero; the 60-second windowed average is already below the scale-down threshold when the first countdown starts; no request resets a timer; scale_down_delay stays at 900 seconds; maximum scale-down rate stays at 50%; minimum replicas is zero; and the same instance type is used throughout. The estimate excludes active serving time, billable model loading, builds, model distribution surcharges, tax, credits, and any extra partial-minute rounding.

The 225 replica-minutes are not a complete elapsed-from-last-request invoice prediction. The 60-second autoscaling window can postpone the first countdown. Returning traffic can reset a timer. A nonzero minimum replica stops the descent at that floor.

This is why a burst forecast should separate three buckets: replica-minutes while requests are active, startup minutes for new replicas, and the staged reserve after load falls.

## Scale-to-zero changes request behavior

Baseten's [request-lifecycle documentation](https://docs.baseten.co/deployment/autoscaling/request-lifecycle), rechecked December 10, says the routing layer parks synchronous requests by default when no replica is ready. The parking timeout uses the configured predict-timeout duration, 1,200 seconds by default. If no replica becomes ready in time, Baseten returns HTTP 500. If the request is forwarded in time, a separate predict timeout starts. These are server-side limits, not measured latencies; the caller can time out sooner.

The same guide documents HTTP 529 for a queue crossing its hard limit, with exponential backoff and jitter for retries. That overload signal is not proof that a deployment is starting from zero. The [model CLI reference](https://docs.baseten.co/reference/cli/baseten/model) lists a backpressure-policy flag, but the current request-lifecycle guide does not establish how a non-default policy behaves at zero replicas. Don't build a cold-start retry strategy around an assumed 529. Async inference follows a separate queue and retry path.

Use zero minimum replicas when the caller can tolerate the cold-start wait. Check the first-request latency against the caller's deadline using existing traces if available. If that first request must meet a deadline the cold path cannot reliably satisfy, budget a warm replica.

### When a finished async job still costs you a rerun

Baseten’s [async inference documentation](https://docs.baseten.co/inference/async.md), checked **December 28, 2026**, distinguishes three events: `/async_predict` accepts a job with HTTP 201, inference finishes, and the result reaches your app. Treat those as separate states. A successful inference can still leave you with no usable output.

- **Queue time is not an end-to-end deadline.** A job dispatched after 119 seconds under a 120-second queue limit can still take another 90 seconds to run. That’s about 209 seconds before delivery, too late for a 180-second application deadline. These are illustrative times. Check an absolute deadline in your job logic; an expired client deadline does not cancel GPU work. Baseten’s async cancel endpoint only cancels queued requests.
- **Delivery retries are not inference retries.** Baseten documents best-effort webhook delivery: one initial attempt and one retry on supported failures such as HTTP 503. Polling can tell you that inference succeeded but never returns the output. If both deliveries fail, polling cannot recover the bytes.

**Compute-only estimate:** Suppose 100 jobs each finish on the first inference attempt and the batch consumes 200 billed replica-minutes on one-GPU `L4:8x32`. Five successful jobs lose their webhook results. If you rerun those five and they consume two additional billed replica-minutes each, the total rises from **$5.67 to $5.95** at the [documented rate](https://docs.baseten.co/deployment/resources.md#instance-type-reference) of **$0.02833 per replica-minute** (exact SKU rechecked **December 28, 2026**). That’s **$0.28** in added compute, not a webhook fee. This is hypothetical: replica time can be shared across requests, and actual marginal time may differ. The estimate excludes storage, extra warm or startup time beyond the assumed billed minutes, distribution surcharges, tax, and credits.

If losing a result would trigger another paid run, write the output to controlled storage before reporting success. Keep your application job ID separate from Baseten’s request ID, record their mapping, and make the webhook handler safe to repeat. Count a job as successful only once its output is durable and meets the application’s deadline. Before running a paid test, simulate a receiver returning 503 twice: the saved output should still be retrievable without resubmitting inference. If you have only a success status and no saved output, mark the result as missing rather than treating it as recovered.

## Explicit wake-up moves the wait; it does not erase billing

Baseten's [scaling guide](https://docs.baseten.co/deployment/manage/scaling) documents an explicit wake endpoint. A deployment moves from SCALED_TO_ZERO through WAKING_UP to ACTIVE. With a minimum replica count of zero, a woken deployment heads back toward zero after the scale-down delay if no request arrives.

A cautious runbook is:

1. Wake shortly before the known traffic window.
2. Poll until the deployment reports ACTIVE.
3. Send work and retain the deployment, instance, and request identifiers.
4. Confirm the replica returns to the intended floor.
5. Reconcile the hourly-updated usage export later.

Pre-waking can move cold-start latency out of the user request path, but startup and the later warm tail remain billable. Baseten publishes no universal cold-start duration. Its [startup guide](https://docs.baseten.co/deployment/autoscaling/startup-times.md) separates acquiring resources, pulling the image, pulling BDN weights when applicable, and loading the model. Engine initialization is part of model loading; the dominant phase depends on the image, artifacts, engine, and hardware. Do not equate every startup phase with metered time: use the billing reference's workload-start boundary.

## Scheduled prewarming: compare extra billed minutes, not clock lead

[Baseten autoscaling schedules](https://docs.baseten.co/deployment/autoscaling/schedules.md), checked December 17, let an environment use different scaling settings during a recurring or one-time window without external cron. For a predictable opening burst, you can keep the default minimum at zero and set the scheduled minimum to one. The window includes its start and excludes its end. Outside all windows, the environment defaults resume. Recurring windows use the environment timezone; there are up to ten schedules per environment, and windows must be at least five minutes and either touch or have a gap of at least five minutes. They cannot overlap.

**A schedule start is not a ready timestamp.** A deployment, model load, rolling promotion, or migration can defer applying the settings. Even after they take effect, a replica has to start and become ready if none was running. At the other end, the schedule reverting to a zero minimum does not mean the replica has already terminated. Confirm readiness before shifting traffic; check termination and account for the scale-down tail separately.

**Compute-only estimate, not a measured bill:** Suppose a single scheduled replica consumes exactly **10 additional metered minutes** compared with leaving the same deployment at its usual zero floor. At the December 27 reference rate for `L4:8x32`, 10 × $0.02833 = **$0.28330**. The calculation excludes builds, surcharges, credits and taxes. Include any change in the termination tail in the additional metered minutes. A ten-minute scheduling lead does not establish ten extra billable minutes: the baseline also starts a workload if traffic arrives, and the meter excludes pre-start scheduling and image pulls.

Use existing startup traces to choose an initial lead, then compare the first-burst wait and errors with and without prewarming. Keep model version, instance and traffic pattern comparable. Record UTC window start, settings activation when observable, replica creation, readiness, first request, window end and replica termination. Use hourly-updated usage records for an isolated deployment or nonoverlapping UTC billing days to compare metered minutes. If the records cannot isolate the two periods, report the latency comparison separately rather than inventing a per-window bill.

## The workspace budget does not stop Dedicated Inference

Baseten's billing page, rechecked December 9, says a monthly workspace budget sends notifications at 75%, 90%, and 100%. Enabling enforcement rejects Model API requests after the threshold, but enforcement does **not** stop Dedicated Inference deployments or training jobs. They continue running and accruing charges.

For Dedicated Inference, treat the workspace budget as an alert. The effective controls are:

- minimum replicas for the fixed warm floor;
- maximum replicas for the scale-out ceiling;
- scale-down delay and maximum scale-down rate for the tail;
- explicit deactivation or deletion when service should stop; and
- independent monitoring of hourly-updated usage.

Baseten says new workspaces receive starting credits but does not publish one fixed amount in the checked billing documentation. It also says there is no perpetual free tier. The [GPU cloud free-credits guide](https://hostfleet.net/gpu-cloud-free-credits-2026/) separates exact public offers from variable or unpublished credits.

## How to stop Baseten compute spend without relying on deletion

**Lifecycle and CLI documentation checked November 7, 2026; commands not account-tested.** Baseten's [deployment lifecycle guide](https://docs.baseten.co/deployment/manage/lifecycle) makes an important distinction:

| Action | What it does | What it does not establish |
|---|---|---|
| Set `min_replica: 0` | Allows an idle deployment to scale down | Does not disable the endpoint; new requests can wake it |
| Deactivate the deployment | Releases replicas, retains configuration, and makes requests fail with 400 | Does not provide a second-exact invoice cutoff or prove separate builders stopped |
| Delete one deployment | Removes an eligible version | Cannot remove the only deployment of a model or an environment-bound deployment |
| Delete the whole model | Removes all its deployments | Is not appropriate for a shared model containing other services |
| Terminate one replica | Stops that specific replica | Does not deactivate the deployment or change its desired replica policy |

### 1. Freeze the identities before testing

Use an isolated, wholly disposable model for a cleanup experiment. Record the exact model, deployment, instance, and build identifiers before sending traffic. Pin the intended hardware explicitly:

```yaml
resources:
  instance_type: "L4:8x32"
```

When `instance_type` is set, Baseten ignores the other resource fields. Its resource guide also says changing a published deployment's hardware in the dashboard **creates a copy**. Promotion can return a different deployment ID before an environment switches to it. Do not keep using an old ID or assume one replica maximum means only one billable workload across deployment copies and builds.

For a bounded test, avoid promotions, hardware changes, deployment pushes, and CI runs after identities are frozen. Autoscaling updates apply asynchronously; read back the settings before treating them as effective. If a promotion is needed, reconcile the response's deployment ID with the environment's current deployment before continuing.

### 2. Deactivate the exact deployment, then check its state

With the [Baseten CLI](https://docs.baseten.co/reference/cli/baseten/model) already authenticated, replace these values with the recorded IDs. This action interrupts service; it is for the deployment you intend to stop:

```bash
MODEL_ID='replace-with-model-id'
DEPLOYMENT_ID='replace-with-deployment-id'

baseten model deployment deactivate \
  --model-id "$MODEL_ID" \
  --deployment-id "$DEPLOYMENT_ID" \
  --yes --output json

baseten model deployment describe \
  --model-id "$MODEL_ID" \
  --deployment-id "$DEPLOYMENT_ID" \
  --output json
```

The CLI requires `--yes` when stdin is not a terminal. Preserve both outputs and independently check the exact deployment until its status is `INACTIVE`; capture replica inventory and logs as well. Baseten says the transition takes a few seconds, but that is a documentation statement, **not a measured teardown SLA or a worst-case deadline**. A successful response or `INACTIVE` is not a second-exact billing timestamp. Check any separate image-builder workload independently.

### 3. If single-deployment deletion is blocked, do not launch another version just to unlock it

The only deployment of a model and any deployment associated with an environment cannot be deleted individually. For a retained model, leave the intended deployment deactivated. For a model proven wholly disposable, whole-model deletion removes all its deployments:

```bash
# Irreversible: only for the isolated model you intend to discard in full.
baseten model delete --model-id "$MODEL_ID" --yes --output json
```

Do not run that command against a shared model. Verify absence through authenticated model/deployment inventory, and verify builders finished or stopped separately. A generic 404 alone does not distinguish successful cleanup from a wrong identifier or permission problem. If deletion fails, keep pursuing cleanup; an exhausted test allowance is not a reason to leave compute running.

### 4. Reconcile later; do not call a compute estimate a spend cap

At the December 27 rate for `L4:8x32`, **25 billed minutes × $0.02833 = $0.70825**. Compute alone would already exceed a hypothetical $0.50 target by **$0.20825**. That is before any additional startup, builder work, overlapping deployments, cleanup delay, surcharges, or partial-minute rounding.

A wall-clock watchdog is useful only if it can actually execute and verify the stop path. Without independently bounded exposure for every billable workload, this guide cannot establish a hard sub-dollar ceiling. Do not invent a cleanup reserve from the documented few-second transition.

After stopping, collect the same UTC-day, exact-ID usage export after an hourly refresh and again later. Keep compute, builder costs, distribution surcharges, and credits separate. Two unchanged exports help reconciliation but do not establish final settlement. The next step before a paid test is read-only account verification: exact quote, permissions and CLI support, disposable ownership, usage attribution, and a stop path covering every running workload.

## Three budgeting examples

### Sporadic L4 endpoint

Assume the complete observed lifecycle totals 100 replica-hours across startup, serving, and scale-down tails.

**100 hours × $1.6998/hour = $169.98**

Estimated instance charge for `L4:8x32`: **$169.98**, excluding separately metered image-builder work and any applicable model distribution surcharge. The 100 hours are an assumption, not measured Baseten usage.

### One always-warm H100

Assume one H100 replica runs all 43,200 minutes in a 30-day month.

**43,200 × $0.10833 = $4,679.86**

Estimated instance charge: **$4,679.86** before scale-out, builds, model distribution surcharges, credits, or tax.

### Two warm H100 replicas plus an eight-to-two burst

A minimum of two means an eight-replica burst will scale only to two, not zero. The total replica cost during the two 15-minute retention stages is:

**(8 × 15 + 4 × 15) × $0.10833 = $19.50**

But two replicas are already included in the fixed floor during those 30 minutes. The incremental burst tail above that floor is:

**((8 − 2) × 15 + (4 − 2) × 15) × $0.10833 = $13.00**

Use **$13.00** as the incremental burst-tail estimate on top of the **$9,359.71** two-replica monthly floor. The larger $19.50 figure is the total cost of all replicas during those two intervals, not an extra charge beyond the floor.

**Estimate assumptions:** the windowed average is already below the threshold when the timer begins; no new traffic; default 15-minute delay and 50% removal cap; the floor remains two; no startup, active serving, builder work, model distribution surcharges, credits, or tax. This example shows why a nonzero floor changes the cascade rather than simply adding a fixed line to the zero-floor tail.

If the buying question is raw accelerator rental rather than a managed inference control plane, compare the bill with the [H100 rental price table](https://hostfleet.net/h100-rental-price-per-hour-2026/) and [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/). The products are not interchangeable, so a lower VM rate is not an equal-service savings claim.

## Baseten pricing verdict

Check the rate for the exact instance and budget for the full replica lifecycle, not just successful prediction time.

- On December 27, the public card and exact instance reference agreed on the listed L4 rate; use the exact selector `L4:8x32` when checking your workspace quote. The older L4:4x16, T4, and A100 rates are historical, not current quotes.
- If you are replacing T4, compare the exact L4 and A10G workspace rates and billed minutes before cutting over.
- Native schedules can prewarm a predictable burst, but schedule start is not readiness, and window end is not a billing cutoff.
- One continuously warm replica costs about $869 to $7,185 per 30 days across the quoted scenarios; a two-replica floor doubles those estimates.
- Model loading, engine initialization, warm idle time, and termination delay can all be billable.
- The standard default can scale to zero but cannot scale beyond one replica until maximum replicas is raised.
- Once windowed load is below the threshold, an eight-to-zero descent can retain 225 replica-minutes across four default delay stages.
- By default, a synchronous request can wait for capacity at zero replicas and receive HTTP 500 if the parking timeout expires. The documented HTTP 529 indicates hard-limit queue overload, not a confirmed cold start.
- Baseten explicitly rounds up partial minutes for mid-request replica failures. For normal scale-down, use rounding scenarios rather than treating a per-lifetime rule as confirmed.
- The usage API separates deployment compute, distribution surcharges, and category credits; integer minute totals do not prove second-exact lifecycle timing.
- Scale-to-zero can wake again; deactivation releases replicas and rejects requests.
- Single-deployment deletion cannot remove an environment-bound or sole deployment; a disposable model needs a whole-model cleanup path.
- Billing usage windows are UTC calendar-day intervals, not arbitrary sub-hour meter traces.
- A workspace budget does not stop Dedicated Inference GPUs.

Choose the exact instance, set the minimum floor from the latency and redundancy requirement, cap maximum replicas from tested throughput, and forecast the full replica lifecycle. Baseten can be economical for bursty managed inference when scale-to-zero is acceptable. It can also create a substantial recurring floor when low latency or redundancy requires warm capacity.

## Sources

**Checked December 27, 2026:** Dedicated Inference card, exact instance reference, T4 retirement notice, and workspace price API documentation. L4 catalog history comes from the December 17 and 24 captures. The crossover is derived from public documentation; no pilot, authenticated price query, or invoice check was run.

**Checked December 17, 2026:** native schedules, startup phases and workload metering. **December 15, 2026:** historical T4 and A100 price observations. **Checked December 10, 2026:** synchronous request lifecycle and the CLI backpressure-policy flag. **Checked December 9, 2026:** billing, budget, billing API, and standard autoscaling documentation. **Checked November 7, 2026:** wake behavior, deactivation/deletion restrictions, and cleanup CLI commands. No paid run, account-level export, or benchmark was performed.

- [Baseten instance reference](https://docs.baseten.co/deployment/resources) — exact SKU prices and allocations, T4 retirement notice, instance-type precedence, and hardware-change copies
- [Baseten pricing](https://www.baseten.co/pricing/) — current public Dedicated Inference pricing table
- [Baseten billing and usage](https://docs.baseten.co/organization/billing) — workload metering, builds, usage refresh, credits, and budget scope
- [Baseten billing usage summary API](https://docs.baseten.co/reference/management-api/billing/gets-billing-usage-summary-for-a-date-range) — UTC-day normalization, date bounds, resource IDs, minutes, compute, surcharges, and credits
- [Baseten autoscaling overview](https://docs.baseten.co/deployment/autoscaling/overview) — standard and engine-specific defaults, staged scale-down, and scaling inputs
- [Baseten autoscaling schedules](https://docs.baseten.co/deployment/autoscaling/schedules.md) — window constraints, settings changes, and readiness caveats
- [Baseten startup times](https://docs.baseten.co/deployment/autoscaling/startup-times.md) — startup phases and measurement guidance
- [Baseten request lifecycle](https://docs.baseten.co/deployment/autoscaling/request-lifecycle) — default parking, overload responses, retries, and timeouts
- [Baseten scaling guide](https://docs.baseten.co/deployment/manage/scaling) — asynchronous updates, readback, scale-to-zero, and explicit wake
- [Baseten deployment lifecycle](https://docs.baseten.co/deployment/manage/lifecycle) — deactivation, status, promotion IDs, and deletion restrictions
- [Baseten model CLI reference](https://docs.baseten.co/reference/cli/baseten/model) — backpressure-policy flag, exact-ID operations, JSON output, and noninteractive confirmation flags

HostFleet's live GPU dataset retains its September 24, 2026 dataset-wide date. The December 27 source checks in this guide supersede its older Baseten inputs where noted; the dataset is not a live vendor quote. Hourly equivalents and scenario totals are derived from the raw per-minute rates, not the rounded hourly display values.
