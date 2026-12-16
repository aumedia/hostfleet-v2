---
title: "What GPU do you need to run Llama 70B? VRAM and complete VM costs"
description: "Size Llama 70B for real context and concurrency. Compare conflicting B200 memory listings, calculate BF16 headroom, and separate GPU prices from VM costs."
pubDate: 2026-07-29
updatedDate: 2026-12-16
category: "ai-hosting"
author: Alex Harmon
draft: false
---

**Source-backed deployment guide; calculations are labeled.** The December 16 refresh uses a conflicting Baseten B200 specification to show why the exact GPU SKU and the memory your runtime can use matter more than the GPU name. The November 23 Nebius L40S estimates still distinguish host RAM from GPU VRAM. Nebius now documents its B300 at **270 GB**, so this guide uses that provider-specific specification instead of the older 288 GB label; it does not infer that every B300 offering has the same exposed memory. The memory model uses Meta's Llama architecture paper and Llama 3.3 model card plus inference-runtime documentation. The selected cloud-rate ladder began with a September 16 source check; Nebius's B300 price was updated from its October 1 effective-date notice, and Koyeb's H200/B200 list rates and public catalog-access flags were checked October 6. HostFleet did not benchmark tokens per second, latency, model quality, cloud capacity, account entitlement, or cold starts. Read the [HostFleet methodology and affiliate policy](https://hostfleet.net/about/) for how sourced and measured claims are separated.

**Selected GPU rates:** Massed Compute, Hyperstack, and Nebius RTX PRO 6000 last checked September 16; Nebius B300 effective October 1; Koyeb H200/B200 rechecked October 6, 2026<br>
**Baseten dedicated B200 rate and published VRAM conflict checked:** December 16, 2026; no hardware or billing test<br>
**Nebius L40S component rates, all 12 presets, and B300 memory specification checked:** November 23, 2026; source inspection, not deployment measurement<br>
**Full GPU dataset last verified:** September 24, 2026 (later targeted provider patches do not move this date)<br>
**Koyeb public catalog status observed:** October 6, 2026<br>
**Model and runtime sources checked:** August 28, 2026

# What GPU do you need to run Llama 70B? VRAM, context, and KV-cache guide

For **Llama 3.3 70B**, use a **48 GB GPU only as the entry point for a 4-bit, short-context, single-user test**. Use **80–96 GB** when the 4-bit deployment needs longer contexts or concurrency, or when you want to attempt 8-bit on one GPU. For BF16/FP16, **180 GB is the first credible single-GPU tier for modest contexts**, while a full 128K context or several active sequences can justify a **270 GB tier or multiple GPUs**.

The common shortcut—70 billion parameters times four bits equals about 35 GB—counts only raw weights. It does not count quantization metadata, CUDA graphs, runtime workspace, temporary tensors, or the key-value cache that grows with context and concurrent sequences.

This guide makes the missing cache term explicit. It is still a planning model, not a promise that a particular quantized artifact or inference engine will fit.

The September refresh also makes the 48 GB cost boundary less abstract. Massed Compute's public one-GPU L40S VM moved from **$0.88 to $0.97 per hour** on September 16, a **10.2% increase**. That does not change the memory recommendation, but it raises the 720-hour planning estimate from **$633.60 to $698.40** before any other cost. Capacity and lifecycle still matter more than a nine-cent rate change. A further access boundary matters for the 180 GB tier: Koyeb still lists a B200 rate, but its public catalog marked that GPU class restricted with no listed regions on October 6. That observation is not a failed deployment test; it means the listed price should not be treated as capacity you can order immediately.

## The buying answer

| Llama 70B deployment goal | Capacity to test first | Why |
|---|---:|---|
| 4-bit, one short sequence | **48 GB** | About 35 GB of raw weights leaves limited room for quantization overhead, runtime allocations, and cache |
| 4-bit, 32K context or several active short sequences | **80–96 GB** | A BF16 KV cache is about 10 GiB per full 32K sequence before runtime overhead |
| 8-bit, one short sequence | **80 GB lab floor; 96 GB safer** | Raw 8-bit weights are about 70 GB, so an 80 GB card has little operating headroom |
| BF16/FP16, short-to-moderate context | **180 GB** | Raw weights are about 130.4 GiB; the cache and runtime still need room |
| BF16/FP16 near 128K, or more concurrency | **270 GB or multiple GPUs** | One full BF16 128K KV cache is about 40 GiB before runtime allocations |

These are **capacity starting points**, not speed recommendations. A newer GPU can be faster than an older card with the same VRAM, and an engine may not support every quantization or accelerator equally well. Confirm software compatibility and measure the exact deployment before buying reserved capacity.

> **Before renting capacity (November 9, 2026):** This guide sizes the GPU; it is not a current quote, availability check, or billing promise. For an 80 GB H100 or a warm allocation, use the [current H100 rental guide](https://hostfleet.net/h100-rental-price-per-hour-2026/) to compare dated rates, included resources, and release boundaries. For a request-driven endpoint, use the [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) before assuming a completed request returns capacity to zero. Once the workload shape is known, put startup, useful work, warm/idle time, retries, and retained storage into the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/).

## Llama 70B memory has three main buckets

The planning equation is:

```text
required GPU memory ≈ model weights + KV cache + runtime headroom
```

### 1. Model weights

A deliberately simple lower-bound estimate is:

```text
raw weight memory in decimal GB ≈ parameters in billions × bits per weight ÷ 8
```

For the public 70B parameter label in Meta's Llama 3.3 model card:

| Weight format | Raw-weight estimate | What the number omits |
|---|---:|---|
| 4-bit | about **35 GB** | Quantization scales, metadata, runtime workspace, and KV cache |
| 8-bit | about **70 GB** | Runtime workspace and KV cache; some methods retain selected values at higher precision |
| BF16 / FP16 | about **140 GB** | Runtime workspace and KV cache |

The formula uses decimal GB and the rounded 70B label. It is not a file-size claim for a specific GGUF, AWQ, GPTQ, bitsandbytes, or other artifact. Hugging Face's bitsandbytes documentation says 8-bit quantization halves model memory usage, but the actual footprint must still be read from the loaded model.

### 2. KV cache

During autoregressive inference, the server retains key and value tensors for tokens already processed. That cache is why context length and concurrent sequences are memory decisions.

Meta's Llama 3 architecture paper lists the 70B design with **80 layers, model dimension 8,192, 64 attention heads, and 8 key/value heads**. The attention-head dimension is 8,192 ÷ 64 = 128. For a BF16 or FP16 cache at two bytes per value, the transparent estimate is:

```text
KV bytes per token per sequence =
  2 for key and value
  × 80 layers
  × 8 KV heads
  × 128 values per head
  × 2 bytes
  = 327,680 bytes
```

That is **0.3125 MiB per token per active sequence**. It produces the following cache-only estimates:

| Filled context per active sequence | BF16/FP16 KV cache, one sequence | Four full sequences |
|---:|---:|---:|
| 8,192 tokens | **2.5 GiB** | **10 GiB** |
| 32,768 tokens | **10 GiB** | **40 GiB** |
| 65,536 tokens | **20 GiB** | **80 GiB** |
| 131,072 tokens | **40 GiB** | **160 GiB** |

**Estimate assumptions:** the Llama 3 70B architecture in Meta's paper; every sequence filled to the stated length; keys and values stored at two bytes each; no prefix sharing; and no cache quantization. Real engines allocate cache in blocks, may reserve less than the theoretical maximum, and can reuse prefixes or evict blocks.

vLLM documents an FP8 KV-cache option that can reduce the cache footprint and allow more tokens in memory. That is an optimization to evaluate, not permission to divide every number blindly: vLLM recommends calibrated scales for maximum accuracy, and backend support matters. The conservative table above keeps the cache at BF16/FP16.

### 3. Runtime headroom

Weights plus theoretical cache still do not equal a deployable configuration. The engine needs memory for kernels, CUDA graphs, temporary tensors, communication buffers, and its own allocator. The exact requirement changes with engine version, maximum sequence count, batch policy, tensor parallelism, and quantization backend.

A 141 GB H200 is not a safe default for this BF16 workload. Even if the exact device exposed 141 GiB, the roughly 130.4 GiB raw-weight estimate plus one filled 32K BF16 cache would leave only about 0.6 GiB before runtime overhead. A shorter context or different cache format changes the calculation; it does not make the nominal GPU label a fit guarantee.

## Why context and concurrency change the recommendation

### 4-bit on 48 GB: keep the test narrow

A 48 GB A40, RTX A6000, L40, or L40S is still a sensible place to prove that a 4-bit artifact loads and answers short requests. But it is a poor basis for promising a 32K context or multi-user service.

The raw 4-bit estimate is about 35 GB. Add a theoretical 10 GiB BF16 cache for one filled 32K sequence and the deployment is already close to the card's advertised capacity before quantization overhead or runtime workspace. The units are not identical—weight arithmetic above uses decimal GB while GPU and cache reporting commonly use binary GiB—but that mismatch does not rescue a configuration with almost no margin.

Treat 48 GB as a **compatibility experiment**. If the intended product needs long documents, several active chats, or a generous maximum sequence count, start testing at 80 or 96 GB instead.

### 8-bit on 80 GB: a floor, not a comfortable target

An 80 GB A100 or H100 can attempt 8-bit Llama 70B because the raw weight estimate is about 70 GB. It does not follow that a long-context endpoint will fit.

At 32K, the theoretical BF16 cache is another 10 GiB for one full sequence. That consumes essentially all remaining nominal capacity before the engine's own allocations. A 96 GB RTX PRO 6000 creates more memory margin, although its actual throughput and software support must be tested rather than inferred from VRAM.

If 8-bit quality is a requirement rather than a habit, compare an 80 GB lab run with a 96 GB production candidate. If the engine still cannot hold the target sequence count, reduce context or concurrency, evaluate KV-cache quantization, or distribute the model.

### BF16 on 180 GB: credible, but not unlimited

A B200 in the 180 GB class is a plausible single-GPU starting point for BF16 Llama 70B. For the sizing calculation, convert the 140 decimal GB raw-weight estimate to about 130.4 GiB before adding the cache. One filled 128K sequence takes that subtotal to 170.4 GiB, before runtime overhead. Whether the remainder is usable depends on the exact hosted SKU and engine.

For a short or moderate context, 180 GB is a defensible first test. For 128K, multiple simultaneous sequences, or generous allocator headroom, a 270 GB B300 or a supported multi-GPU topology is the safer planning tier.

Multi-GPU changes the operational problem. Tensor parallelism adds topology, communication, placement, and failure-recovery constraints. Capacity may fit across two cards while latency or cost becomes unacceptable. Benchmark the exact topology rather than treating total VRAM as one pooled card.

## Baseten B200: the price agrees, the memory does not

**Sources checked December 16, 2026.** [Baseten's Dedicated Inference pricing page](https://www.baseten.co/pricing/) lists the B200 at **192 GiB VRAM**. Its [instance reference](https://docs.baseten.co/deployment/resources.md#instance-type-reference) lists the single-GPU `B200` at **180 GiB VRAM**, with 16 vCPUs and 224 GiB of **host** RAM. Both give **$0.16633 per minute** (about **$9.98/hour**) for dedicated inference, not training. Both memory listings say GiB, so converting one to decimal GB would not resolve the discrepancy.

The difference matters when a second request arrives. The table uses the guide's rounded 70B BF16 weight estimate (140 decimal GB ≈ 130.4 GiB), a BF16 KV cache, fully occupied sequences and no shared prefixes. It assumes the full stated memory is available and subtracts **no runtime overhead**. Negative headroom means the subtotal already exceeds that hypothetical limit.

| Concurrent context, including generated tokens | Weights + KV cache | Headroom if 180 GiB | Headroom if 192 GiB |
|---|---:|---:|---:|
| One filled 128K sequence | 170.4 GiB | 9.6 GiB | 21.6 GiB |
| One filled 128K + one filled 32K sequence | 180.4 GiB | −0.4 GiB | 11.6 GiB |
| Two filled 128K sequences | 210.4 GiB | −30.4 GiB | −18.4 GiB |

At 180 GiB, the mixed 128K + 32K workload fails this planning check. At 192 GiB, it merits a test, not a production commitment: the remaining 11.6 GiB still has to cover the engine, allocator and temporary buffers. If the workload only works at the higher listing, lower the context or concurrent sequence limit, evaluate a supported smaller weight or cache format, or choose a larger verified configuration.

**Check before deploying.** Use Baseten's [workspace instance-type listing](https://docs.baseten.co/deployment/resources.md#list-the-instance-types-available-to-your-workspace) to match the exact `B200` ID and one-device count. Compare the GPU's `gpu_memory_limit_mib` with 184,320 MiB (180 GiB) or 196,608 MiB (192 GiB). That is a workspace-advertised limit, not measured allocatable VRAM. If you have an authorized test budget, confirm device-visible memory and measure the exact engine under the intended load before committing. At the public tariff, **15 billed replica-minutes** would be about **$2.49 in compute** (15 × $0.16633), not a 15-minute wall-clock guarantee or a spend cap. The [Baseten pricing guide](https://hostfleet.net/baseten-pricing-guide-2026/) covers billed replica time and cleanup. No instance was rented for this check.

## Nebius L40S: more host RAM does not buy more GPU memory

**Rates, presets and memory specification checked November 23, 2026.** The [Nebius price overview](https://nebius.com/prices), [Compute pricing reference](https://docs.nebius.com/compute/resources/pricing) and [VM types](https://docs.nebius.com/compute/virtual-machines/types) distinguish the GPU component from the prescribed CPU and RAM. Both L40S platforms are listed in **eu-north1**; catalog presence is not proof of account access, quota or available capacity.

The minimum Intel shape explains the **$1.55/hour** Nebius L40S cell in [HostFleet's live GPU table](https://hostfleet.net/gpu-pricing/). The dataset stores that rounded headline alongside the native component calculation. It is not a $1.35 complete VM:

```text
Intel VM/hour = GPU count × $1.35 + vCPU count × $0.012 + RAM GiB × $0.0032
AMD VM/hour   = GPU count × $1.35 + vCPU count × $0.010 + RAM GiB × $0.0032

Minimum Intel: 1 × $1.35 + 8 × $0.012 + 32 × $0.0032 = $1.5484/hour
Minimum AMD:  1 × $1.35 + 16 × $0.010 + 96 × $0.0032 = $1.8172/hour
```

**All component prices above are public USD PAYG rates from the Compute reference, checked November 23.** They exclude taxes, volumes and other services. The overview's rounded “from” prices are $1.55 for Intel and $1.82 for AMD. The AMD floor costs more because its minimum prescribed shape is larger, despite its lower per-vCPU input. These are not Spot or preemptible prices.

### The complete prescribed L40S compute ladder

The table below is derived from the same November 23 official rate and preset captures. HostFleet's `gpu-pricing.json` contributes the minimum Intel reference cell; the additional preset rows are an extension from official documentation, not extra independently verified dataset cells. The full dataset date remains September 24, 2026.

| Platform | Exact preset | GPUs | vCPUs | Host RAM, GiB | Complete VM/hour, derived | 720-hour VM estimate |
|---|---|---:|---:|---:|---:|---:|
| Intel | `1gpu-8vcpu-32gb` | 1 | 8 | 32 | $1.5484 | $1,114.85 |
| Intel | `1gpu-16vcpu-64gb` | 1 | 16 | 64 | $1.7468 | $1,257.70 |
| Intel | `1gpu-24vcpu-96gb` | 1 | 24 | 96 | $1.9452 | $1,400.54 |
| Intel | `1gpu-32vcpu-128gb` | 1 | 32 | 128 | $2.1436 | $1,543.39 |
| Intel | `1gpu-40vcpu-160gb` | 1 | 40 | 160 | $2.3420 | $1,686.24 |
| AMD | `1gpu-16vcpu-96gb` | 1 | 16 | 96 | $1.8172 | $1,308.38 |
| AMD | `1gpu-32vcpu-192gb` | 1 | 32 | 192 | $2.2844 | $1,644.77 |
| AMD | `1gpu-48vcpu-288gb` | 1 | 48 | 288 | $2.7516 | $1,981.15 |
| AMD | `2gpu-64vcpu-384gb` | 2 | 64 | 384 | $4.5688 | $3,289.54 |
| AMD | `2gpu-96vcpu-576gb` | 2 | 96 | 576 | $5.5032 | $3,962.30 |
| AMD | `4gpu-128vcpu-768gb` | 4 | 128 | 768 | $9.1376 | $6,579.07 |
| AMD | `4gpu-192vcpu-1152gb` | 4 | 192 | 1,152 | $11.0064 | $7,924.61 |

**Estimate assumptions:** one complete VM remains billable for 720 hours; native component precision is preserved until the final cent; no discounts, taxes, volumes, networking or other services. This is a 30-day allocation scenario, not a monthly tariff, account quote or invoice ceiling. Multi-GPU rows are complete-VM totals, not per-GPU prices.

For the minimum Intel shape, the GPU component alone gives **$972.00** over 720 hours, while prescribed CPU and RAM add **$142.85**, producing **$1,114.85** before other services. Multiplying the rounded $1.55 headline instead gives **$1,116.00**, $1.15 more than the component estimate. That difference is arithmetic precision, not a demonstrated invoice-rounding policy.

### Choose host resources for loading; choose VRAM for serving

Nebius's VM specification lists **48 GB GDDR6 per L40S**. Moving from Intel `1gpu-8vcpu-32gb` to `1gpu-40vcpu-160gb` increases host RAM from 32 to 160 GiB and compute from **$1.5484 to $2.3420/hour**, but still supplies just **one 48 GB GPU**. At 720 hours that is an estimated **$571.39** extra, without increasing on-device weight or KV-cache capacity. These November 23 estimates come from the same sourced component rates above.

Host RAM can matter for artifact loading, preprocessing and an explicitly configured CPU-offload path. It is not automatically added to GPU memory. A 160 GiB host does not turn one L40S into an 80 GB GPU or establish that long-context Llama 70B will fit. Offload is a different serving configuration whose speed and latency need testing.

Similarly, a two- or four-L40S preset is not one 96 or 192 GB device. Nebius's table lists no InfiniBand interconnect for these L40S platforms, and its GPU-cluster-compatible preset list does not include them. That does not prove multi-GPU inference is impossible; it means a listed GPU count is not evidence of the topology or performance your tensor-parallel runtime needs.

Before renting, record the exact platform and preset, confirm project-visible capacity, check the artifact's load-time host-RAM needs, and test GPU memory at the intended context and sequence count. Then put the complete VM rate and separately quoted storage into the [GPU cloud cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/). No Nebius deployment, loading test, throughput measurement, cleanup timing or settled bill was measured for this refresh.

## Dated cloud price ladder for the capacity tiers

The table below uses selected public one-GPU options from [HostFleet's live GPU pricing table](https://hostfleet.net/gpu-pricing/). HostFleet's complete 21-provider ledger was fully checked on **September 24, 2026**. This selected ladder retains the September 16 checks for Massed Compute, Hyperstack, and Nebius RTX PRO 6000; Nebius's B300 row reflects its October 1 effective price, and Koyeb's H200/B200 list rates were rechecked on October 6. These are mixed-date public list-price observations, not a claim that every provider was rechecked today. They do not prove stock, quota, account eligibility, regional access, or performance.

| Capacity tier | Selected published option | Public rate and check date | 720-hour estimate | Important boundary |
|---|---|---:|---:|---|
| 48 GB | [Massed Compute L40S VM](https://vm.massedcompute.com/pricing) | **$0.97/hr**, Sept. 16 | **$698.40** | One GPU, 12 vCPU, and 72 GB RAM; the public table lists storage as 625 without a unit |
| 80 GB | [Hyperstack A100 80 GB](https://www.hyperstack.cloud/gpu-pricing) | **$1.35/hr**, Sept. 16 | **$972.00** | One-GPU VM includes fixed CPU, RAM, root disk, and ephemeral disk; public IP and shared storage are separate |
| 96 GB | [Nebius RTX PRO 6000](https://nebius.com/prices) | **$1.80/hr**, Sept. 16 | **$1,296.00** | One-GPU prescribed configuration includes 24 vCPU and 218 GB RAM |
| 141 GB | [Koyeb H200](https://www.koyeb.com/pricing) | **$3.00/hr**, Oct. 6 | **$2,160.00** | Serverless instance; scale-to-zero is public preview and regional availability is not guaranteed |
| 180 GB | [Koyeb B200](https://www.koyeb.com/pricing) | **$5.50/hr**, Oct. 6 | **$3,960.00** | List-price arithmetic only: public catalog says `RESTRICTED` and lists no regions; account access and stock untested |
| 270 GB | [Nebius B300](https://nebius.com/prices) | **$9.50/hr**, effective Oct. 1 | **$6,840.00** | One-GPU prescribed configuration includes 24 vCPU and 346 GB RAM; public price is not evidence of capacity |

**Estimate assumptions:** one GPU remains allocated for 720 hours in a 30-day month; public USD list rates; no discounts, taxes, additional storage, network, or separately billed resources beyond what each exact row includes. The monthly column is arithmetic, not a vendor quote.

The selected products are not interchangeable. Massed Compute, Hyperstack, and Nebius expose VM-like configurations. Koyeb's rows are per-second serverless GPU instances. The L40S is also not necessarily the cheapest 48 GB way to test a quantized model; it is the selected current example because its rate changed and its billing boundary is documented. Compare all current rows in the live table, then compare lifecycle behavior as well as the accelerator. The [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) separates those product models, while the [GPU cost calculator](https://hostfleet.net/gpu-cloud-cost-calculator-2026/) lets you change allocated hours.

### A listed GPU price is not a deployment slot

Koyeb's [public pricing page](https://www.koyeb.com/pricing), inspected October 6, has two layers of evidence: a visible hourly price card and a serialized GPU catalog entry with `status` and `regions` fields. For two one-GPU classes tracked in HostFleet's [GPU pricing table](https://hostfleet.net/gpu-pricing/), the price remains visible even though the public catalog does not present an available region:

| Koyeb class | Public list rate, Oct. 6 | Public catalog observation, Oct. 6 | Buyer interpretation |
|---|---:|---|---|
| L4 24 GB | **$0.70/hr** | `RESTRICTED`; `regions: []` | Do not plan a deployment around this rate until your account's selector exposes an orderable region |
| B200 180 GB | **$5.50/hr** | `RESTRICTED`; `regions: []` | The 180 GB cost row above is a conditional estimate, not evidence that a new service can be placed |

These are **source observations, not deployment measurements**. The public payload does not explain the restriction. It does not show whether a particular account can gain access, whether a region has live stock, or whether the status will persist. Koyeb's H200 class, also checked October 6, retained its **$3.00/hour** public list rate and appeared as `AVAILABLE` in the page catalog; that status still does not guarantee a successful allocation for your account. Confirm the exact GPU and region in the authenticated deployment selector before making an architecture or budget commitment. If the 180 GB card is not selectable, compare another orderable 180 GB option or test a supported multi-GPU topology rather than treating the cheapest public B200 number as a procurement plan.

Nebius is a separate price-change example: its [pricing overview](https://nebius.com/prices) and [Compute pricing reference](https://docs.nebius.com/compute/resources/pricing) placed the one-GPU B300 rate at **$9.50/hour effective October 1**, up from **$7.85/hour**. The 720-hour figure above therefore rises by **$1,188** (`($9.50 − $7.85) × 720`), before any additional charges. This is source-backed list-rate arithmetic, not a reserved-capacity quote or invoice result.

### What the Massed Compute price change means

Massed Compute's official page lists the one-GPU L40S VM at **$0.97/hour**, with 12 vCPU and 72 GB RAM, as checked September 16. HostFleet's prior tracked rate was **$0.88/hour**. The arithmetic change is:

```text
rate increase = ($0.97 - $0.88) / $0.88 = 10.2%
old 720-hour estimate = $0.88 × 720 = $633.60
new 720-hour estimate = $0.97 × 720 = $698.40
difference = $64.80
```

Those are utilization scenarios, not monthly plans or invoice predictions. They assume one VM remains active for every modeled hour and exclude tax or any unlisted add-on. Massed Compute says it has no bandwidth charges, but the public table's storage column shows `625` without a unit, so this guide does not silently label that number GB.

The operational trap is the release action. Massed Compute's [billing overview](https://vm-docs.massedcompute.com/docs/billing/overview), checked September 16, says it sums the hourly cost of active VMs, divides by 60, and debits the account every minute; micro-cent remainders carry into the next charge. Its [instance documentation](https://vm-docs.massedcompute.com/docs/running-instances/instance-elements) describes `Running`, `Initializing`, and a billing-failure `Stopped` state, while the trash action terminates the VM and deletes all associated data.

The checked public docs do not establish whether `Initializing` is included in the active-VM sum, the exact cutoff inside asynchronous termination, or partial-minute treatment. No instance was launched for this article. For planning, treat the VM as billable until termination is confirmed, preserve required data first, and do not interpret the documented billing-failure `Stopped` state as a customer-controlled pause button.

For the guide's eight-hours-of-work-plus-160-hours-unattended scenario:

```text
useful compute = $0.97 × 8 = $7.76
unattended compute = $0.97 × 160 = $155.20
one-week active total = $0.97 × 168 = $162.96
```

That is why a cleanup test matters more than the nine-cent hourly increase.

Koyeb's scale-to-zero documentation, checked August 28, explicitly includes GPU instances but labels the feature public preview. The default idle period is five minutes. A supported new request can wake a sleeping service, but HTTP/2 requests cannot do so, and no public GPU wake-time SLA is documented. At the H200 list rate rechecked October 6, a nominal five-minute idle tail is **$0.25**; at the B200 list rate it is about **$0.46**, conditional on being able to deploy that restricted class. Those are rate × 5/60 estimates and exclude active work and wake/model-load time.

If the chosen GPU will stay warm continuously, compare the 720-hour result with the [A100 rental price guide](https://hostfleet.net/a100-rental-price-per-hour-2026/) or [H100 rental price guide](https://hostfleet.net/h100-rental-price-per-hour-2026/), as applicable. If it can genuinely return to zero, compare total allocated seconds—including model loading and idle tails—not just inference time.

## The same weight arithmetic for other open-model sizes

The method generalizes, but architecture-specific KV cache does not. The raw-weight columns below use public parameter counts from the linked model cards and the same bits-per-weight formula. The suggested 4-bit tier is only a first capacity test for a short context and one active sequence.

| Example model | Published parameters | 4-bit raw weights | 8-bit raw weights | BF16/FP16 raw weights | First 4-bit capacity test |
|---|---:|---:|---:|---:|---:|
| [Qwen3 8B](https://huggingface.co/Qwen/Qwen3-8B) | 8.2B | about 4.1 GB | about 8.2 GB | about 16.4 GB | 16 GB |
| [Mistral Small 3.1](https://huggingface.co/mistralai/Mistral-Small-3.1-24B-Instruct-2503) | 24B | about 12 GB | about 24 GB | about 48 GB | 24 GB |
| [Qwen3 32B](https://huggingface.co/Qwen/Qwen3-32B) | 32.8B | about 16.4 GB | about 32.8 GB | about 65.6 GB | 24–32 GB |
| Llama 3.3 70B | 70B | about 35 GB | about 70 GB | about 140 GB | 48 GB |

Do not reuse Llama's 0.3125 MiB-per-token cache estimate for those models. KV-cache size depends on layer count, key/value head count, head dimension, cache dtype, and sequence count. Repeat the architecture math or use the inference engine's cache report.

## A deployment test that produces a real answer

The capacity table should narrow the first rental, not replace a test. Use this sequence before committing to a warm month:

1. **Choose the exact artifact.** Record model revision, quantization method, file size, and inference-engine version.
2. **Set the real limits.** Configure the intended maximum model length, maximum active sequences, batch policy, and cache dtype.
3. **Load at the smallest plausible tier.** Capture weight memory, cache capacity reported by the engine, and free memory after initialization.
4. **Fill the context.** Test short, typical, and maximum prompt-plus-output lengths rather than one tiny prompt.
5. **Add concurrency gradually.** Run one sequence, then the expected active count, while recording peak GPU memory, time to first token, completion latency, and out-of-memory events.
6. **Repeat after restarts.** A deployment that fits once but fails during cold load, graph capture, or a version change is not production capacity.
7. **Price allocated time.** Include startup, model loading, idle retention, failed runs, and storage—not only successful generation seconds.

For RunPod specifically, read [RunPod pricing: Pods vs Serverless](https://hostfleet.net/runpod-pricing-guide-2026/) before choosing between a Pod and a scale-to-zero worker. The cheaper-looking product can become the more expensive deployment if shutdown behavior does not match the traffic pattern.

## Verdict

The useful answer to “what GPU runs Llama 70B?” is a range tied to the serving configuration:

- **48 GB** is the 4-bit, short-context experiment tier.
- **80–96 GB** is the practical zone for longer-context 4-bit work or single-GPU 8-bit testing.
- **180 GB** is the first credible single-GPU BF16 tier for moderate contexts.
- **270 GB or multiple GPUs** is the safer plan for BF16 near 128K or meaningful concurrency.

The key correction is that weights are only the first line. For the Llama 3 70B architecture, one BF16 KV cache consumes about **2.5 GiB at 8K, 10 GiB at 32K, and 40 GiB at 128K per filled sequence**. Concurrency multiplies that cache requirement.

Choose the smallest tier that preserves headroom for the intended context and sequence count, then prove it with the exact artifact and runtime. That is less satisfying than a universal GPU name, but it is the difference between a model that loads and a service that stays up.

## Sources

**December 16, 2026 targeted check:** Baseten’s public pricing page and deployment resource reference agreed on the dedicated single-B200 rate and disagreed on VRAM. The sizing table is arithmetic, not a hardware test. No other rates or catalog entries were revalidated in this refresh.

**November 23, 2026 targeted check:** [Nebius price overview](https://nebius.com/prices), [Compute pricing](https://docs.nebius.com/compute/resources/pricing) and [VM types](https://docs.nebius.com/compute/virtual-machines/types) returned HTTP 200 with substantive rate and preset tables. The new L40S ladder uses these native inputs; the GPU specification lists 48 GB per L40S and 270 GB for Nebius B300. B300 capacity statements above use that current specification, while its $9.50 tariff and 720-hour arithmetic retain the October 1 rate input. Other provider prices, model/runtime claims and lifecycle checks retain their separately stated dates. No broader revalidation or paid test is implied.

Model and runtime sources were accessed **August 28, 2026** and confirmed reachable September 16. The original selected price and Massed Compute billing checks were performed **September 16, 2026**. Nebius's B300 effective rate was checked October 1; Koyeb's H200/B200 list rates and L4/B200 catalog flags were checked October 6. Koyeb's scale-to-zero documentation was checked August 28. These later targeted checks do not constitute a new full-provider audit.

- [Meta Llama 3.3 model card](https://raw.githubusercontent.com/meta-llama/llama-models/main/models/llama3_3/MODEL_CARD.md) — 70B parameter label, 128K context, and GQA description
- [The Llama 3 Herd of Models](https://arxiv.org/html/2407.21783) — 70B layer, dimension, attention-head, and key/value-head architecture values
- [Hugging Face bitsandbytes documentation](https://huggingface.co/docs/transformers/quantization/bitsandbytes) — weight-quantization behavior and memory-footprint guidance
- [vLLM quantized KV-cache documentation](https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/) — FP8 KV-cache options, supported schemes, and calibration guidance
- [vLLM engine arguments](https://docs.vllm.ai/en/latest/configuration/engine_args/) — model-length, sequence, cache, and scheduler controls
- [Qwen3 8B model card](https://huggingface.co/Qwen/Qwen3-8B) — 8.2B parameter count
- [Qwen3 32B model card](https://huggingface.co/Qwen/Qwen3-32B) — 32.8B parameter count
- [Mistral Small 3.1 24B model card](https://huggingface.co/mistralai/Mistral-Small-3.1-24B-Instruct-2503) — 24B parameter count
- [Massed Compute pricing](https://vm.massedcompute.com/pricing) — current L40S rate, vCPU, RAM, and unresolved storage-unit field; checked September 16, 2026
- [Massed Compute billing overview](https://vm-docs.massedcompute.com/docs/billing/overview) — active-VM hourly totals divided into per-minute debits and micro-cent carry; checked September 16, 2026
- [Massed Compute instance documentation](https://vm-docs.massedcompute.com/docs/running-instances/instance-elements) — documented states and destructive termination boundary; checked September 16, 2026
- [Hyperstack GPU pricing](https://www.hyperstack.cloud/gpu-pricing) — selected A100 80 GB rate
- [Nebius AI Cloud pricing](https://nebius.com/prices) and [Compute pricing reference](https://docs.nebius.com/compute/resources/pricing) — RTX PRO 6000 selected rate last checked September 16; B300 $9.50 rate effective October 1, 2026
- [Koyeb pricing](https://www.koyeb.com/pricing) — H200, B200, and L4 list rates; serialized L4/B200 `RESTRICTED` status and empty region arrays; checked October 6, 2026
- [Koyeb scale-to-zero documentation](https://www.koyeb.com/docs/run-and-scale/scale-to-zero) — preview status, GPU eligibility, default idle period, and wake-protocol limits

*Signing up for a GPU host? Using our affiliate link supports HostFleet's testing budget at no extra cost to you: <a href="/go/runpod" rel="sponsored nofollow">RunPod signup (affiliate)</a>. Links are labeled, and source citations in this article are never affiliate links.*
