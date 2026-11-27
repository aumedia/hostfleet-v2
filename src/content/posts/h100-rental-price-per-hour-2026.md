---
title: "H100 rental price per hour: Massed and Verda quote checks"
description: "Compare 19 dated H100 price inputs, Massed Compute’s higher plain-H100 rate and Verda’s refreshed page/API prices, with explicit cost assumptions."
pubDate: "2026-07-29"
updatedDate: "2026-11-27"
category: "ai-hosting"
author: "Alex Harmon"
draft: false
---

*Affiliate disclosure: HostFleet may earn a commission through the labeled signup links at the end. Source citations stay direct. See our [methodology and affiliate policy](https://hostfleet.net/about/).*

**Source-backed guide, not a benchmark.** Massed Compute's selected H100 VM and Verda's selected H100 offer were checked against live official sources on **November 27, 2026**. The other 17 table inputs retain their explicitly labeled older checks. Cost calculations are estimates; no GPU was launched, account quote inspected, stock confirmed, throughput measured or invoice reconciled.

> **Verified November 27:** Massed plain H100 80GB; Verda H100 SXM5 pricing-page offer and exact instance-type API record.<br>
> **Retained price checks:** Lambda and both RunPod inputs November 16; Northflank and Novita November 9; 12 others October 15, 2026.<br>
> **Full-dataset baseline:** September 24, 2026; this scoped refresh does not redate every provider.<br>
> **Units:** public USD; 720 billable hours means a modeled 30-day allocation, not a monthly-price contract.

# H100 rental price per hour: current offers versus older shortlist inputs

The two newly checked headline inputs are **$3.10/hour for Massed Compute's plain H100 80GB VM** and **$5.293/hour for Verda's selected H100 SXM5 top-level on-demand offer**. At 720 continuously billable hours, those compute estimates are **$2,232.00** and **$3,810.96** respectively, before separately billed resources and tax.

Those are not the same product, and Verda's top-level price is not a universal regional quote. Its current API returns the same **$5.293/hour for FIN-01, FIN-02 and FIN-03** on the selected instance type. The top-level and location fields now agree; that was not true in the November 26 capture. Save the account-visible location quote before purchasing rather than assuming either field guarantees your invoice.

Sources for these November 27 inputs: [Massed Compute pricing](https://vm.massedcompute.com/pricing), [Verda pricing](https://verda.com/pricing), and [Verda instance types](https://api.verda.com/v1/instance-types).

The practical change is substantial if you copied an old budget. Massed's selected rate is **13.55% above its November 25 observation of $2.73/hour**. At 100 billable hours, that adds **$37**. Verda's top-level rate is **0.99% above this guide's November 16 input of $5.241/hour**. Its location fields now match the headline rate. Differences between public captures do not prove an effective tariff-change instant or an increase for every existing customer.

## 19 dated H100 price inputs

This table extends the live guide's `gpu-pricing.json`-based comparison. Only the two November 27 rows have been newly verified in this revision. The [live GPU pricing table](https://hostfleet.net/gpu-pricing/) provides the wider dataset; a dataset-wide date and a provider-specific check are different claims.

**Every total assumes the named allocation stays billable for 720 hours.** Bundled resources remain included. Separately priced storage, CPU/RAM, network, tax, support and extra replicas are excluded. Historical rows are shortlist evidence, not current offers or a cheapest-provider ranking.

| Product | What the rate buys | Native list rate | 720-hour estimate | Source / checked |
|---|---|---:|---:|---|
| **Hyperstack** | PCIe VM; 28 CPU / 180 GB RAM; local storage | **$2.50/hr** | **$1,800.00** | [Official source](https://www.hyperstack.cloud/gpu-pricing), 2026-10-15 |
| **Koyeb** | Serverless instance; 15 vCPU / 180 GB RAM / 320 GB disk | **$2.50/hr** | **$1,800.00** | [Official source](https://www.koyeb.com/pricing), 2026-10-15 |
| **Massed Compute** | Base H100 VM; 20 vCPU / 128 GB RAM; not another H100 variant | **$3.10/hr** | **$2,232.00** | [Official source](https://vm.massedcompute.com/pricing), 2026-11-27 |
| **Northflank** | GPU component; one-GPU orderability unresolved; eight-GPU listing observed | **$2.74/GPU-hr** | **$1,972.80 for 1; $15,782.40 for 8, GPU-only** | [Official source](https://northflank.com/pricing), 2026-11-09 |
| **RunPod Secure Cloud** | H100 PCIe Pod; not the Serverless tier | **$2.89/hr** | **$2,080.80** | [Official source](https://www.runpod.io/pricing), 2026-11-16 |
| **Thunder Compute** | H100 SXM; 4 vCPU / 32 GB RAM / first 100 GB disk | **$3.20/hr** | **$2,304.00** | [Official source](https://www.thundercompute.com/pricing), 2026-10-15 |
| **Novita AI** | H100 SXM; 16 vCPU / 128 GB RAM / 60 GB container quota | **$3.39/hr** | **$2,440.80** | [Official source](https://api-server.novita.ai/api/v1/market/products), 2026-11-09 |
| **Jarvis Labs** | H100 SXM; 16 vCPU / 200 GB RAM | **$3.49/hr** | **$2,512.80** | [Official source](https://jarvislabs.ai/pricing), 2026-10-15 |
| **Lambda Cloud** | One-GPU H100 PCIe; 26 vCPU / 225 GiB RAM / 1 TiB SSD | **$3.79/GPU-hr** | **$2,728.80** | [Official source](https://lambda.ai/instances), 2026-11-16; effective 00:00 UTC |
| **Modal** | H100 serverless container GPU; CPU and memory extra | **$0.001097/sec (≈ $3.95/hr)** | **$2,843.42** | [Official source](https://modal.com/pricing), 2026-10-15 |
| **DigitalOcean GPU Droplet** | HGX H100; 20 vCPU / 240 GiB RAM; bundled boot/scratch/transfer | **$4.41/hr** | **$3,175.20** | [Official source](https://www.digitalocean.com/pricing/gpu-droplets), 2026-10-15 |
| **Fal** | H100 custom deployment; on-demand list, not negotiated floor | **$4.50/hr** | **$3,240.00** | [Official source](https://fal.ai/pricing), 2026-10-15 |
| **Nebius** | H100 SXM/NVLink; prescribed 16 vCPU / 200 GB RAM | **$4.50/hr** | **$3,240.00** | [Official source](https://nebius.com/prices), 2026-10-15 |
| **Verda** | H100 SXM5; selected 30 CPU / 120 GB RAM; top-level rate, storage extra | **$5.293/hr** | **$3,810.96** | [Official source](https://verda.com/pricing), 2026-11-27 |
| **RunPod Serverless** | H100 PRO Flex worker tier; not an exact-card reservation | **$5.89/hr** | **$4,240.80** | [Official source](https://www.runpod.io/pricing), 2026-11-16 |
| **Replicate** | Private H100 model deployment; billed online-instance time | **$0.001525/sec (≈ $5.49/hr)** | **$3,952.80** | [Official source](https://replicate.com/pricing), 2026-10-15 |
| **Paperspace Machines** | H100 SXM5 compute; default disk billed separately; approval may apply | **$5.95/hr** | **$4,284.00** | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), 2026-10-15 |
| **CoreWeave Inference** | Inference-platform rate; not a self-serve one-GPU VM quote | **$6.16/hr** | **$4,435.20** | [Official source](https://www.coreweave.com/pricing), 2026-10-15 |
| **Baseten** | Managed H100 deployment; published 80 GiB VRAM label | **$0.10833/min (≈ $6.50/hr)** | **$4,679.86** | [Official source](https://www.baseten.co/pricing/), 2026-10-15 |

The historical Hyperstack and Koyeb observations are the lowest selected inputs here, not a verified current market floor. One is a PCIe VM; the other is an application instance. Order in the table is not a recommendation or equal-performance ranking.

Northflank's totals are GPU-only: the retained November 9 source listed eight GPUs, while single-GPU orderability was unresolved. Neither universal eight-GPU minimums nor one-GPU availability are established. Modal adds CPU and memory; Paperspace separately prices disk; CoreWeave's row is an inference-platform rate rather than a self-serve VM quote.

Native units matter. Per-second prices are multiplied by 3,600, per-minute prices by 60, then by 720 for the full-duration scenario. Baseten's retained **$0.10833/minute** produces **$4,679.86**, not the result from rounding the hourly equivalent first. The October 15 citation in its row is historical evidence, not a new extraction.

## Massed Compute: match the plain H100, not the family banner

The [November 27 catalog](https://vm.massedcompute.com/pricing) lists the selected **H100 (80GB), quantity one**, at **$3.10/hour**, with **20 vCPU, 128 GB RAM and a storage field of 1250**. The captured catalog does not label that storage field's unit. We therefore do not turn it into a GB/TB promise or infer storage billing and retention terms from the number.

Two adjacent November 27 offers must not be substituted:

- **H100 SXM5 (80GB), quantity one:** $3.43/hour, 14 vCPU, 122 GB RAM, storage field 350.
- **H100 NVL, quantity one:** $3.28/hour, 18 vCPU, 128 GB RAM, storage field 750.

The separate NVLink-labeled H100 NVL (94GB) multi-GPU listing is different again. A family banner and a per-GPU arithmetic equivalent are not evidence of a one-GPU launchable offer. The selected plain row's title alone does not establish PCIe versus SXM topology.

### What the new plain-H100 input does to a budget

The November 25 saved audit observed **$2.73/hour** for the same selected plain H100 shape. This guide's previous October 15 table also used $2.73. The official source is the same [Massed catalog](https://vm.massedcompute.com/pricing); historical observations remain in HostFleet's evidence ledger.

| Billable allocation | Prior $2.73/hour observation | November 27 $3.10/hour input | Difference |
|---|---:|---:|---:|
| 10 aggregate minutes | $0.4550 | $0.5167 | About $0.0617 |
| 100 hours | $273.00 | $310.00 | $37.00 |
| 720 hours | $1,965.60 | $2,232.00 | $266.40 |

**Assumptions:** one selected GPU allocation, exact catalog rates, no minimum-increment or ancillary charges modeled. The ten-minute row is rate arithmetic, not a claim that a ten-minute job has only ten minutes of billable exposure. Loading, retries, retained resources and teardown can change the result. The captures show a price difference, not a provider-announced effective instant or a customer's actual increase.

A small-test budget needs the same discipline. Assume ten useful minutes plus **two additional billable minutes** and add an arbitrary **$0.10 ancillary allowance**:

```text
12 / 60 × $3.10 + $0.10 = $0.72
```

At the prior November 25 rate, that scenario was $0.646. Neither amount is a spending cap: the two minutes and ten-cent reserve are chosen assumptions, not measured bounds. If the intended gross ceiling is $0.60, this scenario already fails it before any unmodeled charges. Change the workload or obtain a defensible full-exposure budget before running; do not hide the increase behind signup credit.

## Verda: top-level price and location price are separate fields

The [November 27 pricing page](https://verda.com/pricing) contains a **USD/hour on-demand H100 SXM5 80GB offer at $5.293** in its structured data. The [public API](https://api.verda.com/v1/instance-types) agrees in the top-level `price_per_hour` field for **`1H100.80S.30V`**: one H100 SXM5 80GB, **30 CPU and 120 GB RAM**, with dynamic storage. This is page-structured-data plus API verification, not a rendered authenticated console observation.

The same exact record returns:

| Field or quote scope, checked November 27 | USD/hour | 720-hour compute estimate |
|---|---:|---:|
| Top-level `price_per_hour` | $5.293 | $3,810.96 |
| `location_prices`, FIN-01 | $5.293 | $3,810.96 |
| `location_prices`, FIN-02 | $5.293 | $3,810.96 |
| `location_prices`, FIN-03 | $5.293 | $3,810.96 |

**Assumptions:** the quoted field applies unchanged for the full 720 billable hours; storage, taxes and account adjustments excluded. Location entries do not prove stock, quota, account eligibility or which field controls a launch. Resolve that in the actual quote rather than treating matching public fields as a guaranteed invoice or available-capacity promise.

Against this guide's November 16 **top-level observation of $5.241/hour**, the November 27 rate adds **$5.20 per 100 hours** or **$37.44 per 720 hours**, a **0.99%** increase. Against the **November 19 source-verified $5.399/hour** observation, it is **$10.60 less per 100 hours**, or **1.96% lower**. The November 25 dataset snapshot carried that November 19 Verda value forward; it was not a fresh Verda source check.

For historical context, the saved **November 26** official page and API capture showed **$5.619/hour top-level**, versus **$5.241/hour in FIN-01/02/03 location fields**. The November 26 top-level rate was **$22 more per 100 hours (4.07% higher)** than the November 19 $5.399 observation—not a one-day increase from November 25. Today's top-level $5.293 is **$32.60 less per 100 hours (5.80% lower)** than November 26. These are dated source observations, not a vendor-announced effective schedule or evidence of settled customer charges.

Calculate from $5.293, not a rounded $5.29 headline: rounding first understates a 720-hour scenario by $2.16. Do not use the API's distinct spot or serverless fields for an on-demand VM budget. The selected CPU/RAM shape must travel with its product ID and location.

## What the older rates can and cannot tell you

The retained November 16 [Lambda source](https://lambda.ai/instances) listed the one-GPU H100 PCIe at **$3.79/GPU-hour**, with a tariff effective November 16 at 00:00 UTC. That effective instant is in the past, but this draft did not recapture Lambda's current tariff. The table is not proof of a November 27 quote.

Similarly, the retained November 16 [RunPod rate card](https://www.runpod.io/pricing) distinguished a **$2.89/hour Secure PCIe Pod** from a **$5.89/hour H100 PRO Flex worker tier**. They have different allocation lifetimes; Flex is not an exact-card reservation. Use the [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/) for the deployment model, then obtain a fresh rate and quote for a purchase.

The retained November 9 [Novita feed](https://api-server.novita.ai/api/v1/market/products) selected `H100-80GB.16c128g`: one H100 SXM with 16 vCPU, 128 GB RAM and a 60 GB container quota, at **$3.39/hour**. The saved same-day first-party-code audit verified the legacy conversion as `339000 / 100000`. That divisor is specific to the legacy product price field, not an account-balance or newer API schema contract. The current product, stock and price were not rechecked for this draft.

The other dates remain in the table. Do not buy on an October observation simply because a different vendor in the same article was checked today.

## Build the quote around the allocation, not just the GPU

For each candidate, retain five things together:

1. **Exact shape:** GPU variant and count, CPU, system RAM, disk class, topology and product ID. A one-GPU hourly equivalent can hide a multi-GPU order.
2. **Effective tariff:** currency, native billing unit, location, timestamp and account-specific quote. Match the appropriate Verda field explicitly.
3. **Total billable lifetime:** startup/loading, useful work, retries, idle allocation and release transitions. Useful request time alone is insufficient.
4. **Retained objects:** disks, volumes, snapshots and other independently priced resources. A compute rate does not establish their price or retention policy.
5. **Release evidence:** the exact resource ID, provider-documented release operation, final state and subsequent billing records. No teardown latency or metered cutoff was tested here.

For a 30-day warm endpoint, use 720 allocated hours only if it genuinely remains allocated all month. For a bursty endpoint, model aggregate billed worker time instead. The [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) separates these inputs; it cannot resolve an unknown quote or lifecycle on your behalf.

A nominally dearer managed platform may replace operational work, but this table does not quantify that value. Compare the [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/), [Modal guide](https://hostfleet.net/modal-pricing-guide-2026/) and [Replicate guide](https://hostfleet.net/replicate-pricing-guide-2026/) for different serving surfaces rather than ranking bare VMs and managed deployments as interchangeable products.

## Verdict: refresh the quote before extending the budget

Massed's newly verified plain-H100 input turns a 100-hour compute plan into **$310**, up **$37** from the prior observation. Verda's selected top-level input turns the same duration into **$529.30**, matching its current location-specific inputs. Neither is a settled all-in cost.

First check whether you need H100 at all: the [Llama 70B VRAM guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) explains memory sizing, and the [A100 rental guide](https://hostfleet.net/a100-rental-price-per-hour-2026/) provides another dated shortlist. No performance measurement here establishes that paying for H100 improves your workload.

Next, obtain one exact account-visible quote, model every billable phase, and test release and reconciliation within an authorized budget. The defensible purchase is a specific shape, location, price and lifecycle—not a copied hourly headline.

## Source notes and verification scope

- **November 27, 2026, newly captured:** [Massed pricing](https://vm.massedcompute.com/pricing), [Verda pricing](https://verda.com/pricing) and [Verda instance types](https://api.verda.com/v1/instance-types). Exact Massed variants and the selected Verda record were checked. Source bodies, hashes, calculations and curl link results accompany this draft.
- **Dated comparison history:** HostFleet's November 25 Massed official-source audit supplies $2.73/hour. Verda's $5.399/hour comes from its **November 19** pricing-page/API check; the November 25 snapshot carried it forward without reverification. The saved November 26 page/API captures supply the $5.619 top-level and $5.241 location observations. All are prior captures, not separately published vendor change announcements.
- **November 16 retained checks:** Lambda and RunPod sources linked above; the prior live guide also supplies Verda's then-observed $5.241 top-level input. No claim of current account pricing is made for the retained vendors.
- **November 9 retained checks:** Northflank and Novita, with direct official citations in the table. Novita conversion rests on that dated saved first-party implementation check, not a fresh rendered-marketplace observation.
- **October 15 retained checks:** the 12 remaining table rows keep their original direct citations and dates. They are historical comparison evidence, not freshly verified offers.
- **No lifecycle recertification:** no older stop, storage, refund or retention rule has been relabeled November 27. No paid deployment, live stock, throughput, startup timing, settled bill or shutdown bound was measured. Global dataset freshness remains unchanged.

*Considering self-managed capacity after checking a fresh quote? [RunPod signup (affiliate)](https://hostfleet.net/go/runpod) and [DigitalOcean GPU signup (affiliate)](https://hostfleet.net/go/digitalocean-gpu) are labeled affiliate links that support HostFleet. They are alternatives to evaluate, not evidence of equal hardware, live capacity or the lowest current price.*
