---
title: "A100 rental prices: hourly rates and monthly billing"
description: "Compare dated A100 rental prices from Verda, RunPod, Modal and more. See why Vultr’s hourly rate and monthly catalog field do not establish an invoice cap."
pubDate: "2026-07-31"
updatedDate: "2027-01-01"
category: "ai-hosting"
author: Alex Harmon
draft: false
---
*Affiliate disclosure: HostFleet may earn a commission through the labeled signup link below. See our [methodology and affiliate policy](https://hostfleet.net/about/).*

**Source-backed A100 rental comparison, not a benchmark or invoice audit.** On January 1, 2027, Verda listed its selected 40 GB and 80 GB VMs at **$1.406/hour** and **$1.905/hour**. That is **$1,012.32** and **$1,371.60** for 720 billable hours of compute, before storage and tax. In the December 6 comparison, Modal's 80 GB GPU allocation worked out to **$2.6892/hour before CPU and RAM**, and CoreWeave listed **$4.24/hour for eligible single-GPU inference** versus **$33.92/hour for its eight-GPU on-demand instance**. Vultr's selected A100 stayed at **$2.397/hour** in the API, but the public billing guide still gives conflicting monthly rules. If you have an existing usage ledger, **673 and 731 allocated hours** are the first whole-hour checkpoints that distinguish the three candidate formulas. You do not need to rent a GPU to ask for a plan-specific answer.

> **January 1, 2027:** Two Verda A100 prices rechecked against its public rate card and exact-SKU API.<br>
> **December 6, 2026:** Ten selected A100 price inputs were checked in that pass. Vultr's two additional catalog examples and billing language were checked separately.<br>
> **Older checks:** The remaining inputs retain their November 17 or October 18 dates. The [GPU pricing dataset](https://hostfleet.net/gpu-pricing/) still carries its September 24, 2026 global baseline; this guide does not change it.<br>
> **Estimate basis:** USD before tax; 720 continuously billable hours for the listed purchase unit, not a monthly quote. Stock, access, throughput and invoices were not tested.

## A100 40 GB: selected rates

Check that model weights, KV cache and runtime workspace fit at your intended context and concurrency. The [VRAM sizing guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) walks through the sizing tradeoff.

| Provider / product | Native price | Hourly input | 720-hour estimate | What the price buys | Source / checked |
|---|---:|---:|---:|---|---|
| **Jarvis Labs** | $0.89/hr | $0.89/hr | **$640.80** | One-GPU on-demand instance | [Official source](https://jarvislabs.ai/pricing), Oct. 18, 2026 |
| **Verda** | $1.406/hr | $1.406/hr | **$1,012.32** | SXM4 VM; 22 CPU, 120 GB RAM; storage extra | [Official source](https://verda.com/pricing), Jan. 1, 2027 |
| **Modal** | $0.000608/sec | $2.188800/hr | **$1,575.94** | GPU allocation only; CPU and memory extra | [Official source](https://modal.com/pricing), Dec. 6, 2026 |
| **Paperspace** | $3.09/hr | $3.09/hr | **$2,224.80** | Machine compute; default SSD billed separately | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), Oct. 18, 2026 |

**Separately scoped inputs:** [Lambda's instance page](https://lambda.ai/instances) listed **$1.99/GPU-hour** for one-GPU A100 40 GB PCIe and SXM shapes on **November 17**, after the announced November 16 tariff took effect. That is **$1,432.80** for 720 billable hours; only the PCIe shape is counted as the selected Lambda input. [Northflank](https://northflank.com/pricing) listed a **$1.42/GPU-hour** component on **October 18**, or **$1,022.40** for 720 component hours before CPU, memory, storage and egress. Neither source was rechecked December 6.

## A100 80 GB: compare the product, not just the chip

| Provider / product | Native price | Hourly input | 720-hour estimate | What the price buys | Source / checked |
|---|---:|---:|---:|---|---|
| **Thunder Compute** | $1.09/hr | $1.09/hr | **$784.80** | 8 vCPU, 64 GB RAM, first 100 GB disk included | [Official source](https://www.thundercompute.com/pricing), Oct. 18, 2026 |
| **Massed Compute** | $1.39/hr | $1.39/hr | **$1,000.80** | Base VM; 16 vCPU and 96 GB RAM; separate SXM4 and DGX rows | [Official source](https://vm.massedcompute.com/pricing), Dec. 6, 2026 |
| **Hyperstack** | $1.40/hr | $1.40/hr | **$1,008.00** | One PCIe GPU; 28 CPU, 120 GB RAM; CANADA-1 catalog flavor | [Official source](https://www.hyperstack.cloud/gpu-pricing), Dec. 6, 2026 |
| **Jarvis Labs** | $1.49/hr | $1.49/hr | **$1,072.80** | One-GPU on-demand instance | [Official source](https://jarvislabs.ai/pricing), Oct. 18, 2026 |
| **Koyeb** | $1.60/hr | $1.6/hr | **$1,152.00** | A100 application Instance; not the separate SXM tier | [Official source](https://www.koyeb.com/pricing), Oct. 18, 2026 |
| **Verda** | $1.905/hr | $1.905/hr | **$1,371.60** | SXM4 VM; 22 CPU, 120 GB RAM; storage extra | [Official source](https://verda.com/pricing), Jan. 1, 2027 |
| **RunPod Secure Pods** | $2.09/hr | $2.09/hr | **$1,504.80** | Secure Cloud A100 PCIe Pod; disks extra | [Official source](https://www.runpod.io/pricing), Dec. 6, 2026 |
| **Vultr Cloud GPU** | $2.397/hr | $2.397/hr | **$1,725.84** | API catalog only; EWR listed, stock unconfirmed | [Official source](https://api.vultr.com/v2/plans?per_page=500), Dec. 6, 2026 |
| **Modal** | $0.000747/sec | $2.689200/hr | **$1,936.22** | GPU allocation only; CPU and memory extra | [Official source](https://modal.com/pricing), Dec. 6, 2026 |
| **RunPod Serverless Flex** | $2.99/hr | $2.99/hr | **$2,152.80** | Flex worker tier; not a reserved card | [Official source](https://www.runpod.io/pricing), Dec. 6, 2026 |
| **Paperspace** | $3.18/hr | $3.18/hr | **$2,289.60** | Machine compute; default SSD billed separately | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), Oct. 18, 2026 |
| **Baseten** | $0.06667/min | $4.0002/hr | **$2,880.14** | Managed deployment; native price per minute | [Official source](https://www.baseten.co/pricing/), Oct. 18, 2026 |
| **CoreWeave Inference** | $4.24/GPU-hour | $4.24/hr | **$3,052.80** | Inference-platform customers only; not a one-GPU VM quote | [Official source](https://www.coreweave.com/pricing), Dec. 6, 2026 |
| **Replicate** | $0.001400/sec | $5.04/hr | **$3,628.80** | Private deployment; online time includes setup and idle | [Official source](https://replicate.com/pricing), Oct. 18, 2026 |

**Separate component:** [Northflank's October 18 price](https://northflank.com/pricing) was **$1.76/GPU-hour** for the selected 80 GB component, or **$1,267.20** for 720 component hours before the rest of the service. This is not a full deployment quote.

These are 18 dated product rows, plus the separate Lambda input and two component rates. They extend our [GPU pricing dataset](https://hostfleet.net/gpu-pricing/) with exact rates and individual check dates. For an hourly input, multiply by 720; for a per-second or per-minute rate, multiply by 3,600 or 60 first. Round the total, not the input. The scenarios exclude tax, discounts, credits, separately billed resources and billing-unit rounding. A worker-hour, replica-hour and VM-hour are not promises of equal throughput or the same billable lifecycle.

### Which price applies to your deployment?

- **Verda (January 1, 2027):** The [public rate card](https://verda.com/pricing) and [instance-types API](https://api.verda.com/v1/instance-types) agree at **$1.406/hour** for the 40 GB `1A100.40S.22V` and **$1.905/hour** for the 80 GB `1A100.22V`. Both shapes list 22 CPUs and 120 GB RAM; storage is separate. Compared with the December 26 observations of $1.509 and $2.067/hour, the same 720 billable hours would cost **$74.16 less** on the 40 GB VM and **$116.64 less** on the 80 GB VM. The 80 GB option still costs **$359.28 more** over those 720 hours. Check whether your target context and concurrency require the extra VRAM before paying that premium. All four location fields match the headline rate for each shape in this API capture; that does not confirm capacity, an authenticated quote, an effective date, or an invoice.
- **Hyperstack and Massed Compute:** [Hyperstack's $1.40/hour row](https://www.hyperstack.cloud/gpu-pricing) is for its base PCIe A100; the [flavor reference](https://docs.hyperstack.cloud/docs/hardware/flavors/) lists `n3-A100x1` in CANADA-1. [Massed's $1.39/hour base VM](https://vm.massedcompute.com/pricing) is not its separately listed **$1.42/hour** one-GPU SXM4 or DGX variant. These December 6 prices buy different configurations; a small rate difference does not settle the deployment choice.
- **CoreWeave:** Its [December 6 price card](https://www.coreweave.com/pricing) restricts the **$4.24/GPU-hour** figure to inference-platform customers. At that input one GPU for 720 billable hours is **$3,052.80**. If the on-demand offer you can purchase is the **eight-GPU instance at $33.92/hour**, the same allocation window is **$24,422.40**. Dividing the instance cost by eight does not make one-eighth of the instance orderable.
- **RunPod and Modal:** [RunPod](https://www.runpod.io/pricing) still lists **$2.09/hour** for the Secure PCIe Pod and **$2.99/hour** for the A100 Flex tier on December 6. A Pod's allocated hours and a Flex worker's billable time are not the same. [Modal's rate card](https://modal.com/pricing) lists the GPU rates above separately from CPU and memory. Use the [RunPod guide](https://hostfleet.net/runpod-pricing-guide-2026/), [Modal guide](https://hostfleet.net/modal-pricing-guide-2026/) and [serverless GPU matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) to model lifecycle and resource charges rather than assuming every paid second does useful work.

## Vultr: use the API for the rate, not to infer the monthly cap

The [December 6 public plans API](https://api.vultr.com/v2/plans?per_page=500) returned 140 unique plans, with no next page. Both Vultr's [pricing page](https://www.vultr.com/pricing/) and [Cloud GPU product page](https://www.vultr.com/products/cloud-gpu/) returned HTTP 403 to our requests, so these are **API catalog checks**, not confirmations from the marketing price card or account console.

| Example | Exact API plan | Hourly field | Monthly field | Location field |
|---|---|---:|---:|---|
| A100 80 GB | `vcg-a100-12c-120g-80vram` | $2.397/hr | $1,750.00 | EWR |
| L40S | `vcg-l40s-16c-180g-48vram` | $1.671/hr | $1,122.91 | None listed |
| A40 | `vcg-a40-24c-120g-48vram` | $1.712/hr | $1,250.00 | LAX, LHR |

A listed location is not live stock; an empty location list is not proof of global unavailability. The November 28 L40S capture listed ATL; on December 6 that field was empty. Vultr's A100 and A40 rows are typed `vdm` and L40S is typed `vcg`; the API does not explicitly map those codes to the billing article's cap categories for these plans.

The [billing article](https://docs.vultr.com/support/platform/billing/how-am-i-billed-for-my-servers), rechecked December 6, still displays “Updated 26 October 2026.” The GPU/VX1 body calls 730 hours a **model** and says it charges actual calendar-month hours, giving 744 for a 31-day month. The summary describes a **730-hour GPU cap** instead. The body also gives a **672-hour cap** for other server types including Bare Metal. The November 22 body described a cap; the November 28 and December 6 captures show the conflict. Wording drift does not establish a policy effective date, and neither the SKU prefix nor a close match to the monthly API field settles the category.

Our [GPU pricing table](https://hostfleet.net/gpu-pricing/) and [JSON download](https://hostfleet.net/gpu-pricing.json) still describe actual calendar-month hours without that qualification. **Do not treat that shorthand as confirmation for your plan.** Use the exact API rate in the calculation: the dataset's rounded $2.40 display rate would add $2.16 to a 720-hour estimate compared with $2.397/hour.

### What would distinguish the billing rules?

For one selected A100 allocated within a single 31-day invoice month, use the December 6 **$2.397/hour** API rate. Compute only: multiply allocated hours by the rate, or replace allocated hours with the smaller of those hours and the hypothesized cap. Here the 672-hour case is a sensitivity, **not an assertion that the A100 belongs in that class**.

| Allocated hours | Actual hours | 730-hour cap | 672-hour cap |
|---:|---:|---:|---:|
| 672 | $1,610.78 | $1,610.78 | $1,610.78 |
| 673 | $1,613.18 | $1,613.18 | $1,610.78 |
| 730 | $1,749.81 | $1,749.81 | $1,610.78 |
| 731 | $1,752.21 | $1,749.81 | $1,610.78 |
| 744 | $1,783.37 | $1,749.81 | $1,610.78 |

- **673 hours** is the first whole-hour check where a 672-hour cap differs from the other two hypotheses. At 672 hours all three match.
- **731 hours** is the first whole-hour check where the actual-hours and 730-hour hypotheses differ. At 730 hours those two still match.
- At **744 hours**, the actual-hours and 730-hour branches differ by **$33.56**. The A100's **$1,750.00** catalog field is $0.19 above the 730-hour product; that does not prove a rounding rule. Conversely, L40S's **$1,122.91** catalog value matches **672 × $1.671** after cent rounding, but that does not prove a 672-hour tariff.

These are conditional calculations, not invoice bounds. They assume one resource and no lifecycle or billing-reset complications, and exclude other line items. The same Vultr article documents a one-hour minimum and continued charging when an instance is stopped but not destroyed. A powered-off VM therefore is not evidence that allocation charges ended.

### Resolve the ambiguity before you launch

Ask for written terms or an existing resource-attributed ledger tied to the exact SKU, account and region. Ask which category applies, how the invoice month and resource resets are defined, whether the monthly field is a quote or display value, and how partial hours, retained resources and credits are handled. If you have suitable historical evidence, use the first divergent checkpoints above rather than an invoice where two formulas happen to agree. Do not provision a long-running instance just to find out.

For a new deployment, save the exact quote and resource IDs, budget all billable time and any separately retained storage, and confirm provider-side release after preserving the data you need. Use the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) with your own quote and cleanup assumptions, not as a spending cap.

## Sources and verification scope

**January 1, 2027:** Rechecked Verda’s exact A100 SKUs, USD on-demand offers and four location prices per SKU. The December 31 HostFleet audit showed the same two rates. Other providers’ prices and billing documentation retain their original check dates.

**December 6, 2026:** Direct public cards and flavor references linked above support the updated product rows. The [Vultr plans API](https://api.vultr.com/v2/plans?per_page=500) and [billing article](https://docs.vultr.com/support/platform/billing/how-am-i-billed-for-my-servers) support the catalog fields and wording comparisons. The December 5 HostFleet data audit informed the checkpoint examples; rates, catalog fields, billing text and dataset wording were independently fetched again on December 6. All dollar scenarios are arithmetic, not measured invoices.

**Retained evidence:** Table source dates are per row. The Lambda row retains its November 17 capture; non-refreshed comparison rows and component inputs retain their October 18 capture, not today's date. Earlier price and wording comparisons refer to saved observations, not documented tariff changes. No authenticated quote, account eligibility, capacity, paid deployment, second-exact release or settled invoice was verified.

*Need a self-managed Pod? This labeled affiliate link supports HostFleet at no extra cost to you: <a href="/go/runpod" rel="sponsored nofollow">RunPod signup (affiliate)</a>. Confirm the exact GPU, region, account quote and storage charges before purchase.*
