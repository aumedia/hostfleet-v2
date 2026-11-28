---
title: "A100 rental prices 2026: hourly rates and monthly billing conflicts"
description: "Compare dated A100 rental rates and Vultr’s conflicting monthly billing text. See actual-hour versus capped estimates before treating a quote as a budget."
pubDate: "2026-07-31"
updatedDate: "2026-11-28"
category: "ai-hosting"
author: Alex Harmon
draft: false
---

*Affiliate disclosure: HostFleet may earn a commission through the labeled signup link below. It does not change our analysis. See our [methodology and affiliate policy](https://hostfleet.net/about/).*

**Source-backed A100 rental comparison; totals are calculated estimates, not measured invoices.** This November 28, 2026 refresh checks Vultr's selected A100 API plan and conflicting monthly-billing documentation. Its unchanged **$2.397/hour** input gives **$1,725.84 for 720 allocated hours**, but a 31-day month has 744 hours. The billing article's body now describes actual calendar hours while its summary still describes a 730-hour GPU cap. Those assumptions differ by **$33.56** for the selected A100 over 31 days. Neither the API's **$1,750 monthly field** nor a documentation branch is a proven charge ceiling. No GPU was rented, stock confirmed, throughput benchmarked or invoice inspected.

> **Vultr selected API plans and conflicting billing article checked:** November 28, 2026; direct marketing page returned HTTP 403<br>
> **Verda, RunPod and Lambda's five selected comparison inputs:** November 17, 2026; not rechecked today<br>
> **Other 15 comparison inputs:** October 18, 2026; not rechecked today<br>
> **Other billing and cleanup documentation:** retains October 18 or October 25 checks beside each claim<br>
> **Dataset-wide baseline:** September 24, 2026; this targeted refresh does not advance it<br>
> **Currency and planning:** public USD list inputs before tax; 720 billable hours is a scenario, not a monthly plan

# A100 rental prices in 2026: compare exact products, regions and dates

**In the retained November 17 check, Verda's headline A100 40/80 GB VM rates were $1.716/$2.398 per hour; RunPod's selected Secure PCIe Pod is $2.09/hour and its separate A100 Flex worker tier is $2.99/hour.** All four were higher than this guide's November 10 observations; none was rechecked November 28. Lambda's one-GPU A100 40 GB PCIe and SXM shapes listed **$1.99/GPU-hour**, captured after the previously announced tariff's effective date rather than before it.

| Selected input | November 10 observation | November 17 observation | 720-hour compute estimate | Increase over prior input |
|---|---:|---:|---:|---:|
| Verda A100 40 GB headline VM | $1.657/hr | **$1.716/hr** | **$1,235.52** | **$42.48** |
| Verda A100 80 GB headline VM | $2.316/hr | **$2.398/hr** | **$1,726.56** | **$59.04** |
| RunPod A100 Secure PCIe Pod | $1.79/hr | **$2.09/hr** | **$1,504.80** | **$216.00** |
| RunPod A100 Serverless Flex | $2.72/hr | **$2.99/hr** | **$2,152.80** | **$194.40** |

Sources for the retained November 17 observations: [Verda pricing](https://verda.com/pricing), its [instance-types API](https://api.verda.com/v1/instance-types), and [RunPod pricing](https://www.runpod.io/pricing), checked November 17. The prior inputs are this guide's November 10 saved checks, not vendor-announced change dates. These scenarios assume 720 continuously billable hours at the selected input and exclude storage and other charges. Flex worker-hours and allocated Pod hours are not equivalent useful work.

The retained October 18 comparison has Jarvis Labs' **$0.89/hour** 40 GB offer and Thunder's **$1.09/hour** 80 GB base at its low end. Those observations are useful shortlist inputs, **not a newly verified cheapest-provider claim**. Hardware variant, stock, host resources and release operations can change the buying decision.

## A100 40 GB: selected VM and GPU-allocation inputs

Check model weights, KV cache, runtime workspace, context and concurrency before choosing the smaller card. The [VRAM sizing guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) explains the assumptions. Lambda's November 17 one-GPU public tariff is shown separately below, with its own configuration and effective-date context.

| Provider / product | Native price | Hourly input | 720-hour estimate | Cost boundary | Source / verified |
|---|---:|---:|---:|---|---|
| **Jarvis Labs** | $0.89/hr | $0.89/hr | **$640.80** | One-GPU on-demand instance | [Official source](https://jarvislabs.ai/pricing), Oct. 18, 2026 |
| **Verda** | $1.716/hr | $1.716/hr | **$1,235.52** | SXM4 VM; 22 CPU, 120 GB RAM; storage extra | [Official source](https://verda.com/pricing), Nov. 17, 2026 |
| **Modal** | $0.000583/sec | $2.0988/hr | **$1,511.14** | GPU allocation only; CPU and memory extra | [Official source](https://modal.com/pricing), Oct. 18, 2026 |
| **Paperspace** | $3.09/hr | $3.09/hr | **$2,224.80** | Machine compute; default SSD billed separately | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), Oct. 18, 2026 |


**Separate GPU component:** [Northflank pricing](https://northflank.com/pricing), checked October 18, lists **$1.42/GPU-hour**, or **$1,022.40** for 720 GPU-component hours before CPU, memory, storage and egress. This is not a complete service quote and is not ranked with VMs.

## A100 80 GB: products with different operating boundaries

A VM, Pod, application Instance, serverless worker and managed replica do not buy the same service. Modal's GPU allocation excludes CPU and memory; other rows have their own inclusions. These are rate inputs, not equal-performance comparisons.

| Provider / product | Native price | Hourly input | 720-hour estimate | Cost boundary | Source / verified |
|---|---:|---:|---:|---|---|
| **Thunder Compute** | $1.09/hr | $1.09/hr | **$784.80** | 8 vCPU, 64 GB RAM, first 100 GB disk included | [Official source](https://www.thundercompute.com/pricing), Oct. 18, 2026 |
| **Hyperstack** | $1.35/hr | $1.35/hr | **$972.00** | Selected PCIe VM; CPU, RAM and local storage included | [Official source](https://www.hyperstack.cloud/gpu-pricing), Oct. 18, 2026 |
| **Massed Compute** | $1.35/hr | $1.35/hr | **$972.00** | Base VM; not its separate SXM4 offer | [Official source](https://vm.massedcompute.com/pricing), Oct. 18, 2026 |
| **Jarvis Labs** | $1.49/hr | $1.49/hr | **$1,072.80** | One-GPU on-demand instance | [Official source](https://jarvislabs.ai/pricing), Oct. 18, 2026 |
| **Koyeb** | $1.60/hr | $1.6/hr | **$1,152.00** | A100 application Instance; not the separate SXM tier | [Official source](https://www.koyeb.com/pricing), Oct. 18, 2026 |
| **RunPod Secure Pods** | $2.09/hr | $2.09/hr | **$1,504.80** | Secure Cloud A100 PCIe Pod; disks extra | [Official source](https://www.runpod.io/pricing), Nov. 17, 2026 |
| **Verda** | $2.398/hr | $2.398/hr | **$1,726.56** | SXM4 VM; 22 CPU, 120 GB RAM; storage extra | [Official source](https://verda.com/pricing), Nov. 17, 2026 |
| **Vultr Cloud GPU** | $2.397/hr | $2.397/hr | **$1,725.84** | Selected API plan; `ewr` catalog entry, stock unconfirmed | [Official source](https://api.vultr.com/v2/plans?per_page=500), Nov. 28, 2026 |
| **Modal** | $0.000694/sec | $2.4984/hr | **$1,798.85** | GPU allocation only; CPU and memory extra | [Official source](https://modal.com/pricing), Oct. 18, 2026 |
| **CoreWeave Inference** | $2.70/hr | $2.7/hr | **$1,944.00** | Inference-platform customers; not a self-service VM | [Official source](https://www.coreweave.com/pricing), Oct. 18, 2026 |
| **RunPod Serverless Flex** | $2.99/hr | $2.99/hr | **$2,152.80** | Worker-tier rate; not a reserved card | [Official source](https://www.runpod.io/pricing), Nov. 17, 2026 |
| **Paperspace** | $3.18/hr | $3.18/hr | **$2,289.60** | Machine compute; default SSD billed separately | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), Oct. 18, 2026 |
| **Baseten** | $0.06667/min | $4.0002/hr | **$2,880.14** | Managed deployment; native price per minute | [Official source](https://www.baseten.co/pricing/), Oct. 18, 2026 |
| **Replicate** | $0.001400/sec | $5.04/hr | **$3,628.80** | Private deployment; online time includes setup and idle | [Official source](https://replicate.com/pricing), Oct. 18, 2026 |


**Separate GPU component:** [Northflank pricing](https://northflank.com/pricing), checked October 18, lists **$1.76/GPU-hour**, or **$1,267.20** for 720 GPU-component hours before other resources.

There are **18 product rows above, two Northflank components, and one separately checked Lambda tariff below**. The tables extend the A100 entries behind our [GPU pricing table](https://hostfleet.net/gpu-pricing/), using direct official checks where they differ from older dataset cells. This article does not modify the dataset. Each row keeps its own evidence date; a recent article update does not refresh every provider.

For hourly inputs, multiply by 720. For per-second inputs, multiply by 3,600 and then 720; for per-minute inputs, multiply by 60 and then 720. Preserve native precision and round only the final money total. All estimates exclude tax, discounts, credits, separately billed resources, additional replicas, account-plan charges and billing-unit rounding. No public catalog row establishes account access, quota or regional stock.

## Vultr: a monthly model is not necessarily a monthly cap

Vultr is analyzed here as a billing-reconciliation example, not a signup recommendation. **The November 28 public documentation conflicts with itself. Get the exact-SKU answer before using a monthly estimate as a budget.**

### What the public catalog establishes

**API checked November 28, 2026.** The [plans API](https://api.vultr.com/v2/plans?per_page=500) lists `vcg-a100-12c-120g-80vram` at **$2.397/hour**, unchanged from the November 22 and October 18 captures. Its **$1,750 `monthly_cost`** is a catalog field, not a verified maximum charge. The response contains 140 unique plans, matching its total, with no next page. Vultr's [marketing pricing page](https://www.vultr.com/pricing/) returned **HTTP 403** again; the API does not close that cross-check gap.

The selected plan lists 12 vCPUs, 122880 MB RAM, a 1400 GB disk field and `ewr` under `locations`. Its `invoice_type` is `hourly`, `type` is `vdm` and `disk_type` is `DEDICATEDMETAL`. Neither a `vcg-` ID prefix nor these type fields settle whether a general GPU or Bare Metal billing rule applies to the SKU. Catalog location eligibility is not live stock, account access or a launch quote.

HostFleet's [GPU pricing table](https://hostfleet.net/gpu-pricing/) retains the dataset's older date and rounded **$2.40/hour** display input. This guide uses the API's native **$2.397/hour**. At 720 hours, multiplying the rounded display input would overstate this scenario by **$2.16**. This targeted article refresh does not update the dataset.

### The body changed; the displayed update date did not

The [server-billing article](https://docs.vultr.com/support/platform/billing/how-am-i-billed-for-my-servers), fetched November 28, still displays **“Updated 26 October 2026.”** Its GPU/VX1 body now says:

> Billed on a 730-hour monthly model, aligned with the industry standard for hourly calculations. You are billed for the actual number of hours in each calendar month, for example 720 hours in a 30-day month or 744 hours in a 31-day month.

But the same page's summary says:

> Vultr bills servers hourly, capped at 672 hours a month or 730 for GPU, with invoices generated on the 1st.

A **730-hour model** and a **730-hour cap** give different results in a 744-hour month. Do not silently choose the summary or reinterpret the body as a cap. Our saved November 22 body said “Billed up to 730 hours per month, aligned with the industry-standard monthly cap.” That is historical evidence, superseded as the current-body description by today's capture. The observed wording drift does **not** establish a tariff-change date, policy effective date or invoice change on November 28.

The current body also documents **up to 672 hours for other server types, including Bare Metal**, a **one-hour minimum billing unit**, charges beginning at deployment whether powered on or off, continued billing for stopped-but-not-destroyed servers, and invoices on the first. Those are documented semantics, not measured billing cutoffs or a resolution of the selected plan's category.

### Calendar-month estimates: three hypotheses, not an invoice range

Assume one selected A100 instance remains allocated without interruption throughout one calendar month. With the **November 28 $2.397/hour API input**, keep these calculations separate:

    current-body actual-hour hypothesis = $2.397 × calendar hours
    current-summary 730h-cap hypothesis = $2.397 × min(calendar hours, 730)
    other-server 672h-cap sensitivity = $2.397 × min(calendar hours, 672)

The last branch is an explicitly unconfirmed category sensitivity, **not a claim that A100 uses 672 hours**. None of these formulas is certified for the SKU. The **$1,750 monthly catalog field stays separate**.

| One calendar month | Calendar hours | Body: actual-hour hypothesis | Summary: 730h-cap hypothesis | Other-server: 672h sensitivity |
|---|---:|---:|---:|---:|
| 28 days | 672 | $1,610.78 | $1,610.78 | $1,610.78 |
| 29 days | 696 | $1,668.31 | $1,668.31 | $1,610.78 |
| 30 days | 720 | $1,725.84 | $1,725.84 | $1,610.78 |
| 31 days | 744 | $1,783.37 | $1,749.81 | $1,610.78 |

**Derived November 28 from the linked API and the labeled assumptions.** Preserve native precision and round only final money totals. For 31 days, the body branch exceeds the summary branch by **14 billable hours**, or **$33.558 before rounding ($33.56)**. It exceeds the separate monthly catalog field by **$33.368 ($33.37)**. Conversely, 730 times the raw hourly rate falls **$0.19** below that catalog field. A near match is not proof of a provider rounding rule.

The table excludes taxes, discounts, storage/snapshots, bandwidth overage and billing-unit rounding. It does not cover cross-month lifetimes, deletion/re-creation or multiple instances. These alternatives are **not bounds on the invoice**, and choosing the largest compute scenario does not create an enforced spending cap.

### The L40S cross-check exposes the same trap

The **November 28 API** lists `vcg-l40s-16c-180g-48vram` at **$1.671/hour** and **$1,122.91 monthly**, unchanged from November 22. It now lists `atl`; the prior empty locations list is historical. This remains catalog evidence, not capacity. Its `type=vcg` and `disk_type=CLOUDGPU` do not certify a billing branch.

Multiplying the native hourly rate by 672 gives **$1,122.912**, close to the catalog monthly value. But 730 hours gives **$1,219.83** and 744 hours gives **$1,243.224**, respectively **$96.92** and **$120.314 ($120.31)** above the monthly field. Under the conflicting body-versus-summary formulas, the 31-day difference is **$23.394 ($23.39)**. These derived comparisons illustrate why a catalog coincidence cannot settle billing; they do not make L40S an equal-performance A100 substitute.

### Ask for a plan-specific answer before paying

Get a read-only quote or written clarification tied to the **exact plan ID, account and region**:

1. Does this SKU follow the GPU or other-server/Bare Metal category, and is 730 a divisor or a maximum number of billed hours?
2. In a 31-day month, are 744 hours charged or capped, and which text supersedes the conflicting summary/body?
3. How does `monthly_cost` affect actual charges? Confirm native precision, minimum unit, partial-hour rounding and any monetary cap separately.
4. What resets per calendar month or per instance, and what changes after deletion/re-creation or a month boundary?
5. What written policy and effective date apply, and which disks, IPs, snapshots or transfer charges survive compute cleanup?

The documented stopped-instance rule calls for planning provider-side destruction after preserving needed data, not treating guest shutdown as release. Save exact resource IDs, source captures, written quote and lifecycle events, then reconcile attributable usage and invoice lines. No authenticated quote, paid test, teardown timing or settled invoice was inspected. Until the documentation conflict is resolved for the SKU, keep the monthly estimate conditional.

## Verda: exact SKU and region matter

**Prices and machine shapes checked November 17, 2026.** The [pricing page](https://verda.com/pricing) and [public instance-types API](https://api.verda.com/v1/instance-types) agree on the following headline one-GPU on-demand USD inputs. Each includes **22 CPU and 120 GB RAM**, with storage separate. Do not substitute neighboring Spot or Serverless fields.

| Exact SKU | November 10 observation | November 17 headline price | Difference per hour | Difference over 720 hours |
|---|---:|---:|---:|---:|
| `1A100.40S.22V`, SXM4 40 GB | $1.657 | **$1.716** | +$0.059 | **+$42.48** |
| `1A100.22V`, SXM4 80 GB | $2.316 | **$2.398** | +$0.082 | **+$59.04** |

These are differences between saved observations, not proof the increase happened on either check date. The November 17 headline 80 GB estimate is `2.398 × 720 = $1,726.56`. Rounding the hourly input to $2.40 before multiplication would overstate that scenario by **$1.44**.

**The API also exposes different regional prices.** In the same November 17 capture, `location_prices` lists **$2.386/hour** for the 80 GB SKU in FIN-01, FIN-02 and FIN-03, below the headline `price_per_hour` of $2.398. The 40 GB SKU lists **$1.699/hour in FIN-02**, versus **$1.716/hour in FIN-01 and FIN-03**. At 720 hours the selected regional inputs would give **$1,717.92** for 80 GB and **$1,223.28** for 40 GB in FIN-02, before storage.

The comparison tables use the public headline inputs for consistency, not a claim that every region charges that amount. Save the exact SKU, location, native quote and timestamp before launch; the catalog alone establishes neither your final account quote nor stock.

### Prepaid cash draw is not the same as settled usage

The [Verda billing guide](https://docs.verda.com/account/billing/pricing-and-billing/), **checked October 25**, describes prepaid **10-minute increments** and refunds the unused terminated portion within the next billing period. The October 25 observation remains historical. A separate November 23 check of the replacement canonical page confirms the same prepaid-increment and unused-portion refund wording; it is documentation evidence, not a measured refund.

At the **November 17 headline $2.398/hour 80 GB rate**, ignoring region-specific pricing:

    one nominal 10-minute block = $2.398 / 6 ≈ $0.399667
    20 nominal minutes ≈ $0.799333
    three nominal prepaid blocks = $1.199

The three-block case is a stress scenario, not a claim that a 20-minute run necessarily incurs three deductions. Gross prepaid deductions, refunds and final net usage are different quantities. An elapsed-time estimate below one dollar does not establish a maximum debit below one dollar. Storage, period alignment, creation time and delayed cleanup need separate allowances.

### Shutdown is not release, and deletion is not always complete cleanup

Verda's [lifecycle guide](https://docs.verda.com/instances/shutdown-and-delete/), **checked October 25**, says shutdown instances continue charging. With the November 17 selected 80 GB rate, eight billable hours cost an estimated **$19.18**; an additional 160 unattended billable hours add **$383.68**. Those assumptions produce **$402.86** for 168 billable hours, before storage. This is a conditional failure scenario, not an observed penalty.

The same retained console guide says no storage is selected for deletion by default. The October 25 [API schema](https://api.verda.com/v1/openapi.json) instead says omitting `volume_ids` on an instance action deletes only the OS volume and detaches the rest. Inspect the exact interface you use and enumerate storage explicitly.

For disposable data, the instance action uses `delete_permanently=true`; standalone `DELETE /v1/volumes/{volume_id}` uses the different request-body field **`is_permanent=true`**. Permanent deletion is irreversible. The [storage-deletion guide](https://docs.verda.com/storage/deleting-storage/index.md), checked October 25, documents a **96-hour** restoration window and a PAYG restore charge covering the deleted interval. Preserve valuable data deliberately rather than using permanent deletion as a default.

The retained API contract documents **HTTP 207 partial failures** for `PUT /v1/instances`. Inspect every per-resource result. Check instance inventory, active volumes and trash; a failed or filtered list is not proof of absence. If creation times out after submission, reconcile the request and inventory before retrying to avoid duplicate resources.

The October 25 schema exposes a balance `amount` and `currency`, not an attributable per-instance usage ledger. `price_per_hour` and volume quote fields are not accrued charges. The [CLI cost/status guide](https://docs.verda.com/developer-tools/verda-cli/reference/cost-and-status/) describes estimates; [audit logs](https://docs.verda.com/account/audit-logs/) describe actions, not independently measured billable seconds. Reconcile attributable usage and refunds separately from lifecycle observations.

## Lambda: the public tariff is no longer future-only

**Public page checked November 17, 2026.** The [instances page](https://lambda.ai/instances) lists the following **1x GPU** A100 40 GB configurations. This capture is after **November 16, 2026 at 00:00 UTC**, the effective instant in the guide's saved November 10 announcement. The November 17 captured source no longer contains that future-effective notice; the public prices remain $1.99/GPU-hour.

| One-GPU shape | CPU / RAM / storage | Public price | 720-hour compute scenario |
|---|---|---:|---:|
| A100 PCIe 40 GB | 30 vCPU, 225 GiB RAM, 512 GiB SSD | $1.99/GPU-hour | $1,432.80 |
| A100 SXM 40 GB | 30 vCPU, 220 GiB RAM, 512 GiB SSD | $1.99/GPU-hour | $1,432.80 |

**Source and date for both rows:** [Lambda instances](https://lambda.ai/instances), November 17, 2026. The comparison counts only the PCIe shape as its selected Lambda input; the SXM row clarifies the separate configuration, not a second selected rate.

This is a November 17 public table observation, **not an authenticated account quote, available-capacity check or evidence of how a job spanning the transition was billed**. The scenario assumes one GPU and 720 billable hours at the displayed rate. Match the 1x tab rather than borrowing a multi-GPU row; distinguish prices per GPU from complete-instance API quotes before multiplying by GPU count. The useful update is the evidence status, even though the number is unchanged.

### Keep Lambda's older billing checks separate

The following official documentation retains its **October 18, 2026** check date:

- [Managing billing](https://docs.lambda.ai/public-cloud/manage-billing/) says credits appear immediately but usage is applied against them after the weekly billing cycle. An unchanged balance is not evidence that a run was free or a reliable short-test abort signal.
- [Instance management](https://docs.lambda.ai/public-cloud/on-demand/creating-managing-instances/) warns guest `shutdown` or `poweroff` enters **Alert** while billing continues. Use provider termination instead.
- The [Cloud API schema](https://docs.lambda.ai/api/cloud/) has a termination example whose `terminated_instances` array still contains status **`terminating`**. A successful response is not proof of completed teardown or a precise billing cutoff.
- [Billing](https://docs.lambda.ai/public-cloud/billing/) specifies one-minute increments, launch/health-check start conditions and termination as the end. Filesystems bill while they exist, even unmounted; the example storage rate is illustrative, not a current quote. The [filesystem guide](https://docs.lambda.ai/public-cloud/filesystems/) describes these separately retained resources.

Record exact resource IDs and lifecycle timestamps, confirm final inventory, and reconcile Usage and invoice evidence. If per-resource attribution or posting lag is unknown, leave it unknown rather than turning a balance delta into a measured bill.

## RunPod: both selected A100 rates increased

**Public rates checked November 17, 2026.** The [pricing page](https://www.runpod.io/pricing) lists **$2.09/hour** for Secure Cloud A100 PCIe Pods and **$2.99/hour** for the A100 Serverless Flex worker tier. The Secure price agrees across the visible table, FAQ and embedded Secure Cloud offer. Neither input is Community Cloud, a reserved cluster or proof of account-visible stock.

At 720 continuously billable hours, those inputs give **$1,504.80** for the selected Pod and **$2,152.80** for the Flex tier. Compared with this guide's November 10 $1.79/$2.72 observations, the same scenarios rise **$216.00/$194.40**. Source retrieval dates do not establish when RunPod changed the tariff.

At 100 billable worker-hours, Flex gives **$299.00**; a Pod released after 100 allocated hours gives **$209.00**. These compute-only sensitivities do not establish equal performance, host resources or an all-in bill. A bursty endpoint need not accumulate 720 worker-hours, but a completed request alone does not establish worker release.

The [Pod pricing documentation](https://docs.runpod.io/pods/pricing), **checked October 18**, says container-disk data is erased on stop while retained volume disk keeps billing. It lists volume disk at **$0.10/GB-month running** and **$0.20/GB-month stopped**; network volumes are separate. Those storage rates were not rechecked today. The [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/) covers worker lifecycle and wider billing boundaries with its own dates.

## Thunder and CoreWeave: two different budgeting boundaries

**The prices and documentation in this section retain October 18, 2026 checks; none was reverified today.**

**Thunder:** its [pricing page](https://www.thundercompute.com/pricing) and [public pricing API](https://api.thundercompute.com:8443/v1/pricing), checked October 18, support the **$1.09/hour** A100 base. The page includes **eight vCPUs, 64 GB RAM and the first 100 GB disk per GPU**. Additional vCPUs cost **$0.04/vCPU-hour**. Do not resurrect the obsolete calculation that added four mandatory paid CPUs to the base. Its [billing guide](https://www.thundercompute.com/docs/billing) documents per-minute running compute and instructs customers to delete finished instances to stop billing.

**CoreWeave:** the **$2.70/GPU-hour** A100 rate on [official pricing](https://www.coreweave.com/pricing), checked October 18, is for inference-platform customers, not a self-service one-GPU VM quote. Its [scaling guide](https://docs.coreweave.com/products/inference/scaling) requires at least **one replica** and says scale-to-zero is unsupported. Holding one selected A100 replica billable for 720 hours gives the **$1,944.00** GPU list-rate planning floor before other charges. The [billing guide](https://docs.coreweave.com/products/inference/billing) measures deployment compute in GPU-hours. The [deployment guide](https://docs.coreweave.com/products/inference/models) says disabling stops traffic and preserves configuration; it does not establish GPU release or zero charges.

## Koyeb: include the idle tail

For request-waking workloads, consult the [serverless GPU matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/). Koyeb's [scale-to-zero guide](https://www.koyeb.com/docs/run-and-scale/scale-to-zero), checked October 18, still labels the feature public preview and gives eligible Standard CPU/GPU Instances a **five-minute default idle period**. At the selected $1.60/hour A100 rate, that nominal tail is **$0.1333**, excluding startup, useful work, other Instances and additional resources. It is not a per-request charge or a measured cutoff.

## Make the shortlist actionable

1. **Fit the workload first.** Match GPU memory, PCIe/SXM variant, count and runtime headroom; a cheaper card that cannot hold the workload is not an alternative.
2. **Get a current quote.** Record native unit, exact SKU, region, resources, account access and effective date. Public list prices do not establish stock.
3. **Price the full allocation.** Add applicable startup, useful work, retries, warm retention, extra replicas and cleanup time. Price storage independently.
4. **Test the correct release path.** Guest poweroff, a completed job, an accepted delete request and confirmed teardown are different events.
5. **Keep measurement honest.** Reconcile resource IDs against attributable usage, refunds and invoices. No rate table measures throughput or a second-exact billing cutoff.

Against this guide's November 10 observations, the headline 720-hour scenarios rise **$42.48/$59.04** for Verda 40/80 GB and **$216.00/$194.40** for RunPod Pod/Flex. Verda's regional fields can change the selected input again. Lambda's unchanged price is now captured after the announced effective instant. Check the exact product, region and quote status as carefully as the headline number. For Vultr, resolve the exact-SKU monthly policy before treating a 720-hour scenario or catalog monthly field as a budget ceiling.

## Continue the deployment decision

- **Need help deciding between 40 and 80 GB?** Use the [Llama 70B VRAM guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) before treating a rate ordering as a hardware recommendation.
- **Need a request-waking endpoint?** Compare the [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) for startup, idle tails and warm minimums.
- **Already have the configuration?** Put useful work, billed startup, idle retention and storage into the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) using your own dated quote.

## Sources and verification scope

**November 28, 2026 — targeted Vultr recheck:** [public plans API](https://api.vultr.com/v2/plans?per_page=500) for A100/L40S native hourly/monthly fields, plan types and locations; [server billing](https://docs.vultr.com/support/platform/billing/how-am-i-billed-for-my-servers) for the conflicting actual-hour body and 730-cap summary, unchanged displayed update date, minimum unit and deployed-to-destroyed treatment. The marketing page returned HTTP 403. Source bodies, UTC retrieval times, hashes and independent decimal calculations are saved in HostFleet's November 28 draft evidence. No catalog field establishes stock, a settled invoice or a spending cap.

**November 22, 2026 — historical Vultr capture:** the then-current billing body described a 730-hour GPU cap. Its saved body and source metadata support the wording comparison; they do not establish today's policy. The November 28 source supersedes that current-body interpretation. A100/L40S hourly and monthly inputs remain unchanged; L40S catalog locations changed from empty to `atl`. Neither observation establishes the effective instant of a tariff or capacity change.

**November 17, 2026 — five selected inputs:** [Verda pricing](https://verda.com/pricing) and [public instance catalog](https://api.verda.com/v1/instance-types) for two exact on-demand A100 VMs, headline and regional fields; [RunPod pricing](https://www.runpod.io/pricing) for Secure PCIe Pods and the A100 Flex tier; [Lambda instances](https://lambda.ai/instances) for one-GPU PCIe/SXM shapes captured after the previously announced effective instant. Public source inspection only, not rendered-console, authenticated quote or inventory evidence. Source bodies, UTC retrieval times, hashes, calculations and internal-link checks are saved in HostFleet's November 17 A100 evidence ledger.

**November 10, 2026 — comparison history:** the prior Verda and RunPod prices in the change tables are this guide's saved observations. The Lambda page then contained the November 16, 00:00 UTC effective-date notice. Those records establish historical comparison inputs, not today's account prices or a change date for Verda/RunPod.

**November 23, 2026 — Verda citation repair:** the canonical [billing guide](https://docs.verda.com/account/billing/pricing-and-billing/), [shutdown/deletion guide](https://docs.verda.com/instances/shutdown-and-delete/), [CLI cost/status guide](https://docs.verda.com/developer-tools/verda-cli/reference/cost-and-status/) and [audit logs](https://docs.verda.com/account/audit-logs/) each returned HTTP 200 with substantive text. They still describe prepaid 10-minute billing with unused-portion refunds, continued shutdown charges and storage retained by default, cost estimates/hourly burn rates, and action events respectively. These checks corroborate those specific claims; they do not refresh GPU prices, the API contract, storage-restoration policy or the older observations below. Canonical source bodies, UTC retrieval times and hashes are saved separately from the October captures.

**October 25, 2026 retained evidence:** Verda prepayment/refund, shutdown, storage deletion, API field names and partial failures, quote-versus-ledger distinctions. These documentation checks do not inherit the November 28 date. The older lifecycle sources do not establish current account prices.

**October 18, 2026 retained evidence:** the other 15 comparison rates, direct official links beside them, and the separately cited Lambda, RunPod storage, Thunder, CoreWeave and Koyeb lifecycle rules. Vultr's selected API plan had an empty `locations` list on October 18; the November 22 and November 28 API captures supersede that historical field with `ewr`, without confirming capacity. Northflank remains GPU-component-only. Baseten's native per-minute input is retained historical pricing evidence, not a fresh JavaScript-page extraction.

Conversions preserve native rates and round final money totals. Historical ranking and documentation are labeled, not relabeled current. The dataset-wide baseline remains September 24. No paid deployment, performance test, account invoice, storage restoration, exact meter cutoff or spending cap was measured. The next step is a read-only quote, access and cleanup check before a bounded deployment test.

*Need self-managed Pods? This labeled affiliate link supports HostFleet at no extra cost to you: <a href="/go/runpod" rel="sponsored nofollow">RunPod signup (affiliate)</a>. Verify the exact GPU, region, account quote and storage behavior before purchase. All source citations remain direct and non-affiliate.*
