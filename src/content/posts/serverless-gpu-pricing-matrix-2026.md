---
title: "Serverless GPU pricing 2026: H100 rates and L4 replica costs"
description: "Compare dated H100 prices, Cloud Run L4 redundancy costs and quota rules, and Hugging Face replica costs."
pubDate: 2026-04-21
updatedDate: "2026-12-30"
category: "ai-hosting"
author: Alex Harmon
draft: false
---
*Affiliate disclosure: HostFleet may earn a commission if you sign up through links on this page. That never changes the analysis. Read the live [HostFleet about page](https://hostfleet.net/about/) for methodology and affiliate-policy context.*

This source-backed comparison uses dated provider documentation and public list rates, not measured bills.

> **Hugging Face Inference Endpoints, one GCP L4:** December 23, 2026 list rate, scheduling and replica monitoring docs checked; no account quote or measured bill<br>
> **Cloud Run GPU services, Iowa:** December 19, 2026 list rates and billing minimum checked; service configuration and lifecycle docs checked December 18; whole-GPU compute estimates include CPU and RAM; Iowa L4 rates, redundancy, quota and SLA rechecked December 30<br>
> **Azure Container Apps T4, West Europe:** December 13, 2026 retail meter and lifecycle check; estimates exclude credits and non-compute charges<br>
> **RunPod H100 PRO Flex rate checked:** November 20, 2026<br>
> **Northflank GPU, CPU and memory list rates rechecked:** December 11, 2026; **hourly usage references checked:** December 10, 2026<br>
> **Price dates:** November 4 comparison set, with subsequent rate checks noted by product; Modal rechecked December 12; CoreWeave updated December 11<br>
> **Northflank H100 count listing:** December 9 capture (06:31:25 UTC) lists 1/2/4/8; December 10 reviewer fetches and the December 11 recheck show eight only. No account availability or universal minimum was established<br>
> **RunPod lifecycle, console/REST v2 defaults and worker API contracts:** November 3, 2026 source checks retained<br>
> **Other lifecycle checks retained:** Modal cold-start guide December 12 (scaling and billing guides October 15); Salad October 23; Northflank scaling October 14; remaining dates beside sources<br>
> **Currency and estimates:** USD list prices before tax; 720 billable hours is a planning scenario, not a monthly quote<br>
> **Evidence mode:** Official-source comparison with transparent arithmetic. HostFleet did not benchmark cold starts, throughput, capacity, reliability, or settled invoices.

# Serverless GPU pricing in 2026: rates, idle costs and shutdown traps

Serverless GPU pricing is not just an hourly-rate comparison. The bill depends on model startup, retained idle capacity, retries and whether workers have actually stopped. **This is an official-source comparison with calculated estimates, not a cold-start, throughput or invoice benchmark.** For a dedicated Hugging Face GCP L4 endpoint, an eight-hour daily replica schedule models **$168 for 30 days before extra billed minutes**, versus **$504 for one continuously billed replica**. The Cloud Run comparison uses whole-instance prices: an Iowa L4 service at the minimum full-GPU configuration costs an estimated **$1.05 per allocated hour without GPU zonal redundancy, or $1.42 with it**. The December 13 Azure Container Apps example shows why an idle West Europe T4 replica can still cost $2.13 per allocated hour before credits. The dated Northflank reconciliation below shows how to distinguish a missing usage line from zero usage. No GPU was provisioned and no account billing data was accessed.

The tables separate seven application-level H100 products and Northflank's H100 component input from Salad's consumer GPUs. Their headline rates are not interchangeable: Koyeb bundles an application instance, Northflank publishes a GPU component, Modal meters surrounding CPU and memory separately, and Baseten and Replicate sell managed deployment capacity.

**RunPod’s H100 PRO Flex rate is $5.89/hour, checked November 20, up from this page’s November 4 $5.39 observation.** That adds an estimated **$360 over 720 billed worker-hours**. Job status still is not billing status: the following lifecycle interpretation retains its November 3 source checks. The console's scaled-down **Idle** worker is unbilled; the REST v2 API's **idle** summary describes ready workers polling for jobs. A zero `summary.running` count is therefore not proof of zero billed compute. The console also defaults to a five-second idle timeout, versus ten seconds in REST v2. These are sourced contract differences, not observations from a rented GPU.

Salad's prices were rechecked November 4; its October 23 lifecycle checks remain separately dated: RTX 4090 Lowest **$0.16/GPU-hour** and RTX 5090 Lowest **$0.25/GPU-hour**. Cancelling a dispatched job does not stop its work, a stopped group can still have running instances, and exhausted prepaid credit is not a hard spending cap.

HostFleet's [live GPU pricing table](https://hostfleet.net/gpu-pricing/) covers 21 providers. Its dataset-wide verification date remains **September 24, 2026**. The mixed-date shortlist below builds on the November 4 price pass, with newer checks noted beside the relevant rows. It is not a fresh all-provider cheapest-price audit. Northflank’s December 9 public H100 row lists one, two, four and eight GPUs; December 10 and 11 captures show eight only. Account availability is unverified. Public list prices are not purchase quotes. The Azure T4, Cloud Run and Hugging Face L4 estimates use separate first-party price tables. They do not add rows to HostFleet’s dataset or change the H100 ranking.

Before choosing an H100, confirm that 80 GB is appropriate for the weights, quantization, runtime overhead, KV cache, context, and concurrency. The [open-model VRAM guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) is the sizing step; this page starts after the hardware requirement is known.

## The short buying answer

| Need | Strong starting point | Why | Boundary to test |
|---|---|---|---|
| Lowest complete H100 headline in the retained Nov. 4 set | **Koyeb** | $2.50/hour includes one H100, 15 vCPU, 180 GB RAM, and 320 GB disk | Five-minute default idle period; public-preview and protocol restrictions |
| Short configured worker tail | **RunPod Serverless Flex** | Console default 5 seconds; REST v2 default 10 seconds | Check scaler compatibility and stored settings; API idle/job counts do not prove the worker is unbilled |
| Tunable idle retention | **Modal** | Maximum idle window is configurable from two seconds to 60 minutes (60 seconds by default) ([cold-start guide](https://modal.com/docs/guide/cold-start)) | GPU, CPU, and memory can remain billable during retention |
| Managed wake from zero replicas | **Baseten** | Synchronous requests [wait for a ready replica by default](https://docs.baseten.co/deployment/autoscaling/request-lifecycle); there is also an [explicit wake endpoint](https://docs.baseten.co/deployment/manage/scaling) | Parking timeout returns HTTP 500; HTTP 529 means the queue crossed its hard limit, not a zero-replica policy. Confirm normal scale-down rounding. |
| Private managed deployment with a zero minimum | **Replicate** | Default minimum is zero | Idle shutdown is only described as “a few minutes” |
| Predictable daily serving window on a 24 GB GPU | **Hugging Face Inference Endpoints** | A daily schedule can raise the minimum to one replica and then return it to zero | A scheduled start triggers scaling, not readiness; price off-window activity separately |
| Retryable work that fits a consumer GPU | **Salad Lowest** | RTX 4090 $0.16/GPU-hour; RTX 5090 $0.25/GPU-hour, with included vCPU/RAM; checked Nov. 4 | Different hardware from H100; most interruptible tier; job cancellation and group stop acknowledgements do not prove zero workers |

The recommendation depends on product shape, not just the smallest number. Koyeb had the lowest complete H100 bundle in the November 4 comparison; its rate was not rechecked in this refresh. Northflank's $2.74/GPU-hour is a component rate, not a complete deployment quote. Public captures conflict on H100 count options: one lists 1/2/4/8, while others show eight only. One- and eight-H100 scenarios therefore cost $2.74 and $21.92/hour GPU-only respectively; neither is confirmed account-orderable. Required CPU and memory are additional. Salad is much cheaper only because it is a different accelerator and interruption model. Cloud Run’s L4 and RTX PRO 6000 Blackwell examples are outside the H100 ranking. The Iowa table below includes their required CPU and memory rather than comparing the GPU meter alone.

### Burst or warm? One H100, 1,000 successful short jobs

**Estimated, not benchmarked (December 4, 2026):** For 20 hourly bursts of 50 successful image embeddings on the same Baseten H100, assuming each replica lifetime rounds up, **scale to zero costs $41.17 per 1,000 successes; one warm replica costs $130.10**. Choose zero on compute cost if the first request can wait for startup and provisioning; keep one replica warm if it must be ready.

**Public rate and docs rechecked December 6, 2026:** [Baseten Dedicated Inference](https://docs.baseten.co/deployment/resources#instance-type-reference) lists the H100 (80 GiB) at **$0.10833 per replica-minute** (USD, $6.4998/hour). [Billing](https://docs.baseten.co/organization/billing#replica-lifecycle) covers model load and warm idle, not time at zero or scheduling and image pulls before startup; it explicitly rounds up partial minutes when a replica dies mid-request. [Standard autoscaling](https://docs.baseten.co/deployment/autoscaling) defaults to a 60-second traffic window and a 900-second scale-down delay. The **960-second billed tail below is an assumption**, not a guaranteed sum of those settings.

**Calculator inputs (no prefill):** One identical H100, serving image and input; serial execution at **2 seconds per attempt**. Each burst has 50 successes plus **two failed first attempts**, each immediately retried once on the same replica. That’s 1,040 attempts for 1,000 distinct successes. Use **20 seconds of billed startup** per activation and **960 seconds of billed tail** after the last response, with min/max replicas **0/1** versus **1/1**. With **3,600 seconds between burst starts**, the window has 20 full slots (20 hours), including the final tail. The warm replica starts 20 seconds before the first arrival and is fully stopped at the end of the window.

- **Scale to zero:** `20 × ceil((20 + (50 + 2) × 2 + 960) / 60) = 380 replica-minutes`.
- **Warm:** `ceil((20 × 3,600 + 20) / 60) = 1,201 replica-minutes`. Multiply each total by $0.10833. At hourly spacing, cutting startup to 10 seconds, cutting the tail to 900 seconds, or removing both retries per burst each lowers scale-to-zero to **$39.00** on its own; warm stays at **$130.10**.

**Break-even:** With the baseline inputs, warm is cheaper at **1,085–1,136 seconds** between bursts, costs the same at **1,137–1,139 seconds**, and scale-to-zero is cheaper at **1,140 seconds (19 minutes) or more**. At **1,084 seconds or less**, model replica reuse instead: the independent-burst estimate needs a gap longer than the 1,084-second billed lifetime. The crossover assumes rounding up each lifetime even on normal scale-down. Baseten’s cited rounding example is for a replica dying mid-request; if fractional minutes are pooled across bursts instead, warm is never strictly cheaper at valid baseline gaps.

The estimate includes host CPU/RAM with the instance, but excludes image builds, separate storage/egress or extra services, orchestration, tax, credits/discounts, restarts, late termination and permanent failures. Unbilled queue/provisioning can still add latency. No GPU was rented or invoice measured. The affiliate disclosure above applies; the calculator link is not an affiliate link.

<a id="gpu-matrix-burst-warm-cta" href="/gpu-cloud-cost-calculator-2026/#use-the-calculator-before-launch">Use these inputs with the GPU cost calculator</a>

<script>
(() => {
  const link = document.getElementById("gpu-matrix-burst-warm-cta");
  if (!link) return;
  const report = () => {
    if (typeof window.gtag !== "function") return;
    const params = {
      link_id: "matrix_gpu_calculator",
      page: location.pathname,
      destination: link.pathname,
    };
    if (location.hash === "#hos6-synthetic") {
      params.debug_mode = true;
      params.test_traffic = 1;
    }
    window.gtag("event", "gpu_matrix_calculator_click", params);
  };
  link.addEventListener("click", report);
  link.addEventListener("auxclick", (event) => {
    if (event.button === 1) report();
  });
})();
</script>

## Eight selected H100 price inputs

Per-second prices are multiplied by 3,600 and per-minute prices by 60. The hourly equivalent is a comparison aid, not a replacement for the provider's native billing unit.

| Provider and product | Native public rate | Hourly equivalent | Product boundary | Official source and check date |
|---|---:|---:|---|---|
| **Koyeb H100 Service** | $2.50/hr | **$2.50/hr** | One H100 80 GB instance with 15 vCPU, 180 GB RAM, and 320 GB disk | [Koyeb pricing](https://www.koyeb.com/pricing), Nov. 4, 2026 |
| **Northflank managed-cloud H100** | $2.74/GPU-hr | **$2.74/GPU-hr; $21.92/hr for 8 GPUs** | Conflicting H100 count listings; 8 GPUs is a selected observed scenario, not a proven minimum; CPU, memory, disk and egress extra | [Northflank pricing](https://northflank.com/pricing), Dec. 11, 2026 |
| **Modal H100 Function** | $0.001192/sec | **$4.2912/hr** | GPU allocation; CPU, memory, and storage use separate meters | [Modal pricing](https://modal.com/pricing), Dec. 12, 2026 |
| **Fal custom deployment** | $4.50/hr | **$4.50/hr** | Public custom-deployment list rate; commitments excluded | [Fal pricing](https://fal.ai/pricing), Nov. 4, 2026 |
| **RunPod Serverless H100 PRO** | $5.89/hr | **$5.89/hr** | Flex worker price, not an exact-card VM reservation | [RunPod pricing](https://www.runpod.io/pricing), Nov. 20, 2026 |
| **Replicate private Deployment** | $0.001525/sec | **$5.49/hr** | Online managed Deployment instance, including setup and idle time | [Replicate pricing](https://replicate.com/pricing), Nov. 4, 2026 |
| **CoreWeave Inference** | $8.07/GPU-hr | **$8.07/GPU-hr** | Single-GPU inference-platform rate, not a VM quote; separate eight-GPU on-demand instance is $64.56/hr | [CoreWeave pricing](https://www.coreweave.com/pricing), Dec. 11, 2026 |
| **Baseten Dedicated Inference** | $0.10833/min | **$6.4998/hr** | Managed workload time; normal scale-down rounding unconfirmed | [Baseten pricing](https://www.baseten.co/pricing/), Nov. 4, 2026; unchanged Dec. 6 |

The range is **$2.50 to $8.07 per H100 hour equivalent**, using the dated inputs above; it is not a freshly checked market-wide range. Northflank's normalized per-GPU number does not establish an orderable one-GPU container or an eight-GPU minimum. Host resources, management layer, access model, scaling policy, and included storage differ. The [H100 rental price guide](https://hostfleet.net/h100-rental-price-per-hour-2026/) is the broader comparison for VMs, Pods, hardware variants, and more providers.

## What one continuously billable month costs

The following sensitivity case assumes one listed allocation remains billable for 720 hours: one GPU for each product, with separate conditional one- and eight-GPU Northflank cases because its public count rows conflict. Neither Northflank case is a verified minimum or an account quote. It is not a forecast for a service that reliably reaches zero.

| Product | Allocation rate on its dated check above | 720-hour estimate |
|---|---:|---:|
| Koyeb H100 Service | $2.50/hr | **$1,800.00** |
| Northflank H100, conditional 1-GPU scenario | 1 × $2.74 = $2.74/hr | **$1,972.80 plus CPU and memory** |
| Northflank H100, selected observed 8-GPU scenario | 8 × $2.74 = $21.92/hr | **$15,782.40 plus CPU and memory** |
| Modal H100 Function | $0.001192/sec | **$3,089.66 plus CPU and memory** |
| Fal H100 custom deployment | $4.50/hr | **$3,240.00** |
| RunPod Serverless H100 PRO | $5.89/hr | **$4,240.80** |
| Replicate private H100 Deployment | $0.001525/sec | **$3,952.80** |
| CoreWeave Inference H100 | $8.07/GPU-hr | **$5,810.40** |
| Baseten H100 deployment | $0.10833/min | **$4,679.86** |

Each estimate is the official rate at its stated verification date multiplied by 720 hours, with conversion performed before rounding. RunPod’s November 20 input adds **$360.00 over 720 hours** compared with this page’s November 4 observation: `($5.89 − $5.39) × 720`. Its historical October 15 input was $4.79/hour; the November 4 $5.39 input yielded $3,880.80 for the same duration. The new rate is **9.28% higher** than November 4. At 100 billable worker-hours, the estimate is **$589.00**, up $50.00. These are worker-hours summed across billed allocations, not necessarily elapsed endpoint hours. This is a difference between dated public observations, not an announced effective date. Tax, commitments, credits, extra replicas, retries, storage, networking, and surrounding resource meters are excluded unless the product bundle explicitly includes them. Replace 720 with observed billable duration in the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/).

## Scale-to-zero and idle-cost matrix

The useful question is not whether a product can display zero replicas. It is which phases remain billable before and after useful inference.

| Product | Can the checked product reach zero automatically? | Documented default after traffic | Derived allocation reserve | Main caveat |
|---|---|---:|---:|---|
| **RunPod Flex** | Yes, with zero Active workers | Console 5 seconds; REST v2 10 seconds, where idle timeout applies | **$0.008181 / $0.016361** for 5/10 seconds at the Nov. 20 H100 rate | Request-count queue scaling rejects idleTimeout; billed startup and waiting are separate from unbilled console Idle |
| **Modal Function** | Yes; zero is default without warm minimums | [60-second default maximum idle window](https://modal.com/docs/guide/cold-start) | **$0.071520 GPU upper bound** at the Dec. 12 H100 rate | Idle GPU reservation and residual memory can bill; CPU/memory meters are separate; the window is a maximum, not guaranteed retention |
| **Koyeb GPU Service** | Yes for eligible Internet-facing Services | 5-minute idle period | **$0.2083** at the Nov. 4 H100 rate | Public preview; open connections and HTTP/2 affect sleep or wake behavior |
| **Baseten Dedicated Inference** | Yes when `min_replica` is zero | 900-second scale-down delay | **$1.6250** at the Nov. 4 H100 rate | Model load and engine initialization bill; removal can be staged |
| **Replicate Deployment** | Yes when minimum instances are zero | “A few minutes” | **$0.0915 per observed online minute** at the Nov. 4 H100 rate | No numeric public cooldown, so no fixed tail total is defensible |
| **Northflank managed GPU service** | Automatic zero is not established; manual zero is documented | 5-minute moving downscale window, not a fixed billed tail | **$0.2283 / $1.8267 GPU-only for conditional 1 / selected observed 8 H100s for an assumed five minutes**, Dec. 11 rate; account count unverified | CPU and memory are additional; zero makes the service unavailable; aggregate GPU-hours do not identify a per-replica cutoff |
| **Fal custom deployment** | Yes with the documented zero default | 60-second idle window plus up to 5 seconds termination grace | **$0.08125** if both intervals are fully consumed at the Nov. 4 H100 rate | SETUP, IDLE, RUNNING, DRAINING, and TERMINATING bill |
| **CoreWeave Inference** | Not evaluated in this lifecycle refresh | Not evaluated | Not estimated | The price row is retained without inventing a zero-capacity policy |
| **Azure Container Apps serverless GPU (T4/A100)** | Yes with zero minimum and a working scale trigger | No fixed billed HTTP tail established; the KEDA example is not a GPU billing clock | **$0.1773** for an assumed 300 active-rate seconds on one West Europe T4 replica (Dec. 13) | GPU, active vCPU and active memory meters; idle GPU replicas do not qualify for the reduced idle rate |
| **Cloud Run GPU service (whole L4 or RTX PRO 6000)** | Yes with a zero minimum; request-driven wake | At most 15 minutes idle after a request without a minimum; not a fixed cooldown | **$0.26163 / $0.35541** for 900 idle seconds on one Iowa L4 (without / with GPU zonal redundancy, rates rechecked Dec. 19) | GPU, CPU and memory bill for the instance lifecycle, with a 60-second minimum per instance; startup, shutdown and other instances are separate |
| **Hugging Face Inference Endpoints (GCP L4 x1)** | Yes, in a zero-minimum schedule entry with a scale-to-zero timer | Example uses a configured 15 minutes, not a measured tail or default | **$0.175** if 15 extra replica-minutes are metered at the Dec. 23 rate | A positive minimum starts scaling, not readiness; a zero-minimum entry does not prove immediate teardown |

These are arithmetic planning values, not measured charges. RunPod lifecycle and REST v2 contracts were rechecked November 3 and the Modal cold-start guide December 12 (Modal scaling and billing guides October 15); Koyeb August 28; Northflank October 14; Baseten September 1; Replicate September 4; and Fal September 8. Rate dates are shown in the H100 table, including the December 11 Northflank recheck and December 6 Baseten confirmation, plus the December 12 Modal rate recheck. The Northflank five-minute amounts are conditional allocation scenarios, not proven minimum charges, documented maximums or measured bills.

## Salad: low hourly rates do not guarantee a cheap completed job

**Public prices were rechecked November 4, 2026; billing, lifecycle, autoscaling, queue and API claims retain October 23, 2026 source checks.** These are the two Salad cells in HostFleet's `gpu-pricing.json`, cross-checked against the static priority table on [Salad's pricing page](https://salad.com/pricing/). They are not dynamic availability-widget quotes.

| GPU / priority | VRAM | Public GPU rate, checked Nov. 4 | Assumed 15 running minutes | Assumed 720 running hours |
|---|---:|---:|---:|---:|
| RTX 4090 / Lowest | 24 GB | **$0.160/hour** | **$0.0400** | **$115.20** |
| RTX 5090 / Lowest | 32 GB | **$0.250/hour** | **$0.0625** | **$180.00** |

The estimates assume one one-GPU instance is continuously billable for the stated duration. They exclude other charges and tax; they are not measured bills, availability promises or throughput comparisons. The 720-hour convention matches this article's H100 table, not Salad's public 730-hour monthly display. GPU groups include vCPU and RAM without an extra CPU/RAM charge, but the exact account-visible allocation, quota and available capacity were not verified. Lowest is the most interruptible priority. Neither GPU belongs in an H100 ranking.

### Billing starts at running, not model readiness

Salad's [Container Engine billing guide](https://docs.salad.com/container-engine/explanation/billing-pricing/billing.md) meters running instances per second; allocation and image downloading are unbilled. Its [deployment lifecycle](https://docs.salad.com/container-engine/explanation/container-groups/deployment-lifecycle.md) says the container has started when an instance reaches `running`, but startup scripts or model downloads can still be underway before readiness. Do not extend the unbilled platform-preparation rule to all model initialization.

The rate-equivalent compute formula is:

    sum of running seconds across all instances × GPU hourly rate / 3,600

At the November 4 RTX 4090 rate, **1,500 aggregate running seconds** have a list-price value of `$0.16 × 1,500 / 3,600 = $0.066667`, rounded to six decimals. Those could be one instance for 25 minutes or multiple instances whose running durations sum to 25 minutes. This is arithmetic, not a promise that a job plus cleanup will stay within 25 minutes or cost less than ten cents. Model startup, idle time, retry work and replacement overlap belong in the total whenever they fall inside a running interval. Do not add a second blanket retry multiplier after already counting every instance interval.

### Five ways a completed control-plane action can leave compute running

| What you do | What the checked documentation actually establishes | Cost consequence |
|---|---|---|
| Cancel a dispatched job | The job becomes `cancelled` and its output is discarded, but the instance runs the job to the end | Cancellation is not a compute kill switch |
| Stop a container group | The API returns **202 Accepted**; individual instances can remain running after group status is `Stopped` while the signal propagates | A stop acknowledgement or group label is not proof of the last billed second |
| Delete a container group | The API also returns **202 Accepted**; queue docs warn an old worker can briefly keep accepting work after stop/delete | A disappeared resource or 404 alone does not establish physical-worker termination |
| Delete the queue | Pending jobs are removed and groups are permanently detached, but the groups keep running | Queue cleanup is not compute cleanup; recreating the queue name does not reconnect the groups |
| Let prepaid balance run out | Usage is shut down as soon as possible; overrun can be invoiced the following month | A small balance or disabled auto-recharge is not a provider-enforced spending cap |

Sources for these boundaries are the [Using Queues guide](https://docs.salad.com/container-engine/how-to-guides/job-processing/using-queues.md), [Job Queue limitations](https://docs.salad.com/container-engine/explanation/job-processing/job-queues.md), [deployment lifecycle](https://docs.salad.com/container-engine/explanation/container-groups/deployment-lifecycle.md), [stop API](https://docs.salad.com/reference/saladcloud-api/container-groups/stop-container-group.md), [delete API](https://docs.salad.com/reference/saladcloud-api/container-groups/delete-container-group.md) and [organization billing guide](https://docs.salad.com/general/explanation/billing.md), all checked October 23. The lifecycle describes stop propagation as taking several minutes; it does not supply a precise guaranteed cleanup deadline for a dollar cap.

### One client request can still mean four attempts

The [Job Queue documentation](https://docs.salad.com/container-engine/explanation/job-processing/job-queues.md) allows three retries after the first attempt: **four total attempts**. Failures retry immediately without backoff and can return to the same instance. Interruption detection waits for the job lease, which can take several minutes. A response body over the documented **10 MB** limit can cause all four full attempts to fail.

Keep handlers idempotent, write large results to durable storage and return a small reference, and record an application attempt ID. In the [job event contract](https://docs.salad.com/container-engine/how-to-guides/job-processing/using-queues.md), a retry appears as `failed` followed by another `started`, not a special retry event. Disabling client retries therefore does not establish exactly-once execution.

### How to check the bill without inventing a shutdown time

The [autoscaling settings](https://docs.salad.com/container-engine/reference/autoscaling/settings.md) permit a zero minimum, a maximum up to the project quota, and a control period from 15 to 1,800 seconds. A desired maximum of one is useful for a small test, but the checked sources do not independently establish that it prevents all old/new physical-worker overlap during replacements. Capture every instance and machine identity rather than assuming replica configuration is a physical-concurrency ledger.

For a normal planned shutdown, stop new submissions and let queued work drain before stopping the disposable group. For runaway work or a lost observer, request termination promptly rather than waiting indefinitely for a drain. Keep observing individual workers through termination before final group/queue deletion; deletion that removes visibility first leaves teardown unverified. This is an operator workflow, not an account-tested guarantee.

The [instance-list schema](https://docs.salad.com/reference/saladcloud-api/container-groups/list-container-group-instances.md) exposes identity, state and update time, but its CPU-usage counters are not GPU billable seconds. Polling gives duration bounds, not an exact invoice timer. For one uninterrupted running interval, if the last nonrunning observation is at `t0`, the first running at `t1`, the last running at `t2` and the next nonrunning at `t3`, its duration lies between `max(0, t2 - t1)` and `max(0, t3 - t0)`, conditional on no missed transitions. Sum across all worker identities; missing observations invalidate precise attribution.

Reconcile those estimates with the narrowest available usage record after charges settle. The [organization billing guide](https://docs.salad.com/general/explanation/billing.md) documents project-level usage graphs; these checked sources do not establish a per-instance settled-charge ledger or settlement-lag guarantee. An account balance delta alone does not isolate this job's bill.

**Buying decision:** Salad is a candidate for interruptible, idempotent queue work that fits consumer-GPU memory. Confirm the account quote, complete resource shape, workload completion time, retries, worker overlap and cleanup behavior before forecasting cost per successful job. If a test requires a hard dollar ceiling and the maximum billable tail cannot be supported, do not describe that test as bounded by the headline rate or prepaid balance.

## Cloud Run GPU: price the whole service instance

**Rates and billing minimum checked December 19, 2026; configuration and lifecycle docs checked December 18.** This table uses the Iowa (us-central1) USD **instance-based billing** column on [Google’s Cloud Run pricing page](https://cloud.google.com/run/pricing), with no discounts. The [GPU configuration guide](https://docs.cloud.google.com/run/docs/configuring/services/gpu) lists 24 GB of GPU memory for the L4 and 96 GB for a full RTX PRO 6000 Blackwell. These are separate from host memory. The RTX PRO 6000 fractional-GPU preview is a different configuration and is not priced here. These examples apply to services, not Jobs, worker pools or standalone Cloud Run instances.

Google’s Iowa table lists **$0.000018 per vCPU-second** and **$0.000002 per GiB-second of host memory**, plus the GPU rate below. Multiply each host meter by the configured resources and add the GPU meter to get the per-instance rate. Estimate billable time **for each started service instance** before adding the times together: Google bills from container start to termination, rounds billable time up to the next 100 ms increment, and applies a **60-second minimum per instance**. Use the greater of 60 seconds and the rounded lifetime for each instance, then multiply their summed billable seconds by the per-instance rate for identical configurations. If configurations differ, calculate each instance’s cost at its own rate before summing costs. The table uses the documented minimum CPU and memory for each whole GPU.

| Iowa service configuration | Minimum vCPU / host RAM | GPU only, per second | All compute, per second | One allocated hour | 900 allocated seconds |
|---|---:|---:|---:|---:|---:|
| L4, no GPU zonal redundancy | 4 / 16 GiB | $0.0001867 | $0.0002907 | **$1.04652** | **$0.26163** |
| L4, zonal redundancy | 4 / 16 GiB | $0.0002909 | $0.0003949 | **$1.42164** | **$0.35541** |
| RTX PRO 6000, no GPU zonal redundancy | 20 / 80 GiB | $0.00036522 | $0.00088522 | **$3.18679** | **$0.79670** |
| RTX PRO 6000, zonal redundancy | 20 / 80 GiB | $0.00056913 | $0.00108913 | **$3.92087** | **$0.98022** |

For example, the zonally redundant L4 costs $0.0002909 + 4 × $0.000018 + 16 × $0.000002 = **$0.0003949 per instance-second**. The allocation columns are estimates before applicable credits, discounts, tax and non-compute charges such as data transfer, build and registry costs. Larger host shapes cost more. Google enables GPU zonal redundancy by default for new services. Disabling it saves **$0.37512 per allocated hour** on this L4 shape, but removes the reservation of GPU capacity across zones described in the configuration guide. It is not the same availability choice at a lower price.

### What the idle tail adds

[Google’s billing settings](https://docs.cloud.google.com/run/docs/configuring/billing-settings) describe a maximum of 15 idle minutes after a request unless an instance is kept active by a configured minimum. This is a bound on one otherwise idle instance’s post-request dwell, not a fixed timer, the 60-second billing minimum, or a ceiling on the full bill. With instance-based billing, starting, serving, idle time and shutdown can all contribute to the bill; the [minimum-instance documentation](https://docs.cloud.google.com/run/docs/configuring/min-instances) describes full-rate lifecycle billing, and the GPU guide confirms there is no per-request GPU fee.

Suppose two zonally redundant Iowa L4 instances each serve their final request at the same time and then remain idle for five billable minutes each. That is **600 instance-seconds, about $0.237 in idle compute alone**—twice what one instance would cost, even though only five minutes elapsed. Subtract neither idle time nor startup from the estimate just because the service has a zero minimum. The 60-second minimum does not change this example because both lifetimes already exceed a minute. By contrast, if two identical instances each live for only 20 seconds from start to termination, budget **120 billed instance-seconds**, not 40 seconds or a 60-second minimum applied to the combined time. At the redundant Iowa L4 rate, that is **$0.047388** in estimated list-price compute before credits or other charges, not an invoice prediction.

**Buying decision:** Verify GPU memory, region, quota and redundancy needs first. Then price the whole configuration and model the time you expect instances to stay allocated. Google's [GPU best practices](https://docs.cloud.google.com/run/docs/configuring/services/gpu-best-practices) say GPU utilization is not an autoscaling input; choose concurrency for the serving engine, not just the GPU price. Use [Cloud Run monitoring](https://docs.cloud.google.com/run/docs/monitoring) and an attributable billing export to validate a real workload. These list-rate calculations do not establish throughput, readiness, idle duration or a spending cap.

### Cloud Run L4: check the quota before pricing redundancy

**Iowa L4 rates, GPU redundancy, quota and SLA checked December 30, 2026.** Google's [GPU service guide](https://docs.cloud.google.com/run/docs/configuring/services/gpu#zonal-redundancy) says GPU zonal redundancy is on by default for new services. With it off, failover during a zonal outage depends on spare GPU capacity in healthy zones. The [Cloud Run SLA](https://cloud.google.com/run/sla) lists a monthly uptime service-level objective of **99.95% with redundancy** and **99.5% without** for GPU services. Those figures are contractual objectives subject to SLA definitions and exclusions, not measured uptime or a promise that a particular request succeeds.

For one Iowa L4 service instance with 4 vCPU and 16 GiB, the [default instance-based rates](https://cloud.google.com/run/pricing) above put compute at **$1.04652 per billed instance-hour without redundancy** and **$1.42164 with it**. Across the same 100 aggregate billed instance-hours, that is **$104.65 vs. $142.16**, or **$37.51 extra**. Count billable time across replicas after applying the per-instance minimum. This estimate holds the shape and billed lifetime fixed and excludes discounts, credits, taxes and non-compute charges. No failover, deployment or invoice was tested.

Check the matching [Cloud Run quota](https://docs.cloud.google.com/run/quotas) in the project and region you plan to use. Google's automatic grant of three L4 GPUs for new projects creating an L4 service is for the **non-redundant** quota. Redundant L4 capacity has its own quota. Neither quota proves that GPU capacity is available at deployment time. For a disposable smoke test, consider turning redundancy off only if a capacity-related failure is acceptable. If the service needs the 99.95% SLO, confirm the redundant-mode quota before committing to the plan; don't silently turn redundancy off to get around a quota shortfall.

## Hugging Face Inference Endpoints: schedule the replica, then price the extra minutes

**Official pricing and lifecycle docs checked December 23, 2026.** The [dedicated endpoint rate card](https://huggingface.co/docs/inference-endpoints/en/pricing#gpu-instances) lists GCP `nvidia-l4` `x1` at **$0.70 per replica-hour** for one 24 GB L4, with costs calculated by the minute. This is the endpoint instance rate, not Inference Providers or token pricing, and it is not a region-specific or account quote. The main pricing text includes initialization for successfully deployed endpoints as well as running compute. The [FAQ](https://huggingface.co/docs/inference-endpoints/en/faq#q-how-much-does-it-cost-to-run-my-endpoint) summarizes running compute; it does not establish that successful startup is free. Neither source establishes failed-start charges or how partial minutes round.

**Example configuration:** one endpoint with a global maximum of one replica. In the [daily autoscaling schedule](https://huggingface.co/docs/inference-endpoints/en/guides/autoscaling#daily-autoscaling-schedule), enter **07:00 UTC** with min/max **1/1**, then **15:00 UTC** with min/max **0/1** and a **15-minute** scale-to-zero timer. The entries repeat every day, including weekends, and the second entry wraps past midnight. Schedule entries override base minimum and scale-to-zero settings; the global maximum still caps them. A fixed UTC entry can shift against local business hours when daylight saving changes.

| Average extra billed replica-minutes per day beyond the eight-hour baseline | Billed replica-hours in 30 days | Estimated compute |
|---:|---:|---:|
| 0 | 240.0 | $168.00 |
| 15 | 247.5 | $173.25 |
| 60 | 270.0 | $189.00 |
| 240 | 360.0 | $252.00 |
| 960 | 720.0 | $504.00 |

The control is one continuously billed replica: **24 × 30 × $0.70 = $504**. The schedule models **8 × 30 × $0.70 = $168** for the fixed window. Each additional average billed minute per day adds **$0.35** over 30 days. At 60 extra minutes per day, that gives **$189**, a **$315** compute difference from always-on. The two estimates tie if all 16 off-window hours per day also bill. Count only minutes not already in the baseline: idle retention, wake-up, off-window inference, or billable replacement time can contribute. Do not equate request duration with metered time or add a full idle timer for every request. These are compute-only scenarios before other charges, discounts and tax, not a measured invoice or an enforced spending cap.

**Scheduling is not a readiness guarantee.** A positive-minimum entry starts an endpoint that has scaled to zero; its timestamp does not prove the model is ready for the first request. The 15:00 switch allows zero, but is not proof of a 15:00 billing cutoff. For a request to a scaled-to-zero endpoint, the [wake documentation](https://huggingface.co/docs/inference-endpoints/en/guides/autoscaling#scale-to-zero) describes a 503 during initialization without the optional `X-Scale-Up-Timeout` header. The header asks the proxy to hold the request until ready or the hold expires. It is not a durable queue or an end-to-end response deadline; a timeout alone does not prove a request never ran.

**What to verify before buying:** Check the exact quote and quota in the workspace; [scaled-to-zero endpoints still count against used quota](https://huggingface.co/docs/inference-endpoints/en/pricing#quotas), while paused endpoints do not. If you already have endpoint data, compare scheduled UTC changes with the [replica timeline](https://huggingface.co/docs/inference-endpoints/en/guides/analytics), the first valid response, and settled attributable usage. Keep readiness time separate from billed time. Active probes can wake the endpoint or change idle behavior; record them separately. If usage cannot be attributed to the endpoint and interval, leave the billing cutoff unknown rather than assuming zero. HostFleet did not provision an endpoint or access account billing data.

### Already warm? Price the extra replicas per successful response

**GCP L4 list rate and scaling docs rechecked December 24, 2026.** A schedule decides when to keep capacity available. An autoscaling signal decides when to add capacity to an endpoint that is already serving. On Hugging Face, the default [pending-request strategy](https://huggingface.co/docs/inference-endpoints/en/guides/autoscaling#scaling-based-on-pending-requests) uses a proxy-side count: more than 1.5 pending requests per replica over the past 20 seconds by default. It counts requests that have not yet received an HTTP status, not the model server’s waiting queue. With streaming, an HTTP status can arrive before generation finishes, so count a response as successful only after the client gets the complete expected output.

The beta [inference-load strategy](https://huggingface.co/docs/inference-endpoints/en/guides/autoscaling#scaling-based-on-inference-load) uses the engine's average KV-cache utilization (default 80%) and average waiting requests per replica (default 5). It scales to whichever signal calls for more replicas. Hugging Face documents scale-up of up to two replicas per minute and a five-minute scale-down stabilization window before removing one replica every two minutes. These are controller timings, not guaranteed times to readiness or billing cutoff. Verify that your serving engine exposes the required metrics and that the strategy is available in your workspace.

At the [December 24 GCP L4 x1 list rate](https://huggingface.co/docs/inference-endpoints/en/pricing#gpu-instances) of **$0.70 per replica-hour**, extra billed capacity pays for itself on compute only if successful outputs increase at least as fast as billed replica-minutes. Suppose both setups receive the same trace of 1,500 requests. Start with one warm replica, allow up to three, and count all billed minutes attributable to each run, including initialization where billed, replacement overlap, and scale-down after traffic ends. These figures are hypothetical, not outcomes predicted for either strategy.

| Hypothetical run | Total billed replica-minutes | Complete successful outputs | Estimated compute | Compute per 1,000 successful outputs |
|---|---:|---:|---:|---:|
| Baseline | 60 | 1,000 | $0.700 | $0.700 |
| More replica time, 20% more successes | 75 | 1,200 | $0.875 | $0.729 |
| More replica time, break-even | 75 | 1,250 | $0.875 | $0.700 |

Fifteen extra billed replica-minutes add **$0.175**. That is a 25% increase in compute cost, so the second setup needs **25% more successful outputs** to match the first on unit cost. It might still be worth paying more if it meets a latency target the baseline misses. Conversely, faster first tokens do not help if more streams time out before completion.

**How to check it with existing data:** Compare the same model revision, request-length mix, and traffic pattern. Match client logs for time to first token, completed outputs and failures to the [endpoint replica timeline](https://huggingface.co/docs/inference-endpoints/en/guides/analytics) and attributable settled usage. Report latency and failures alongside unit cost. A replica graph helps explain what happened, but is not a bill. If you cannot see timestamped engine metrics, do not infer which signal caused a scale event; if billing cannot be isolated to the run, label the unit cost an estimate. HostFleet did not launch an endpoint or access billing records for this comparison.

## Azure Container Apps GPU: an idle replica is not a discounted replica

**Checked December 13, 2026.** The general [Container Apps pricing page](https://azure.microsoft.com/en-us/pricing/details/container-apps/) describes reduced idle pricing for some Consumption replicas. The GPU-specific exception in [Microsoft’s billing documentation](https://learn.microsoft.com/en-us/azure/container-apps/billing) is what matters here: **serverless GPU apps are billed at the active rate even while their replicas sit idle.** Once a revision has zero replicas, that revision incurs no resource-consumption charge. That does not erase charges from another revision, requests, or services such as storage, a registry, or log ingestion.

For a **West Europe T4** estimate, use the [serverless GPU profile and region list](https://learn.microsoft.com/en-us/azure/container-apps/gpu-serverless-overview) and [profile sizing reference](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-manage-cli) first. Microsoft lists West Europe for T4, not serverless A100; adding the T4 profile there requires a new workload-profiles environment. A Consumption-only environment does not support serverless GPU. Confirm the Consumption GPU workload profile and [managed-environment quota](https://learn.microsoft.com/en-us/azure/container-apps/quotas) before treating the catalog listing as deployable. Neither the listing nor this price check confirms capacity for your subscription.

| Dec. 13 West Europe PAYG retail meter (USD) | Unit rate | Assumed allocation |
|---|---:|---:|
| Standard NC T4 v3 GPU Usage | $0.000095/GPU-second | 1 T4 |
| Standard vCPU Active Usage | $0.000034/vCPU-second | 8 vCPU |
| Standard Memory Active Usage | $0.000004/GiB-second | 56 GiB |

Source: [Microsoft Retail Prices API, Azure Container Apps in West Europe](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Azure%20Container%20Apps%27%20and%20armRegionName%20eq%20%27westeurope%27) ([API reference](https://learn.microsoft.com/en-us/rest/api/cost-management/retail-prices/azure-retail-prices)). These are Standard Consumption meters, not Dedicated GPU or savings-plan prices. The separate A100 meter in that API response does not override the supported-region table; it is not a West Europe A100 deployment quote.

At the listed T4 profile size and these unit rates, the estimate is **$0.000591 per replica-second**, or **$2.1276 per continuously allocated hour**: $0.000095 + 8 × $0.000034 + 56 × $0.000004. Pricing the GPU alone gives $0.342/hour and leaves out the active host resources. Multiply the full rate by the sum of replica-seconds, not by elapsed time if replicas overlap. For one replica at this rate, an assumed five-minute tail adds **$0.1773**; a warm minimum that keeps one replica allocated for 720 hours gives **$1,531.87** in this scenario. These are gross compute-only estimates before any applicable free grants, discounts or tax, not quoted bills. Check your allocation and settled meters before using the rate to forecast cash spend.

**Do not budget a fixed five-minute tail from the docs.** The [scaling guide](https://learn.microsoft.com/en-us/azure/container-apps/scale-app) shows 300 seconds in its KEDA behavior and queue example. That is not a measured HTTP GPU replica tail, an upper bound on billed time, or a meter cutoff. If you already have an isolated service and billing records, compare a zero-minimum window with a warm-minimum window using the same traffic and observation period. Count pre-warm in the warm case. Use the [revision-scoped replica list](https://learn.microsoft.com/en-us/cli/azure/containerapp/replica?view=azure-cli-latest) to log replica identity, last response time, last presence, first absence, and any failed poll; use the billing export separately to reconcile GPU, vCPU and memory quantities.

For example, if one T4 replica is last seen 285 seconds after the final response and first absent at 300 seconds, a clean observation sequence brackets *visibility* at 285–300 replica-seconds. At the scenario rate, that would be **$0.1684–$0.1773 if the meters followed the same interval**. Those are synthetic timestamps, not observed Azure usage. Add overlapping replica intervals separately; missed short-lived replicas and failed polls can invalidate the bracket. If a warm replica is still visible when observation ends, report only the time observed, not an invented stop time. A configured replica maximum is not a spending cap. If you cannot match settled meters to the workload, report the lifecycle observations without claiming a measured cost.

## Northflank: price the whole service, then check its GPU-hours

**Northflank GPU, CPU and memory list rates were rechecked December 11, 2026. The hourly list/detail API references were checked December 10; scaling and billing-scope guidance retain their October 14 checks.** Northflank lets you configure the rest of the service around the GPU. Do not assume manual zero gives you a request-waking endpoint.

### Five GPU components, not five complete instance prices

These five component rates match HostFleet’s GPU pricing dataset and the [Northflank public pricing table](https://northflank.com/pricing) on December 11. The saved December 9 capture (06:31:25 UTC) lists 1/2/4/8 H100 GPUs per container. Two December 10 reviewer fetches and the December 11 recheck show only eight H100s at the same component rate. Neither listing establishes a universal minimum or guarantees the count or region an account can order. Compare the account-visible allocation and the full quote before buying. The [managed GPU guide](https://northflank.com/docs/v1/application/gpu-workloads/deploy-gpus-on-northflank-cloud.md), checked October 14, says GPU time is billed by the second once provisioned; model readiness is not the stated billing start. Each estimate assumes the selected allocation count below remains continuously billable for the stated interval. H100 has conditional one- and selected observed eight-GPU scenarios; the other rows use one GPU. These are arithmetic scenarios, not claims of minimum order size. CPU, memory, persistent disk, networking, tax and credits are excluded.

| GPU | VRAM per GPU | Component rate, checked Dec. 11, 2026 | Selected GPU count | Allocation GPU cost/hour | Illustrative five-minute cost | 720-hour GPU-only estimate |
|---|---:|---:|---:|---:|---:|---:|
| L4 | 24 GB | $0.80/GPU-hour | 1 | $0.80 | $0.0667 | $576.00 |
| A100 | 40 GB | $1.42/GPU-hour | 1 | $1.42 | $0.1183 | $1,022.40 |
| A100 | 80 GB | $1.76/GPU-hour | 1 | $1.76 | $0.1467 | $1,267.20 |
| H100, conditional one-GPU case | 80 GB | $2.74/GPU-hour | 1, not confirmed orderable | $2.74 | $0.2283 | $1,972.80 |
| H100, selected observed eight-GPU case | 80 GB | $2.74/GPU-hour | 8, not a proven minimum | $21.92 | $1.8267 | $15,782.40 |
| RTX PRO 6000 | 96 GB | $3.00/GPU-hour | 1 | $3.00 | $0.2500 | $2,160.00 |

Five minutes here is a **chosen cost scenario**, not a measured cooldown or a guaranteed billing cutoff. The [autoscaler documentation](https://northflank.com/docs/v1/application/scale/autoscale-deployments.md) describes evaluation every 15 seconds and a moving five-minute downscale window. That policy does not promise that the excess replica stops billing exactly five minutes after the last request. The [manual scaling documentation](https://northflank.com/docs/v1/application/scale/scale-instances.md) says zero instances makes the service unavailable; request-driven waking from zero is not established by these sources.

The public pricing page separately lists **$0.01667/vCPU-hour** and **$0.00833/GB-hour of memory**, rechecked December 11. Using its displayed units, an illustrative one-L4 service with four vCPU and 16 GB RAM has this hourly compute estimate:

    $0.80 + (4 × $0.01667) + (16 × $0.00833) = $0.99996/hour

That is about **$1.00/hour**, or **$719.97 over 720 hours**, before disk, networking and other charges. It is arithmetic for a hypothetical configuration, not a recommended SKU, guaranteed available plan or tested memory requirement. Use the actual selected compute-plan quote before committing. The Billing API reports memory quantities in **GiB-hours**; preserve those units when reconciling usage rather than silently substituting decimal GB. Each additional replica repeats its configured GPU, CPU and memory allocation.

### Reconcile one service without charging it for the whole account

Northflank's [Billing API overview](https://northflank.com/docs/v1/api/billing-api.md), [usage list](https://northflank.com/docs/v1/api/team/billing/list-usage.md) and [hourly usage detail](https://northflank.com/docs/v1/api/team/billing/get-usage.md) document a read-only route to service attribution:

1. **Resolve identity and scope first.** Use an authorised billing-read token. The overview's identifier section specifies permanent `uid` values for billing project filters, while a later section says `uuid`. The exact [project-list reference](https://northflank.com/docs/v1/api/team/projects/list-projects.md) documents `data.projects[].uid`. Use that as the candidate for `projectId`, verify the filtered response resolves the intended project, and stop on a mismatch. Do not guess an alias or substitute the human-readable project path ID. A team-scoped token must not send `teamId`; inspect its returned scope.
2. **List the billing hours.** Call `GET /v1/billing/usage` with `granularity=hour`, the verified project filter, and `resourceType=service`. Use explicit Unix-second bounds wide enough to return the labels for all candidate hours, including the hour ending after cleanup if cleanup was mid-hour. Follow the list cursor until there are no more pages. The list reference labels each hour by its **end**, not its start. Select periods whose `period.start` is strictly before observed cleanup and whose `period.end` is strictly after creation. If cleanup is exactly on the hour, the next period does not overlap.
3. **Retrieve each selected hour by its returned timestamp.** Pass the actual label to `GET /v1/billing/usage/{timestamp}`; flooring the creation time can select the previous bucket. Keep the same filters. Check that `pagination.unit` is `resources`, then follow `resourcesPage` until `hasNextPage` is false. The generic example in the detail reference says the unit is days; that is not proof of what your filtered response will return.
4. **Match the service within the project.** Read the item for that exact permanent service ID under the intended project and service resource group. Keep the item's `usage.gpuOnDemandHours` and `price.gpu` separate from CPU, memory, build, storage and Spot quantities. Do not treat `price.gpu` as on-demand-only if the service-hour includes Spot usage. In detail responses, the filters narrow the nested breakdown, not the top-level PaaS total. Never substitute that total for your service bill.
5. **Do not turn blanks into savings.** Require one unambiguous match per selected hour for this reconciliation. A missing hour, incomplete page, absent or duplicated item, or missing GPU quantity leaves a gap; an explicit zero for the matched service is different. This is a conservative acceptance rule, not a claim that the API always returns empty hours. [Usage breakdowns update hourly](https://northflank.com/docs/v1/application/billing/monitor-spending.md); read again after refresh and mark changing numbers provisional. Organisation-billed team responses can omit customer-level cost categories.

**Worked example — synthetic, not an account result.** Suppose a disposable service was created at 12:59 UTC and observed gone at 13:01. The intersecting periods are [12:00, 13:00) and [13:00, 14:00), so use the API-returned labels for 13:00 and 14:00. If the matched service reports 0.0125 and 0.025 on-demand GPU-hours, the total is **0.0375 GPU-hour, or 135 aggregate GPU-seconds**. At the December 11 L4 component rate of $0.80/GPU-hour, that is **$0.03 in estimated GPU cost only**, before CPU, memory, storage, network, tax or credits. HostFleet replayed nine synthetic cases, including a target on a later page, exact-boundary cleanup and missing-versus-zero usage. The replay did not call an account API or test the billing meter.

Selecting overlapping buckets does **not** clip their usage to your two-minute window. Any use by the same service elsewhere in those hours can contaminate the sum; use an isolated service lifetime or qualify the result. Check an existing attributable service with read-only access before paying for a trial. No exact per-replica cutoff, invoice settlement or account availability follows from this example.

### GPU-seconds are aggregate work, not a replica stopwatch

Consider a **hypothetical** service with one L4 per replica: one replica for ten billable minutes, then two replicas for five. Assuming no other billable phases:

    (1 × 10 + 2 × 5) / 60 = 1/3 GPU-hour
    1/3 × $0.80 = $0.266666… in GPU-only cost
    1/3 × 3,600 = 1,200 aggregate GPU-seconds

The elapsed interval is 900 seconds, not 1,200. Conversely, a service-level API quantity of one-third GPU-hour would not uniquely recover this timeline: one replica for 20 minutes or two for ten can produce the same aggregate. Keep lifecycle logs for interpretation, but do not publish an exact second-replica cutoff from an hourly service total. CPU, memory, builds and retained resources still need their own reconciliation.

### Credit and invoice thresholds are not experiment caps

The [managed GPU deployment guide](https://northflank.com/docs/v1/application/gpu-workloads/deploy-gpus-on-northflank-cloud.md) requires at least **$50 account credit** before deploying GPUs, checked October 14. Separately, the [billing-threshold documentation](https://northflank.com/docs/v1/application/billing/billing-thresholds.md) gives new accounts a **$50 invoice threshold**. Hitting that threshold creates an invoice, applies credits, charges the remaining balance and resets the cycle; it does not stop the experiment at $50. Billing alerts notify you rather than documenting an automatic stop.

For a bounded trial, set a replica ceiling and an independent elapsed-time stop using the full compute quote, including provisioning and a cleanup allowance. Confirm zero managed compute afterward, and check volumes and builds separately: manual zero leaves the service unavailable but can leave CI enabled. Account-credit suspension and hourly billing updates are not precise small-test budget controls.

**Buying decision:** Northflank's GPU component can be attractive, but compare the complete service quote and decide whether an unavailable manual-zero state fits the workload. Its documented API can support service-level cost attribution; it does not establish automatic request waking or an individual replica's exact billed tail.

## Provider lifecycle notes

### RunPod: a job counter is not a billing counter

**RunPod H100 Flex rate checked November 20, 2026; contracts retain November 3 source checks and were not reverified today.** The [Serverless pricing guide](https://docs.runpod.io/serverless/pricing.md) and [worker overview](https://docs.runpod.io/serverless/workers/overview.md) bill from worker start until it fully stops, rounded up to the nearest second. Image pulls and cached-model downloads normally happen while the worker is scaled down and are unbilled. **If a worker starts before its image is on the host, the image pull happens during the billed cold start.** Handler/model loading, request execution and post-request waiting in Running also bill. Do not treat every image transfer or the whole cold start as free.

#### Console Idle and API idle mean different things

The [REST v2 worker-list contract](https://docs.runpod.io/api-reference-v2/serverless/list-serverless-endpoint-workers.md) returns currently active workers, excluding scaled-down workers. It combines pod lifecycle with the live job-queue view; if that queue view is unavailable, status falls back to lifecycle alone. Its summary counts are not a settled compute meter.

| Surface and label | Documented meaning | Safe cost interpretation |
|---|---|---|
| Console **Idle** | Worker is scaled down and ready to start | Worker compute is unbilled; retained storage can still cost money |
| Console **Running** | Cold start, processing, or waiting during idle timeout | Worker compute is billed, including time without a job |
| REST v2 `summary.running` | Workers actively processing a job | Zero does not prove all workers stopped |
| REST v2 `summary.idle` | Ready workers polling for jobs | Not interchangeable with the console's scaled-down Idle label |

The first two meanings come from the worker overview; the latter two come from the v2 schema. **The conclusion is an interpretation of those contracts, not a measured mapping of every API state to invoice charges.** Do not translate `summary.running=0` into “zero cost.” Save the worker identities, statuses, image/configuration versions and observation times, then reconcile attributable usage. Polling cannot exclude transient workers between samples or establish a second-exact meter cutoff.

#### Creation channel changes the default tail

The [endpoint settings guide](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md) and [REST v2 create schema](https://docs.runpod.io/api-reference-v2/serverless/create-a-serverless-endpoint.md) publish different defaults:

| Setting | Console | REST v2 |
|---|---|---|
| Idle timeout | 5 seconds | `workers.idleTimeout`: 10 seconds |
| Execution timeout | 600 seconds | `timeout`: 300000 milliseconds, or 300 seconds |
| FlashBoot | Enabled | `OFF` |

REST v2 requires endpoint `type` and `scaling`. Its schema rejects `idleTimeout` on queue-based endpoints using request-count scaling, so the five/ten-second comparison does **not** apply to every scaler. If a short test relies on a five-second idle timeout, explicitly select compatible queue-delay scaling, set the timeout, and inspect the [stored endpoint configuration](https://docs.runpod.io/api-reference-v2/serverless/get-a-serverless-endpoint.md) rather than trusting a console screenshot or a request body.

At the [November 20 H100 PRO Flex list rate](https://www.runpod.io/pricing), the nominal one-worker waiting costs are:

    5 seconds:  $5.89 × 5 / 3,600  ≈ $0.008181
    10 seconds: $5.89 × 10 / 3,600 ≈ $0.016361

These estimates assume exactly one one-GPU worker remains billed for the stated interval. They exclude billed startup, useful execution, retries, other workers and storage. The difference is small for one request but matters when an estimate multiplies the wrong default across thousands of isolated worker activations. New requests can reuse a running worker; do not blindly charge a fresh tail for every request.

#### A one-minute job is not necessarily a one-minute bill

Using the **November 20 $5.89/hour** source input, assume exactly one Flex worker, one 60-second job, no overlapping traffic, no retries and an idle timeout that applies to the selected scaler. The durations below are assumptions, not measured startup or shutdown behavior:

| Assumed billed worker interval | Total seconds | Compute estimate |
|---|---:|---:|
| Job plus 5 seconds waiting; no additional startup or teardown | 65 | $0.106347 |
| Job plus 10 seconds waiting; no additional startup or teardown | 70 | $0.114528 |
| 15 seconds billed startup + job + 5 seconds waiting; no additional teardown | 80 | $0.130889 |
| 15 seconds billed startup + job + 10 seconds waiting; no additional teardown | 85 | $0.139069 |

**Formula:** total billed seconds × $5.89 / 3,600, rounded only at the end to six decimals. Add any further billed termination time, extra workers, storage and other resources separately. Fifteen seconds is an illustrative startup input, not a provider promise. Zero startup is a sensitivity case, not a claim that a new worker is instantly ready. None of these estimates is a hard spending cap. For multiple jobs sharing a worker, sum the actual billed intervals rather than assigning a new startup and tail to every request.

#### Freeze releases and verify cleanup separately

The [rolling-release guide](https://docs.runpod.io/serverless/endpoints/rolling-releases.md) documents old/new image overlap and draining jobs. It says to set Max workers to zero **and wait for jobs to finish and workers to terminate** before a strict zero-worker update. The worker overview also mentions two extra workers during cached-image traffic spikes. These sources do not resolve every interaction with the configured maximum; they do not establish that a desired maximum of one is an unconditional physical-worker or dollar bound. Freeze the image and configuration during a cost test and preserve worker/version records instead of assuming one logical endpoint means one billed process.

For final cleanup, the [REST v2 delete contract](https://docs.runpod.io/api-reference-v2/serverless/delete-a-serverless-endpoint.md) removes the endpoint **and its bound template**, terminates workers and cancels queued/in-progress jobs. Use it only after confirming the endpoint and template are disposable. It returns 204 with no body; its 404 can mean either missing or inaccessible. Neither an isolated 404 nor cancellation supplies a settled billing timestamp. Keep an independent observer and check retained resources and attributable usage after teardown. No authenticated worker response, deletion latency or invoice cutoff was measured here.

The [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/) covers the wider Pod/Flex rate card and storage rules. For a real purchase, confirm the account-visible GPU class, current quote, scaler and stored settings before estimating billable worker time.

### Modal: scale-to-zero is default, but retained resources bill

Modal's [scaling docs](https://modal.com/docs/guide/scale), rechecked October 15, say Functions scale to zero by default when they have no inputs. `min_containers` creates a warm floor, and `scaledown_window` is a maximum rather than a retention guarantee. The [cold-start guide](https://modal.com/docs/guide/cold-start), rechecked December 12, documents a configurable maximum idle window from two seconds to 60 minutes, with a 60-second default.

At the [December 12 H100 rate](https://modal.com/pricing), the GPU portion of that default upper bound is `$0.001192 × 60 = $0.071520`. Modal may terminate earlier or reuse the container. The [cold-start guide](https://modal.com/docs/guide/cold-start) explicitly says idle GPU reservation and residual memory occupancy remain billable. The [billing docs](https://modal.com/docs/guide/billing), rechecked October 15, cover general billing and usage reporting, not those specific idle-resource rules. Use the [Modal pricing guide](https://hostfleet.net/modal-pricing-guide-2026/) for CPU, memory, region, Sandbox, and storage meters.

### Koyeb: request-waking zero has protocol boundaries

Koyeb's [scale-to-zero docs](https://www.koyeb.com/docs/run-and-scale/scale-to-zero), checked August 28, include GPU Instances. An eligible Internet-facing Service can set its minimum to zero. The default idle period is five minutes, producing `$2.50 × 5 / 60 = $0.2083` at the November 4 H100 rate.

The feature is in public preview. Open connections prevent idleness, HTTP/2 cannot wake a sleeping Service, and gradual multi-instance downscale can add removal steps. The calculation above is one instance's nominal post-traffic interval, not a complete request cost.

### Baseten: the default delay can dominate a short request

Baseten's [autoscaling docs](https://docs.baseten.co/deployment/autoscaling/overview), checked September 1, default to `min_replica: 0`, `max_replica: 1`, a 60-second traffic window, a 900-second scale-down delay, and at most 50% removal per step.

For one H100 replica, `$0.10833 × 15 = $1.62495`, rounded to **$1.6250**. Baseten’s [replica lifecycle docs](https://docs.baseten.co/organization/billing#replica-lifecycle), rechecked December 6, say image pulls before workload start are unbilled and model load, serving, and warm idle are metered. Autoscaling termination is billed up to termination. The docs explicitly round up partial minutes in the mid-request replica-death example; they do not specify how partial minutes are rounded on normal scale-down. The [Baseten pricing guide](https://hostfleet.net/baseten-pricing-guide-2026/) shows how staged multi-replica scale-down expands the tail.

### Replicate: zero minimum does not reveal the cooldown

Replicate's [Deployment configuration docs](https://replicate.com/docs/topics/deployments/create-a-deployment), checked September 4, allow configurable minimum and maximum instances, with a platform default minimum of zero. Its [billing guide](https://replicate.com/docs/topics/billing), checked September 4, bills every online second, including model setup, predictions, and idle time.

The idle period is only “a few minutes.” At the November 4 H100 rate, each observed online minute costs `$0.001525 × 60 = $0.0915`. Do not multiply that value by an invented cooldown. The [Replicate pricing guide](https://hostfleet.net/replicate-pricing-guide-2026/) explains why prediction timing is not a complete billing timer.

## How to test scale-to-zero without benchmark theater

Use one isolated lifecycle smoke test before projecting production cost. Before calling its budget bounded, establish an upper bound on all billable worker time, including retries, overlap, observation delay and teardown; a prepaid balance or alert is not enough:

1. **Pin the workload.** Record image digest, model revision, GPU class, region, runtime, concurrency, and autoscaling settings.
2. **Isolate the bill.** Use a dedicated project or deployment and disable unrelated traffic.
3. **Start at zero and set a desired maximum of one.** Use documented request waking or queue-driven scale-up; independently observe physical workers, including replacements, rather than assuming the desired count proves a concurrency bound.
4. **Capture state transitions.** Separate allocation, image transfer, container start, model load, readiness, request work, idle retention, stopping, and deletion.
5. **Record retries and boot identity.** One logical job can produce multiple attempts or workers.
6. **Verify release independently.** Use individual-worker state or telemetry, not only job counters, group status, an HTTP acknowledgement, cancellation or a deleted resource. For RunPod v2, `summary.running=0` is not proof that billable workers are gone. Keep an independent stop observer; elapsed time alone does not establish GPU release or an exact invoice cutoff.
7. **Reconcile billing.** Compare the narrowest provider usage record with the lifecycle log after charges settle.
8. **Clean up retained resources.** Check warm minimums, deployments, volumes, snapshots, disks, and queued retries.

Label official lifecycle rules **sourced**, timestamp observations **measured**, rate multiplication **derived**, and any phase that cannot be attributed **unverified**. Five runs can show a range; they do not justify universal p95 claims.

## Selection checklist

Choose in this order:

1. **Hardware fit:** accelerator, VRAM, topology, count, and region.
2. **Product shape:** bundled Service, Function, worker endpoint, managed Deployment, or GPU component.
3. **Complete price:** GPU, CPU, memory, storage, network, platform fees, and tax.
4. **Zero behavior:** automatic, manual, unavailable at zero, or not established.
5. **Wake path:** queued, rejected, retried, or protocol-limited.
6. **Billable lifecycle:** allocation, image pull, container start, model load, active work, idle tail, staged downscale, and teardown.
7. **Evidence:** isolated usage records, state logs, and cleanup confirmation.

Apply promotional credit only after the base lifecycle is understood. The [GPU cloud free-credits guide](https://hostfleet.net/gpu-cloud-free-credits-2026/) separates credit amount from GPU access and enforced spending controls.

## Verdict

**Koyeb’s retained November 4 H100 headline is $2.50/hour**, the lowest complete bundle in that dated comparison, not a current purchasing verdict. Its documented scale-to-zero path still carries a five-minute default idle period, public-preview status, and protocol restrictions.

**RunPod offers a short idle timeout, but the default depends on creation channel: five seconds in the console, ten in REST v2 where that setting applies.** Its November 20 H100 PRO Flex input is **$5.89/hour**, giving $4,240.80 for 720 continuously billed worker-hours before other charges. Normally unbilled scaled-down preparation is distinct from billed startup, requests and waiting in Running, including an image pull after worker start. API job counters do not prove compute release; neither timeout is a complete request-cost estimate. **Modal documents a configurable maximum idle window from two seconds to 60 minutes (60 seconds by default)**, while surrounding CPU and memory remain separate. **Baseten documents default synchronous request parking and an explicit wake endpoint**, but its 15-minute default scale-down delay can outweigh a short request. **Replicate can return toward zero without publishing a numeric cooldown.**

**Salad illustrates both startup and shutdown risk.** Its November 4 Lowest prices are $0.16/GPU-hour for RTX 4090 and $0.25/GPU-hour for RTX 5090. Model initialization after `running` bills; cancelling a job, stopping its group or deleting its queue does not independently prove zero workers. Its low compute rate is useful only when completed-job cost includes retry work and the full running interval.

Northflank adds a separate allocation and attribution lesson: its H100 public count listings conflict, so neither a universal eight-GPU minimum nor one-GPU account availability is established. At the December 11 component rate, conditional one- and selected observed eight-H100 scenarios are $2.74 and $21.92/hour GPU-only, before required CPU and memory. A per-GPU component is not a one-GPU deployment quote, and returned end-of-hour labels and complete service-level pages help reconcile aggregate usage, but cannot identify a particular replica’s idle tail. Manual zero makes the service unavailable; automatic request waking is not established by the checked documentation.

Azure Container Apps adds an important exception to generic Consumption pricing: a retained GPU replica stays at the active rate. West Europe T4 is an option if the workload fits and the profile and quota are available; use the complete active compute rate and leave the HTTP idle tail unpriced until you have attributable observations.

Cloud Run illustrates the same principle: a zero minimum does not make allocated instance time free between requests. The whole-instance Iowa examples price host resources and the chosen redundancy mode; they are not H100 alternatives on a like-for-like basis. The defensible buying order is hardware fit, complete product price, wake behavior, billable lifecycle, and then measured workload evidence. The smallest hourly number matters only after the endpoint can become ready, serve correctly, and stop charging in the way the forecast assumes.

A scheduled Hugging Face GCP L4 is worth pricing when traffic has a predictable daily window and the workload fits 24 GB. Use the fixed window plus independently accounted off-window replica time; choose on readiness and total compute, not on the minimum setting alone.

## Continue the deployment decision

- **Need to establish the hardware floor first?** Use the [H100 rental price guide](https://hostfleet.net/h100-rental-price-per-hour-2026/) to separate like-for-like H100 capacity from managed endpoint pricing before comparing a serverless lifecycle.
- **Already know the traffic shape?** Put startup, active work, idle retention, retries, and warm capacity into the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) instead of extending an hourly headline rate across every calendar hour.
- **Choosing a warm managed serving surface?** Compare the operating trade-offs in [Fal vs Baseten vs Modal for one warm H100 deployment](https://hostfleet.net/fal-vs-baseten-vs-modal-warm-h100-deployment/) after deciding whether the endpoint should remain warm at all.

## Sources

- Hugging Face warm-endpoint examples, checked Dec. 24: [GCP L4 x1 list rate](https://huggingface.co/docs/inference-endpoints/en/pricing#gpu-instances), [scaling signals and controller timings](https://huggingface.co/docs/inference-endpoints/en/guides/autoscaling#autoscaling-strategy), and [replica analytics](https://huggingface.co/docs/inference-endpoints/en/guides/analytics). Cost-per-success scenarios are estimates, not measured latency or metered usage.
- Hugging Face Inference Endpoints, checked Dec. 23: [dedicated GPU prices and quota](https://huggingface.co/docs/inference-endpoints/en/pricing), [daily scheduling and request waking](https://huggingface.co/docs/inference-endpoints/en/guides/autoscaling), [FAQ](https://huggingface.co/docs/inference-endpoints/en/faq), and [replica timeline](https://huggingface.co/docs/inference-endpoints/en/guides/analytics). Only the GCP L4 x1 rate was added; no account quote or billed-minute observations.

- Azure Container Apps, checked Dec. 13: [billing](https://learn.microsoft.com/en-us/azure/container-apps/billing), [pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/), [serverless GPU eligibility](https://learn.microsoft.com/en-us/azure/container-apps/gpu-serverless-overview), [profile sizing](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-manage-cli), [quota](https://learn.microsoft.com/en-us/azure/container-apps/quotas), [scaling behavior](https://learn.microsoft.com/en-us/azure/container-apps/scale-app), [replica list](https://learn.microsoft.com/en-us/cli/azure/containerapp/replica?view=azure-cli-latest) and [West Europe retail meter capture](https://prices.azure.com/api/retail/prices?$filter=serviceName%20eq%20%27Azure%20Container%20Apps%27%20and%20armRegionName%20eq%20%27westeurope%27). No Azure resources were provisioned or invoice records accessed.

- Cloud Run: [Iowa instance-based pricing, per-instance 60-second minimum and 100 ms rounding](https://cloud.google.com/run/pricing) rechecked Dec. 19. Other docs checked Dec. 18: [GPU configuration and redundancy](https://docs.cloud.google.com/run/docs/configuring/services/gpu), [billing settings](https://docs.cloud.google.com/run/docs/configuring/billing-settings), [minimum instances](https://docs.cloud.google.com/run/docs/configuring/min-instances), [GPU best practices](https://docs.cloud.google.com/run/docs/configuring/services/gpu-best-practices), and [monitoring](https://docs.cloud.google.com/run/docs/monitoring). The list-rate scenarios cover whole-GPU service instances; no cloud resources or account billing records were accessed. Iowa L4 rates, [redundancy](https://docs.cloud.google.com/run/docs/configuring/services/gpu#zonal-redundancy), [regional quotas](https://docs.cloud.google.com/run/quotas) and [SLA objectives](https://cloud.google.com/run/sla) rechecked Dec. 30.

This comparison combines the original **November 4, 2026** price pass with the **November 20** RunPod Flex check, **December 6** Baseten confirmation, the **December 10** Northflank API check, and the scoped **December 11–12** rechecks listed above. Northflank’s public H100 count differed between December 9 and the December 10–11 captures; what an account can order remains unverified. Other lifecycle contracts retain their stated dates. Reaching a URL again does not verify every historical claim or constitute an account test.

- [Koyeb pricing](https://www.koyeb.com/pricing) — H100 rate and included resources; checked Nov. 4
- [Koyeb scale-to-zero](https://www.koyeb.com/docs/run-and-scale/scale-to-zero) — GPU eligibility, preview status, idle conditions, wake path, and protocol boundary; checked Aug. 28
- [Northflank pricing](https://northflank.com/pricing) — five GPU components and separate CPU/memory rates; rechecked Dec. 11. H100 count observations are separately dated Dec. 9–11
- [Northflank Billing API](https://northflank.com/docs/v1/api/billing-api.md), [usage list](https://northflank.com/docs/v1/api/team/billing/list-usage.md), [hourly detail](https://northflank.com/docs/v1/api/team/billing/get-usage.md), and [project list](https://northflank.com/docs/v1/api/team/projects/list-projects.md) — scope, identifiers, pagination, service components, GPU-hour quantities and documented uid/uuid conflict. List/detail references checked Dec. 10; overview and project reference retain Oct. 14
- [Northflank managed GPUs](https://northflank.com/docs/v1/application/gpu-workloads/deploy-gpus-on-northflank-cloud.md), [spending monitor](https://northflank.com/docs/v1/application/billing/monitor-spending.md), and [invoice thresholds](https://northflank.com/docs/v1/application/billing/billing-thresholds.md) — provisioned-time billing, credit prerequisite, hourly refresh and payment triggers rather than experiment caps; checked Oct. 14
- [Northflank autoscaling](https://northflank.com/docs/v1/application/scale/autoscale-deployments.md) and [manual scaling](https://northflank.com/docs/v1/application/scale/scale-instances.md) — evaluation interval, moving downscale window and unavailable manual-zero state; checked Oct. 14
- [Modal pricing](https://modal.com/pricing) — H100 $0.001192/second; checked Dec. 12
- [Modal scaling](https://modal.com/docs/guide/scale) — zero default, warm minimums, and maximum-window behavior; checked Oct. 15
- [Modal cold-start guide](https://modal.com/docs/guide/cold-start) — 60-second default idle maximum, configurable range of two seconds to 60 minutes, and billable idle GPU reservation/residual memory; checked Dec. 12
- [Modal billing](https://modal.com/docs/guide/billing) — general billing and usage reporting; checked Oct. 15
- [Fal pricing](https://fal.ai/pricing) — H100 list rate; checked Nov. 4
- [Fal scaling](https://fal.ai/docs/documentation/deployment/scale-your-application), [serverless billing](https://fal.ai/docs/documentation/serverless/pricing), and [runner lifecycle](https://fal.ai/docs/documentation/deployment/runners) — zero default, idle window, termination grace, and billable phases; checked Sept. 8
- [RunPod pricing](https://www.runpod.io/pricing) — H100 PRO Flex $5.89/hour; checked Nov. 20, 2026; prior $5.39 input checked Nov. 4
- [RunPod Serverless pricing](https://docs.runpod.io/serverless/pricing.md), [worker overview](https://docs.runpod.io/serverless/workers/overview.md), and [endpoint settings](https://docs.runpod.io/serverless/endpoints/endpoint-configurations.md) — scaled-down versus running billing, image-pull exception, console worker states and channel-specific defaults; checked Nov. 3
- [RunPod REST v2 create](https://docs.runpod.io/api-reference-v2/serverless/create-a-serverless-endpoint.md) and [get endpoint](https://docs.runpod.io/api-reference-v2/serverless/get-a-serverless-endpoint.md) — defaults, scaler compatibility and configuration readback contract; checked Nov. 3, no authenticated response captured
- [RunPod REST v2 worker list](https://docs.runpod.io/api-reference-v2/serverless/list-serverless-endpoint-workers.md) — active-only inventory, job-based counts, lifecycle fallback and version fields; checked Nov. 3, not a measured invoice mapping
- [RunPod rolling releases](https://docs.runpod.io/serverless/endpoints/rolling-releases.md) and [REST v2 delete](https://docs.runpod.io/api-reference-v2/serverless/delete-a-serverless-endpoint.md) — overlap/draining and endpoint-plus-template deletion; checked Nov. 3, no teardown latency or meter cutoff measured
- [Replicate pricing](https://replicate.com/pricing) — private H100 rate; checked Nov. 4
- [Replicate billing](https://replicate.com/docs/topics/billing) and [Deployment configuration](https://replicate.com/docs/topics/deployments/create-a-deployment) — online billing, setup, idle, and configurable minimum; checked Sept. 4
- [CoreWeave pricing](https://www.coreweave.com/pricing) — H100 inference-platform rate ($8.07/GPU-hour), account access boundary, and separate eight-GPU on-demand price; checked Dec. 11
- [Baseten pricing](https://www.baseten.co/pricing/) — H100 per-minute rate; checked Nov. 4 and confirmed Dec. 6
- [Baseten autoscaling](https://docs.baseten.co/deployment/autoscaling/overview), [request lifecycle](https://docs.baseten.co/deployment/autoscaling/request-lifecycle), [scaling operations](https://docs.baseten.co/deployment/manage/scaling), and [billing](https://docs.baseten.co/organization/billing#replica-lifecycle) — defaults, zero-replica behavior, the wake endpoint, and metered phases; billing rounding is explicit in the mid-request replica-death example. Request lifecycle and scaling operations rechecked Dec. 11; billing rechecked Dec. 6.
- [Salad pricing](https://salad.com/pricing/) and [Container Engine billing](https://docs.salad.com/container-engine/explanation/billing-pricing/billing.md) — RTX 4090/5090 Lowest rates rechecked Nov. 4; included vCPU/RAM, priority distinctions and per-second running meter retain Oct. 23 checks
- [Salad deployment lifecycle](https://docs.salad.com/container-engine/explanation/container-groups/deployment-lifecycle.md) and [autoscaling settings](https://docs.salad.com/container-engine/reference/autoscaling/settings.md) — running-to-ready initialization, group versus worker status, propagation and desired scaling configuration; checked Oct. 23
- [Salad Job Queues](https://docs.salad.com/container-engine/explanation/job-processing/job-queues.md) and [Using Queues](https://docs.salad.com/container-engine/how-to-guides/job-processing/using-queues.md) — four attempts, response-size limit, cancelled work, deletion/detachment and stale-worker behavior; checked Oct. 23
- [Salad stop](https://docs.salad.com/reference/saladcloud-api/container-groups/stop-container-group.md), [delete](https://docs.salad.com/reference/saladcloud-api/container-groups/delete-container-group.md) and [instance list](https://docs.salad.com/reference/saladcloud-api/container-groups/list-container-group-instances.md) — accepted operations and observable instance fields, not an exact billing ledger; checked Oct. 23
- [Salad organization billing](https://docs.salad.com/general/explanation/billing.md) — delayed balance-exhaustion shutdown, possible overrun invoice and project usage graphs; checked Oct. 23
- HostFleet GPU dataset: 21-provider catalog with dataset-wide verification date Sept. 24, 2026. The selected Northflank cells match the Dec. 11 public rates; this refresh does not change the dataset-wide verification date.

*Need an allocated GPU Pod after testing the serverless lifecycle? This is a labeled affiliate link; source citations above remain direct. <a href="/go/runpod" rel="sponsored nofollow">RunPod signup (affiliate)</a> supports HostFleet at no extra cost to you. Re-check the exact GPU, cloud tier, region, storage, and current price before purchase.*
