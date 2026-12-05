---
title: "H100 rental price per hour: compare GPU rates and whole-instance costs"
description: "Compare 19 dated H100 prices. See what Hyperstack, Verda, Modal and CoreWeave charge, and why per-GPU rates can understate a whole-instance bill."
pubDate: "2026-07-29"
updatedDate: "2026-12-05"
category: "ai-hosting"
author: "Alex Harmon"
draft: false
---

*Affiliate disclosure: HostFleet may earn a commission through the labeled signup links at the end. See our [methodology and affiliate policy](https://hostfleet.net/about/).*

**Source-backed guide, not a benchmark.** Five of the 19 H100 price inputs below were checked against public vendor sources on **December 5, 2026**. The others retain their original check dates. The estimates use list prices, not account quotes or settled invoices. We did not rent a GPU, verify available capacity, or measure performance.

> **December 5 checks:** Hyperstack, Novita, Modal, Verda, and CoreWeave. The full-dataset baseline remains September 24, 2026.

# H100 rental price per hour: price the allocation, not just the GPU

The December 5 sources show **$2.70/hour for Hyperstack’s one-GPU H100 PCIe VM**, **$5.563/hour for Verda’s selected H100 SXM5 VM**, and **$8.07 per GPU-hour for eligible CoreWeave Inference customers**. CoreWeave also lists a separate eight-GPU HGX H100 on-demand instance at **$64.56 per instance-hour**. Dividing $64.56 by eight gives $8.07, but it does not turn the eight-GPU instance into a one-GPU rental.

That difference matters even if your software uses only one GPU. If you order the eight-GPU instance, budget for all eight. If you only need one GPU, check that the vendor offers a one-GPU product your account can actually order before comparing prices.

## 19 dated H100 price inputs

This shortlist starts with HostFleet’s [GPU pricing table](https://hostfleet.net/gpu-pricing/) and its public dataset. December 5 captures match the dataset for Hyperstack, Novita, Modal and CoreWeave. Verda’s live page and API are newer than the dataset’s December 3 exact rate of $5.508/hour; this guide uses $5.563/hour for the selected SKU. Older rows are shortlist evidence, not current offers.

**The 720-hour column assumes 30 days of continuous billing for the stated allocation.** It is not a monthly tariff. Bundled resources stay included; separately priced storage, CPU, RAM, network, tax, support and extra replicas are excluded. Rows are grouped loosely by rate, not ranked by equivalent performance or all-in cost.

| Product | What the rate buys | Native list rate | 720-hour estimate | Source / checked |
|---|---|---:|---:|---|
| **Koyeb** | Serverless instance; 15 vCPU / 180 GB RAM / 320 GB disk | **$2.50/hr** | **$1,800.00** | [Official source](https://www.koyeb.com/pricing), 2026-10-15 |
| **Hyperstack** | 1× PCIe VM in CANADA-1; 28 CPU / 180 GB RAM | **$2.70/hr** | **$1,944.00** | [Official source](https://www.hyperstack.cloud/gpu-pricing), 2026-12-05 |
| **Northflank** | GPU component; one-GPU orderability unresolved; eight-GPU listing observed | **$2.74/GPU-hr** | **$1,972.80 for 1; $15,782.40 for 8, GPU-only** | [Official source](https://northflank.com/pricing), 2026-11-09 |
| **RunPod Secure Cloud** | H100 PCIe Pod; not the Serverless tier | **$2.89/hr** | **$2,080.80** | [Official source](https://www.runpod.io/pricing), 2026-11-16 |
| **Massed Compute** | Base H100 VM; 20 vCPU / 128 GB RAM; not another H100 variant | **$3.10/hr** | **$2,232.00** | [Official source](https://vm.massedcompute.com/pricing), 2026-11-27 |
| **Thunder Compute** | H100 SXM; 4 vCPU / 32 GB RAM / first 100 GB disk | **$3.20/hr** | **$2,304.00** | [Official source](https://www.thundercompute.com/pricing), 2026-10-15 |
| **Novita AI** | 1× H100 SXM; 22 vCPU / 150 GB RAM / 60 GB container quota | **$3.39/GPU-hr** | **$2,440.80** | [Official source](https://api-server.novita.ai/api/v1/market/products), 2026-12-05 |
| **Jarvis Labs** | H100 SXM; 16 vCPU / 200 GB RAM | **$3.49/hr** | **$2,512.80** | [Official source](https://jarvislabs.ai/pricing), 2026-10-15 |
| **Lambda Cloud** | One-GPU H100 PCIe; 26 vCPU / 225 GiB RAM / 1 TiB SSD | **$3.79/GPU-hr** | **$2,728.80** | [Official source](https://lambda.ai/instances), 2026-11-16; effective 00:00 UTC |
| **Modal** | H100 SXM5 container GPU; CPU and memory extra | **$0.001192/sec (≈ $4.29/hr)** | **$3,089.66** | [Official source](https://modal.com/pricing), 2026-12-05 |
| **DigitalOcean GPU Droplet** | HGX H100; 20 vCPU / 240 GiB RAM; bundled boot/scratch/transfer | **$4.41/hr** | **$3,175.20** | [Official source](https://www.digitalocean.com/pricing/gpu-droplets), 2026-10-15 |
| **Fal** | H100 custom deployment; on-demand list, not negotiated floor | **$4.50/hr** | **$3,240.00** | [Official source](https://fal.ai/pricing), 2026-10-15 |
| **Nebius** | H100 SXM/NVLink; prescribed 16 vCPU / 200 GB RAM | **$4.50/hr** | **$3,240.00** | [Official source](https://nebius.com/prices), 2026-10-15 |
| **Replicate** | Private H100 model deployment; billed online-instance time | **$0.001525/sec (≈ $5.49/hr)** | **$3,952.80** | [Official source](https://replicate.com/pricing), 2026-10-15 |
| **Verda** | 1× H100 SXM5; 30 CPU / 120 GB RAM; storage extra | **$5.563/hr** | **$4,005.36** | [Official source](https://verda.com/pricing), 2026-12-05 |
| **RunPod Serverless** | H100 PRO Flex worker tier; not an exact-card reservation | **$5.89/hr** | **$4,240.80** | [Official source](https://www.runpod.io/pricing), 2026-11-16 |
| **Paperspace Machines** | H100 SXM5 compute; default disk billed separately; approval may apply | **$5.95/hr** | **$4,284.00** | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), 2026-10-15 |
| **Baseten** | Managed H100 deployment; published 80 GiB VRAM label | **$0.10833/min (≈ $6.50/hr)** | **$4,679.86** | [Official source](https://www.baseten.co/pricing/), 2026-10-15 |
| **CoreWeave Inference** | Eligible single-GPU Inference tariff; not the HGX instance rate | **$8.07/GPU-hr** | **$5,810.40** | [Official source](https://www.coreweave.com/pricing), 2026-12-05 |

Northflank’s 720-hour figures are conditional GPU-only scenarios. The retained November 9 capture listed eight GPUs; it did not resolve whether one GPU was orderable. Neither scenario includes CPU or RAM. Baseten’s 720-hour estimate uses the native $0.10833/minute, not the rounded hourly display.

## CoreWeave: $8.07 per GPU-hour is not an eight-GPU VM quote

The [December 5 CoreWeave rate card](https://www.coreweave.com/pricing) lists the NVIDIA HGX H100 instance with **eight GPUs** and **$64.56/hour on demand**. Its desktop “Inference Single GPU Price” column and footnote document a distinct **$8.07/hour per GPU** tariff exclusively for inference-platform customers. The mobile label says “CPU”; the matching desktop column and eligibility footnote identify the number as GPU pricing.

| CoreWeave product, rates checked December 5 | What is priced | 100 billable hours | 720 billable hours |
|---|---|---:|---:|
| Single-GPU Inference tariff | One GPU at $8.07/hour, for eligible inference-platform customers | $807.00 | $5,810.40 |
| On-demand HGX H100 instance | Eight GPUs together at $64.56/instance-hour | $6,456.00 | $46,483.20 |

Both estimates assume one stated allocation remains billable for the full duration, excluding non-compute charges and contract adjustments. At 100 hours the difference is **$5,649**. That is a difference between two purchase units, not an eightfold price increase on equivalent products, and it does not establish that either product is orderable on your account.

## Check the exact SKU and billing unit before copying a rate

- **Hyperstack:** The [December 5 on-demand card](https://www.hyperstack.cloud/gpu-pricing) and [flavor catalog](https://docs.hyperstack.cloud/docs/hardware/flavors/) match the one-GPU PCIe flavor **n3-H100x1** in CANADA-1: 28 CPU, 180 GB RAM, 100 GB root disk and 750 GB ephemeral storage listed. Use the $2.70/hour on-demand listing, not a separate promotional number. For the selected flavor, 720 billed hours model **$1,944.00**, up **$144.00** versus the October 15 $2.50/hour input. The public flavor listing does not establish live stock or retained-disk charges.
- **Verda:** The [December 5 price table](https://verda.com/pricing) matches the [instance-types API](https://api.verda.com/v1/instance-types) at **$5.563/hour** for **1H100.80S.30V** (30 CPU and 120 GB RAM). The top-level price and the listed FIN-01, FIN-02, FIN-03 and us-southwest-1 location fields all match in this capture; storage is separate. At 720 hours, that’s **$4,005.36**, up **$194.40** from the November 27 $5.293/hour observation. Confirm the location and price in your account; a listed location does not establish available capacity.
- **Novita:** The [December 5 product feed](https://api-server.novita.ai/api/v1/market/products) lists **H100-80GB.22c150g** with 22 vCPU, 150 GB RAM and a 60 GB container quota. The raw price remains 339000; the December 3 first-party implementation check established the legacy product-field conversion of 100,000 units per dollar, giving **$3.39/GPU-hour**. The earlier guide listed a 16-vCPU/128-GB SKU. Recheck the product ID; the same hourly price does not mean the same bundle. This is not a conversion rule for other API fields.
- **Modal:** The [December 5 rate card](https://modal.com/pricing) lists H100 SXM5 at **$0.001192/GPU-second**. Multiply the native rate by the aggregate billed seconds, not the rounded $4.29 hourly display. For one standard container at 2 physical CPU cores and 8 GiB for 720 billable hours, using the listed $0.0000131/core-second and $0.00000222/GiB-second yields **$3,203.61**: $3,089.66 GPU-only plus $113.94 in CPU and memory before rounding the combined result. This assumes steady billed usage at the stated amounts and excludes disk, egress, credits and additional containers. See the [Modal pricing guide](https://hostfleet.net/modal-pricing-guide-2026/) for why actual billed resources can differ from a static request.

## Build the budget from the full allocation

1. **Record the product and quantity.** Capture the SKU, GPU variant and count, host CPU/RAM, disk class and location. “H100” alone does not distinguish an HGX instance, a one-GPU VM or a worker tier.
2. **Get the account-visible quote.** Check currency, native billing unit, eligibility and whether the rate applies to the whole instance or one GPU.
3. **Model the full billed lifetime.** Include startup, model load, retries and idle time where billable. A 30-day warm endpoint and a bursty job can have the same hourly equivalent and very different invoices. Use the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) to model both.
4. **Identify retained resources and how to verify teardown.** Price disks, snapshots and other separately retained resources, and reconcile billing after confirming the resource is in the documented terminal state.

The two RunPod rows still use the November 16 card and represent different lifetimes: a Secure Cloud Pod versus an H100 PRO Flex worker tier, not two ways to reserve the same exact card. See the [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/) and the [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) before comparing their costs. If you're choosing the GPU rather than the provider, start with the [VRAM guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) or the [A100 rental guide](https://hostfleet.net/a100-rental-price-per-hour-2026/). None of these price figures proves which GPU is faster for your workload.

## Source notes

- **December 5, 2026:** Pricing and exact-scope checks for the five refreshed rows and the separate CoreWeave eight-GPU instance. The Novita legacy price conversion relies on the December 3 implementation check; the product and raw value were checked again December 5.
- **Retained dates:** November 27 for Massed Compute; November 16 for Lambda and both RunPod inputs; November 9 for Northflank; October 15 for the other nine. Only the five listed December 5 rows were rechecked here. No historical lifecycle or capacity claim has been refreshed.

*Considering self-managed capacity after checking a fresh quote? [RunPod signup (affiliate)](https://hostfleet.net/go/runpod) and [DigitalOcean GPU signup (affiliate)](https://hostfleet.net/go/digitalocean-gpu) support HostFleet. They are alternatives to evaluate, not evidence of equivalent hardware, live capacity or the lowest price.*
