---
title: "GPU cloud cost calculator: whole-machine prices, idle time and storage"
description: "Estimate GPU cloud costs from billable time, machine size and retained storage, including DigitalOcean’s January 2027 regional snapshot charges."
pubDate: "2026-08-09"
updatedDate: "2026-12-31"
category: "ai-hosting"
author: "Alex Harmon"
draft: false
---

*Affiliate disclosure: HostFleet may earn a commission through the labeled signup links on this page. That does not change our analysis. See our [methodology and affiliate policy](https://hostfleet.net/about/).*

**Source-backed prices and billing rules; calculated costs are estimates, not measured invoices.** Powering off a Paperspace Machine stops compute billing, but keeping its disk, a snapshot and a static IP for 72 hours adds about **$0.96** in the A4000 example below. A dynamic IP drops off at power-off; the disk and snapshot do not. This is a separate product from DigitalOcean GPU Droplets. The calculator also covers whole-machine GPU quotes, short-run minimums and retries, and retained storage. Each price and billing rule keeps its own check date. No GPU was rented, capacity checked, restore attempted or invoice measured.

> **Paperspace A4000, disk, snapshot and IP tariffs; power-off and deactivation rules checked:** December 21, 2026<br>
> **Paperspace multi-GPU price card and hardware catalog checked:** December 20, 2026; USD per Machine-hour, capacity not verified<br>
> **Scaleway PAR-1 L4 catalog, tariff and lifecycle documentation checked:** December 14, 2026; EUR before tax<br>
> **Cloud Run Jobs logging, monitoring and detailed export documentation checked:** December 12, 2026<br>
> **Cloud Run L4 Jobs component rates, minimum billing, retries and cancellation checked:** December 7, 2026; Iowa / Default USD<br>
> **Hyperstack on-demand prices, flavors and billing/hibernation checks:** December 4, 2026<br>
> **Cloud Run full-GPU service component rates, shapes, lifecycle and cost controls checked:** November 29, 2026; displayed Iowa / Default USD table<br>
> **DigitalOcean regional Droplet snapshot tariff and recovery docs checked:** December 31, 2026; additional-region charges start January 1, 2027<br>
> **DigitalOcean RTX 4000 Ada/H100 on-demand rates and GPU billing conflict checked:** November 21, 2026<br>
> **RunPod Secure A100 PCIe and Verda A100 80 GB headline/regional inputs checked:** November 18, 2026<br>
> **Other five selected A100 rates and bundles retained:** November 11, 2026; not rechecked here<br>
> **Paperspace Machines prices, timer and cleanup documentation checked:** November 11, 2026<br>
> **Thunder one-GPU Instance base rates and per-minute running-compute rule rechecked:** December 29, 2026; snapshot tariffs and other lifecycle checks retain October 24, 2026<br>
> **Nebius L40S components, 12 presets, billing rules and Network SSD rate checked:** November 27, 2026<br>
> **Other cited release, storage and billing rules retained:** October 16, 2026; except DigitalOcean GPU compute billing (November 21) and Hyperstack (December 4)<br>
> **Dataset-wide verification baseline:** September 24, 2026; this targeted refresh does not advance that date<br>
> **Currency:** public list prices before tax; Scaleway stays in EUR, all other examples use USD, and Nebius USD prices apply outside its Israeli-company pricing scope<br>
> **Planning conventions:** eight useful hours, a 168-hour week, and a 720-hour sensitivity case—not provider monthly billing promises

# GPU cloud cost calculator: complete resources, billable time and retained storage

An hourly GPU rate is an input, not a budget. Start with:

    estimated usage cost = useful compute
                         + billed startup and teardown
                         + unattended compute
                         + retained storage and other resources

Then calculate credits, discounts and taxes separately. Use the provider's native billing unit and minimum; do not round every second or minute to cents before adding the total.

The Nebius worked example shows why the **GPU component is not the VM price**. Nebius lists its L40S GPU component at **$1.35/GPU-hour**, but required CPU and RAM bring its smallest Intel preset to **$1.5484/VM-hour**, before storage. Its smallest AMD preset is a different shape at **$1.8172/VM-hour**. These November 27 inputs are explained and sourced below; neither is a performance-equivalent replacement for an 80 GB A100.

The November 18 A100 input check found two increases between November 11 and November 18. **RunPod Secure A100 PCIe was $2.09/hour at that check**, up from $1.79; **Verda’s A100 80 GB headline VM rate was $2.410/hour**, up from $2.316. At 720 billable hours, those differences add **$216.00** and **$67.68**, respectively. Verda’s API separately lists **$2.386/hour** for FIN-01, FIN-02 and FIN-03, so a headline input is not a regional quote. Sources and date: [RunPod pricing](https://www.runpod.io/pricing), [Verda pricing](https://verda.com/pricing), and [Verda instance types](https://api.verda.com/v1/instance-types), November 18, 2026. These are differences between saved observations, not vendor-announced effective dates.

Hyperstack’s December 4 A100 PCIe rate is **$1.40/hour**, up from this calculator’s November 11 observation of $1.35/hour. That adds **$36.00** over 720 billable hours. The other five A100 inputs remain historical November 11 observations. Vultr’s exact plan then listed `ewr`; that was catalog visibility, not proof of live stock. Paperspace adds a different issue: an auto-shutdown setting is not a verified spending cap.

Short runs have another trap: DigitalOcean’s marketing FAQ says **five minutes minimum**, while its product billing docs say **60 seconds or $0.01, whichever is higher**. Both statements were still published November 21. Calculate each creation separately under both hypotheses; neither is a verified invoice rule for your account. Storage remains separate: DigitalOcean lists boot disks in **GiB**, but bills Droplet snapshots in **GB-month**. The storage example retains October 16 checks; it was not reverified today.

## Eight dated A100 80 GB calculator inputs

These configurations come from the baseline used by our [GPU pricing table](https://hostfleet.net/gpu-pricing/). Hyperstack was checked **December 4** and matches its current dataset cell; RunPod and Verda retain **November 18** checks; the other five retain **November 11** checks. The dataset-wide verification date remains September 24: do not assume every live table cell has these newer inputs. Use the exact, dated native rates below and substitute your account quote before launch. This table is not a promise of stock or equal performance.

| Selected product | Hourly input | Included resources / boundary | 720-hour estimate | Official source / checked |
|---|---:|---|---:|---|
| **Thunder Compute A100 base** | **$1.09/hr** | 8 included vCPUs, 64 GB RAM, first 100 GB disk per GPU | **$784.80** | [Official source](https://www.thundercompute.com/pricing), Nov. 11, 2026 |
| **Hyperstack A100 PCIe VM** | **$1.40/hr** | One GPU; 28 CPU, 120 GB RAM, 100 GB root disk and 750 GB ephemeral disk; [CANADA-1 catalog flavor](https://docs.hyperstack.cloud/docs/hardware/flavors/) | **$1,008.00** | [Official source](https://www.hyperstack.cloud/gpu-pricing), Dec. 4, 2026 |
| **Jarvis Labs A100 instance** | **$1.49/hr** | One-GPU on-demand row; 16 vCPU and 112 GB RAM | **$1,072.80** | [Official source](https://jarvislabs.ai/pricing), Nov. 11, 2026 |
| **Koyeb A100 Instance** | **$1.60/hr** | 15 vCPU, 180 GB RAM, 320 GB disk; not the separate A100 SXM tier | **$1,152.00** | [Official source](https://www.koyeb.com/pricing), Nov. 11, 2026 |
| **RunPod Secure A100 PCIe Pod** | **$2.09/hr** | Selected Secure Cloud allocation; disks billed separately | **$1,504.80** | [Official source](https://www.runpod.io/pricing), Nov. 18, 2026 |
| **Verda A100 SXM4 80 GB VM** | **$2.410/hr** | Headline 1A100.22V: 22 CPU, 120 GB RAM; storage extra; regional input below | **$1,735.20** | [Official source](https://verda.com/pricing), Nov. 18, 2026 |
| **Vultr A100 plan** | **$2.397/hr** | Exact API plan; 12 vCPU and 120 GB RAM; catalog location `ewr`; not confirmed stock | **$1,725.84** | [Official source](https://api.vultr.com/v2/plans?per_page=500), Nov. 11, 2026 |
| **Paperspace A100-80G Machine** | **$3.18/hr** | Machine compute; storage, IPs and add-ons extra | **$2,289.60** | [Official source](https://docs.digitalocean.com/products/paperspace/pricing/), Nov. 11, 2026 |

**Hyperstack checked December 4; RunPod and Verda retain November 18 checks; the other five retain November 11 checks.** The 720-hour column is simply the exact hourly input multiplied by 720, rounded at the end. It excludes separately billed storage, IPs, transfer, additional resources, minimums and billing rounding, taxes, discounts, and any mandatory account-plan charge. For Vultr, the public API also lists a monthly price; the rate-times-hours column is not a reconstruction of its invoice rules. Koyeb is an application Instance, RunPod is a Pod, and the others are VM-like or dedicated products with different bundles. Paperspace's figure is Machine compute, not a complete deployment bill.

Thunder's [pricing page](https://www.thundercompute.com/pricing), checked November 11, includes eight vCPUs, 64 GB RAM and the first 100 GB disk per A100 at the **$1.09/hour** Instance base price. Its separate Sandbox rate is not this product. Do not add extra CPU charges for resources already included in the selected bundle.

For Verda, the [pricing page](https://verda.com/pricing)’s visible on-demand row and structured offer agree with the [instance-types API](https://api.verda.com/v1/instance-types)’s headline `price_per_hour` for `1A100.22V`: **$2.410/hour**, checked November 18. The same API’s `location_prices` lists **$2.386/hour** in FIN-01, FIN-02 and FIN-03. The headline is therefore not a region-specific purchase quote. At the regional input, 720 hours would be **$1,717.92**, which is **$17.28 less** than the headline scenario. Neither field proves stock or establishes which quote your account will receive. Do not substitute Spot or Serverless rates.

Compared with this calculator’s November 11 headline $2.316/hour observation, the November 18 headline adds **$67.68 over 720 hours**: `(2.410 − 2.316) × 720`. Keep three decimals in the input rather than rounding each duration calculation.

The [RunPod pricing page](https://www.runpod.io/pricing)’s visible Secure Cloud A100 PCIe row and structured Secure Cloud offer both show **$2.09/hour**, checked November 18. This is not Community Cloud, A100 SXM, or Serverless Flex. At 720 hours, the increase from the November 11 $1.79/hour input adds **$216.00**. Confirm the exact tier, card, region and storage in your account before launching.

Vultr's [public plans API](https://api.vultr.com/v2/plans?per_page=500), checked November 11, returns **$2.397/hour** for `vcg-a100-12c-120g-80vram`. Its `locations` list at that check contains `ewr`, and `deploy_ondemand` is true. These catalog fields do not establish account quota or currently launchable stock. The plan also lists 1,400 GB local disk; save the exact account quote before treating the listed resources as an all-in deployment budget. Keep exact native rates; do not calculate the table from rounded display cells.

Choose hardware that fits before comparing cost. The [VRAM sizing guide](https://hostfleet.net/what-gpu-to-run-llama-70b/) covers memory headroom; the [A100 rental guide](https://hostfleet.net/a100-rental-price-per-hour-2026/) covers the wider product matrix. Companion pages have their own check dates: they are not substitutes for the dated vendor inputs above.

## Calculate an eight-hour job—and one week of missed cleanup

Assume one named configuration performs eight useful hours, but remains billable for all 168 hours in a week:

    useful compute = hourly input × 8
    unattended compute = hourly input × 160
    total week = hourly input × 168

| Product | Eight useful hours | 168 hours billable | Extra 160 hours | One forgotten day |
|---|---:|---:|---:|---:|
| Thunder Compute A100 base | $8.72 | $183.12 | $174.40 | $26.16 |
| Hyperstack A100 PCIe VM | $11.20 | $235.20 | $224.00 | $33.60 |
| Jarvis Labs A100 instance | $11.92 | $250.32 | $238.40 | $35.76 |
| Koyeb A100 Instance | $12.80 | $268.80 | $256.00 | $38.40 |
| RunPod Secure A100 PCIe Pod | $16.72 | $351.12 | $334.40 | $50.16 |
| Verda A100 SXM4 80 GB VM | $19.28 | $404.88 | $385.60 | $57.84 |
| Vultr A100 plan | $19.18 | $402.70 | $383.52 | $57.53 |
| Paperspace A100-80G Machine | $25.44 | $534.24 | $508.80 | $76.32 |

These are compute-only sensitivities from the December 4 Hyperstack input, November 18 RunPod/Verda inputs and November 11 inputs for the other five rows, not forecasts that each provider will remain allocated by default. They assume the release action fails or is never performed, one configuration stays billable throughout, and the rate does not change. Startup, add-ons, tax, unit rounding and refunds are excluded.

The useful-work range is **$8.72 to $25.44**. The week-long exposure is **$183.12 to $534.24**. In every row, the extra 160 hours cost twenty times the eight useful hours. A cleanup policy can matter much more than a small hourly discount.

## Cloud Run GPU: price the whole instance and sum its lifetime

**Official prices and documentation checked November 29, 2026.** The [Cloud Run pricing page](https://cloud.google.com/run/pricing) contains a **Services (Instance-based billing)** table with **Iowa (`us-central1`) displayed** and a **Default (USD)** column. The inputs below come from that table, not its commitment-discount columns, Jobs, worker pools or standalone Instances. They are public list inputs, not an authenticated quote or proof of regional GPU capacity. Do not extrapolate them to every region.

The [GPU configuration guide](https://docs.cloud.google.com/run/docs/configuring/services/gpu) requires instance-based billing. For a **full L4**, the minimum configuration is **four vCPU and 16 GiB instance memory**, alongside **24 GB GPU VRAM**. For a **full RTX PRO 6000 Blackwell**, it is **20 vCPU and 80 GiB instance memory**, alongside **96 GB GPU VRAM**. Instance RAM does not enlarge VRAM. These examples use one full GPU per instance; they do not price the separately documented fractional RTX option.

### Six native component rates, four complete compute inputs

| Component | Native USD list input | Source / checked |
|---|---:|---|
| CPU | $0.000018/vCPU-second | [Cloud Run pricing](https://cloud.google.com/run/pricing), Nov. 29, 2026 |
| Instance memory | $0.000002/GiB-second | Same source and date |
| Full L4, non-zonal redundancy | $0.0001867/GPU-second | Same source and date |
| Full L4, zonal redundancy | $0.0002909/GPU-second | Same source and date |
| Full RTX PRO 6000, non-zonal redundancy | $0.00036522/GPU-second | Same source and date |
| Full RTX PRO 6000, zonal redundancy | $0.00056913/GPU-second | Same source and date |

The GPU guide says zonal redundancy is **on by default**. Turning it off removes reserved failover capacity and changes the availability proposition; the lower price is not the identical service at a discount. Record the actual setting before choosing a rate.

    configured rate/second = GPU rate/second
                           + vCPU count × CPU rate/second
                           + GiB memory × memory rate/second
    compute estimate = configured rate/second × aggregate instance-seconds

For example, the minimum non-zonal L4 configuration is `0.0001867 + 4 × 0.000018 + 16 × 0.000002 = $0.0002907/second`. Required CPU and memory make the hourly compute input **$1.046520**, not the GPU-only **$0.672120**.

| Full-GPU configuration | Complete compute input/hour | 900 aggregate seconds | 1,500 aggregate seconds | 3,600 aggregate seconds |
|---|---:|---:|---:|---:|
| L4, 4 vCPU, 16 GiB; non-zonal | $1.046520 | $0.261630 | $0.436050 | $1.046520 |
| L4, 4 vCPU, 16 GiB; zonal | $1.421640 | $0.355410 | $0.592350 | $1.421640 |
| RTX PRO 6000, 20 vCPU, 80 GiB; non-zonal | $3.186792 | $0.796698 | $1.327830 | $3.186792 |
| RTX PRO 6000, 20 vCPU, 80 GiB; zonal | $3.920868 | $0.980217 | $1.633695 | $3.920868 |

**Calculated, not measured; all rate inputs are from November 29 sources above.** Assume a constant minimum configuration and sum all billable instance lifetimes at the native per-second rates. These are list-price compute scenarios before free-tier allowances, discounts, credits, tax, billing rounding, builds, registry, network, logs, other resources or failure reserves. Higher CPU/RAM settings change the totals. The hourly column is a conversion, not an hourly billing minimum. Six-decimal display precision describes arithmetic, not invoice precision or measured accuracy.

### Twenty-five wall-clock minutes are not necessarily 1,500 instance-seconds

For one instance billable for exactly 25 minutes, the duration input is 1,500 seconds. If two instances are each billable for those 25 minutes, aggregate time is **3,000 seconds**. At the November 29 non-zonal L4 configuration rate, those scenarios are **$0.436050** and **$0.872100** in compute, respectively. Equal wall time does not establish equal allocation or equal useful work.

Google's [billing settings](https://docs.cloud.google.com/run/docs/configuring/billing-settings) say an instance without a minimum stays idle no longer than **15 minutes after processing a request**. The 900-second column is a sensitivity for that documented post-request idle bound, **not a fixed cooldown or a per-request surcharge**. It excludes preceding startup and request processing, plus shutdown. Further traffic, additional instances and a configured minimum change the lifetime. The GPU guide says GPU billing covers the entire instance lifecycle and minimum instances pay the full rate while idle. Setting `min=0` therefore does not turn the table into request-only billing.

The [maximum-instances guide](https://docs.cloud.google.com/run/docs/configuring/max-instances) also warns that the configured maximum can be briefly exceeded. Service-level and revision-level limits differ, and tagged revisions count toward the service-level maximum only when part of a traffic split. A setting of one is a scaling control, not proof that the total billable time can never exceed one wall-clock timeline.

### Alerts and spend caps are different controls

Google's [budget-alert guide](https://docs.cloud.google.com/billing/docs/how-to/budgets) distinguishes notifications from enforcement. The separate [spend-cap documentation](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps) includes Cloud Run as an eligible service. A spend cap is monthly, scoped to one project and one eligible service, and based on **gross estimated costs before savings and credits**. Reseller accounts are excluded. Verify an actual configured spend cap, not merely a budget email threshold.

A cap still does not certify an exact maximum invoice: enforcement is not instantaneous and overages remain billable. The next monthly period automatically lifts enforced caps and resets the spend amount. Manually lifting a cap does not re-arm it in that period unless its amount is increased. The [Cloud Run billing guide](https://docs.cloud.google.com/run/docs/configuring/billing-settings) describes resource pausing on enforcement, but VPC connector VMs are separately billed Compute Engine resources outside the Cloud Run cap. Do not assume the cap covers the whole deployment or ends an in-flight GPU request at a second-exact threshold.

**Practical use:** the modeled 1,500-second zonal RTX configuration costs **$1.633695 in compute** at the November 29 inputs. Being below a **$2 planning target** does not prove an all-in test fits that target. Obtain the exact account quote, effective configuration and cap scope; inventory ancillary charges and allow for startup, extra allocation and delayed cleanup. Preserve exact service/revision identities, lifecycle observations and attributable billing exports. If the exposure remains unknown, keep the result an estimate rather than claiming a bounded experiment. No Cloud Run deployment, readiness test, cap-enforcement test, cleanup timing or invoice was measured here.

## Cloud Run GPU Jobs: price every started attempt

**Regular Cloud Run Jobs, Iowa (`us-central1`), checked December 7, 2026.** A batch job has a different cost multiplier from a request-driven service: **task attempts**, not warm replicas. Google bills the lifetime of each started Job instance, with a **one-minute minimum per started instance**. A failed task can therefore still cost money, and a retry that starts another instance can incur another minimum. This section does not price Delayed Jobs, worker pools, fractional GPUs, or service idle tails.

Google's [GPU Jobs configuration](https://docs.cloud.google.com/run/docs/configuring/jobs/gpu) requires at least **4 vCPU and 16 GiB of instance memory** for a full L4. GPU Jobs require non-zonal redundancy: failover is best-effort where capacity is available, not capacity reserved for the job. Iowa appears in the region list, but the list does not establish available quota or stock for your project.

| Regular Jobs component | Iowa default public USD rate | Quantity in this configuration |
|---|---:|---:|
| CPU | $0.000018 per vCPU-second | 4 vCPU |
| Instance memory | $0.000002 per GiB-second | 16 GiB |
| NVIDIA L4, non-zonal | $0.0001867 per GPU-second | 1 GPU |
| **Complete compute rate** | **$0.0002907 per billed instance-second ($1.046520/hour)** | **One started instance** |

**Source:** [Google's Cloud Run pricing](https://cloud.google.com/run/pricing), regular **Jobs**, Iowa, **Default (USD)**, December 7, 2026. The L4 line on its own is only **$0.672120/hour**. HostFleet's live pricing JSON does not currently list Cloud Run Jobs, so this is a separately sourced calculator input, not a dataset-wide recheck.

### A ten-minute task limit does not buy ten minutes of GPU time

Google's [task timeout reference](https://docs.cloud.google.com/run/docs/configuring/task-timeout) gives a default of **ten minutes per attempt**, not per execution. Its [retry policy](https://docs.cloud.google.com/run/docs/configuring/max-retries) defaults to **three retries per failed task**: up to four attempts including the original. [Task count](https://docs.cloud.google.com/sdk/gcloud/reference/run/jobs/create) controls how many tasks the execution runs, while [parallelism](https://docs.cloud.google.com/run/docs/configuring/parallelism) controls how many can run at once **within that execution**. Parallelism of one does not prevent a second execution from being launched separately.

    estimated compute = $0.0002907 × Σ max(60, started instance lifetime in seconds)

| Hypothetical execution | Started instances × assumed lifetime | Aggregate billed seconds | Compute estimate |
|---|---:|---:|---:|
| One quick failed attempt, no retry | 1 × 10 s | 60 | $0.017442 |
| Original quick failure plus three started retries | 4 × 10 s | 240 | $0.069768 |
| One longer attempt, no retry | 1 × 600 s | 600 | $0.174420 |
| Original longer failure plus three started retries | 4 × 600 s | 2,400 | $0.697680 |
| Three single-attempt tasks, serial or parallel | 3 × 600 s | 1,800 | $0.523260 |

**Calculated, not measured.** Each modeled attempt starts one instance, and the assumed integer lifetime includes startup and shutdown; **600 seconds is a lifetime input, not a claim that a 600-second task timeout yields exactly 600 billed seconds**. In the last row, changing parallelism from one to three changes overlap, not the estimate, **if** every instance still lives for 600 seconds. Real contention, retries and startup/shutdown can change those lifetimes. Compute uses the December 7 list inputs before discounts, credits, free allowances and tax; registry, network, logs and storage are excluded. At those inputs, one longer attempt is below a **$0.25 planning target**, but four longer attempts are above it in compute alone. Neither row sets an invoice ceiling.

### Before a paid smoke test, check launch and cancellation separately

- **Limit what you start.** For a one-task pilot, read back the actual region, exact image, available non-zonal GPU quota, task count of one, parallelism of one and zero retries. An attempt timeout of 120 seconds is a starting control, not a budget: one instance lasting 120 or 180 seconds would model at **$0.034884** or **$0.052326** in compute, respectively. Disable duplicate triggers for the pilot and check execution history before retrying an ambiguous launch.
- **Verify that it stopped.** [Cancel the exact execution](https://docs.cloud.google.com/run/docs/execute/jobs) rather than deleting it if you need its history. Google documents the `run.executions.cancel` permission and says canceling does not reverse usage already incurred. The [REST cancel response](https://docs.cloud.google.com/run/docs/reference/rest/v2/projects.locations.jobs.executions/cancel) is an Operation; check both the operation result and the execution's terminal state. Neither alone is a second-exact billing receipt.
- **Plan reconciliation before launch.** Check whether an existing detailed billing export identifies the Job and its compute SKUs. If you cannot match historical records to the Job, a paid test will not fix that attribution gap by itself.


### Reconcile one Cloud Run Job execution without running another test

**Documentation checked December 12, 2026.** Start with an existing execution and an authorized [detailed billing export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/detailed-usage). Logs identify attempts, Monitoring describes the Job as a whole, and billing shows what was charged. Those are different records with different levels of detail.

| Record | Match on | What it cannot prove |
|---|---|---|
| [Cloud Logging Job entries](https://docs.cloud.google.com/run/docs/logging#log_entry_fields_for_jobs) and execution history | Project, region, Job, execution name, task index and attempt number | A missing application log does not prove an attempt never started. Cross-check execution and task records. |
| [Cloud Monitoring metric catalog](https://docs.cloud.google.com/monitoring/api/metrics_gcp_p_z#gcp-run) and [Job resource labels](https://docs.cloud.google.com/monitoring/api/resources#tag_cloud_run_job) | Project, region and Job name; use completed-execution and attempt counts to check for other work | The Job resource has no execution ID. Billable-instance time is a delta in seconds for the Job, not a per-attempt billing line. |
| Detailed billing export | Overlapping hourly usage windows, verified Cloud Run resource identifier, region and exact L4, vCPU and RAM SKU IDs and units | The public export schema does not document a Job execution or attempt join key. Verify what the identifier actually represents in your export. |

1. **Check for overlap.** Preserve the execution and attempt records, then check whether another execution of the same Job shared the relevant window. Use raw Monitoring deltas, not the sum of a dashboard's per-second rates. Google lists 60-second sampling and up to another 120 seconds for metric visibility; the metric's generic rounding description does not override the Jobs pricing minimum.
2. **Read every overlapping billing window.** For an execution from 12:59:50 to 13:00:20 UTC, inspect both the 12:00 and 13:00 usage hours. Do not divide a row by the fraction of that hour the attempt occupied. If another execution shares the same resource and billing windows and you cannot separate them, report a Job-level total rather than assigning it to one run.
3. **Keep list price, billed cost and credits separate.** Match all three compute meters and keep unmatched rows for review. Where populated, use the export's list-cost field for the list-price comparison. The billed cost before credits can already reflect negotiated prices; add signed credits to that cost for net usage cost. When a line has several credits, sum them per line before aggregating so you do not count compute cost or quantity twice. Track storage, network, taxes and adjustments separately.
4. **Report the evidence you have.** Missing expected compute rows mean **pending**, not zero: Google gives [no export delivery or latency guarantee](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables). Rows with unclear resource IDs or overlapping executions mean **ambiguous**. Only attribute billed compute to one execution when the resource, all three compute SKUs and execution isolation reconcile. Record the export read time and recheck for late rows; this still does not establish a second-exact cancellation cutoff or prove how a retry was rounded.

This is a read-only reconciliation procedure, not a test result. HostFleet did not query a billing account or launch a Job for this update.

## Nebius L40S: calculate the complete preset, not just the GPU

**Prices, supported presets and billing rules checked November 27, 2026.** This example comes from the Nebius L40S entry in HostFleet's `gpu-pricing.json`: the dataset displays **$1.55/hour**, but its underlying formula is **$1.5484/hour** for the smallest Intel shape. Use the exact formula, not the rounded display cell, for duration calculations. The dataset-wide date remains September 24.

Nebius's [compute pricing documentation](https://docs.nebius.com/compute/resources/pricing) prices GPU, CPU and RAM separately. Its [VM types documentation](https://docs.nebius.com/compute/virtual-machines/types) specifies valid presets, rather than arbitrary combinations of the three resources. Both L40S platforms are listed in **`eu-north1`**: Intel `gpu-l40s-a` uses Xeon Gold 6338; AMD `gpu-l40s-d` uses EPYC 9654. Both use L40S GPUs with **48 GB VRAM**. Host RAM below is **GiB**, even though preset names end in `gb`.

| Component, USD list price | Intel `gpu-l40s-a` | AMD `gpu-l40s-d` |
|---|---:|---:|
| GPU, per GPU-hour | $1.35 | $1.35 |
| CPU, per vCPU-hour | $0.012 | $0.010 |
| RAM, per GiB-hour | $0.0032 | $0.0032 |

**Source and as-of date for all six rates:** [Nebius compute pricing](https://docs.nebius.com/compute/resources/pricing), November 27, 2026. These are PAYG USD inputs, before taxes and outside Israeli-company ILS pricing; no Spot or commitment discount is used.

The complete compute formula is:

    VM cost per hour = GPU count × GPU rate
                     + vCPU count × CPU rate
                     + RAM GiB × RAM rate

The two minimum presets therefore cost:

    Intel: 1 × 1.35 + 8 × 0.012 + 32 × 0.0032 = $1.5484/VM-hour
    AMD:   1 × 1.35 + 16 × 0.010 + 96 × 0.0032 = $1.8172/VM-hour

Nebius's [public price overview](https://nebius.com/prices), checked November 27, rounds these to **from $1.55/hour** and **from $1.82/hour**, respectively. Neither includes a boot volume or other services. The AMD floor is a larger CPU/RAM allocation, not evidence of an AMD surcharge for an equivalent VM or of better throughput.

### All 12 documented L40S presets

The counts below come from [Nebius VM types](https://docs.nebius.com/compute/virtual-machines/types); totals are derived from the November 27 component rates above. Every row prices the **whole VM**. The final column divides by GPU count only for comparison—it does not make part of a multi-GPU VM separately purchasable.

| Platform / preset | GPUs | vCPUs | RAM, GiB | Compute $/VM-hour | Normalized $/GPU-hour |
|---|---:|---:|---:|---:|---:|
| Intel `1gpu-8vcpu-32gb` | 1 | 8 | 32 | $1.5484 | $1.5484 |
| Intel `1gpu-16vcpu-64gb` | 1 | 16 | 64 | $1.7468 | $1.7468 |
| Intel `1gpu-24vcpu-96gb` | 1 | 24 | 96 | $1.9452 | $1.9452 |
| Intel `1gpu-32vcpu-128gb` | 1 | 32 | 128 | $2.1436 | $2.1436 |
| Intel `1gpu-40vcpu-160gb` | 1 | 40 | 160 | $2.3420 | $2.3420 |
| AMD `1gpu-16vcpu-96gb` | 1 | 16 | 96 | $1.8172 | $1.8172 |
| AMD `1gpu-32vcpu-192gb` | 1 | 32 | 192 | $2.2844 | $2.2844 |
| AMD `1gpu-48vcpu-288gb` | 1 | 48 | 288 | $2.7516 | $2.7516 |
| AMD `2gpu-64vcpu-384gb` | 2 | 64 | 384 | $4.5688 | $2.2844 |
| AMD `2gpu-96vcpu-576gb` | 2 | 96 | 576 | $5.5032 | $2.7516 |
| AMD `4gpu-128vcpu-768gb` | 4 | 128 | 768 | $9.1376 | $2.2844 |
| AMD `4gpu-192vcpu-1152gb` | 4 | 192 | 1152 | $11.0064 | $2.7516 |

For example, AMD `2gpu-64vcpu-384gb` costs **$4.5688 per VM-hour**, or **$2.2844 per GPU-hour** after dividing by two. Use either `4.5688 × VM-hours` or `2.2844 × GPU-hours`, never the whole-VM price multiplied by GPU count again. Multiple GPUs' VRAM is not automatically one memory pool for an unmodified workload.

### Can 25 minutes fit a $0.75 planning target?

**Assumptions, not a vendor offer:** one exact PAYG VM in `eu-north1`, 25 minutes of billable Running compute, and one **32 GiB Network SSD disk allocated for 24 total hours**, including those 25 minutes. The 32 GiB size is illustrative, **not a validated boot-disk minimum** or a claim that your image and model fit. The 24-hour lifetime is a chosen cleanup scenario, not a deletion SLA. Tax, traffic, snapshots, filesystems, other disks and additional failure time are excluded.

Nebius’s [compute pricing](https://docs.nebius.com/compute/resources/pricing), checked **November 27, 2026**, lists **Network SSD disk at $0.071 per GiB per 730 hours**. This is not the cheaper Non-replicated disk or a price per GB. Storage uses allocated size, regardless of occupancy or attachment. The same source specifies proportional billing, with one-second compute units and one-byte-per-second volume units. Use **730**, not this article’s separate 720-hour compute sensitivity convention:

    compute = exact whole-VM hourly price × 25 / 60
    disk = 32 × $0.071 × 24 / 730 ≈ $0.074696
    scoped total = compute + disk

The inputs below are the November 27 rates and presets above; every dollar result is **calculated**, rounded to six decimals only after calculation. The disk assumption is identical in every row, not a recommendation for every shape.

| Platform / exact preset | 25-minute compute | Disk, 32 GiB × 24 hours | Scoped total | Exceeds $0.75 target? |
|---|---:|---:|---:|---|
| Intel `1gpu-8vcpu-32gb` | $0.645167 | $0.074696 | $0.719863 | No |
| Intel `1gpu-16vcpu-64gb` | $0.727833 | $0.074696 | $0.802529 | Yes |
| Intel `1gpu-24vcpu-96gb` | $0.810500 | $0.074696 | $0.885196 | Yes |
| Intel `1gpu-32vcpu-128gb` | $0.893167 | $0.074696 | $0.967863 | Yes |
| Intel `1gpu-40vcpu-160gb` | $0.975833 | $0.074696 | $1.050529 | Yes |
| AMD `1gpu-16vcpu-96gb` | $0.757167 | $0.074696 | $0.831863 | Yes |
| AMD `1gpu-32vcpu-192gb` | $0.951833 | $0.074696 | $1.026529 | Yes |
| AMD `1gpu-48vcpu-288gb` | $1.146500 | $0.074696 | $1.221196 | Yes |
| AMD `2gpu-64vcpu-384gb` | $1.903667 | $0.074696 | $1.978363 | Yes |
| AMD `2gpu-96vcpu-576gb` | $2.293000 | $0.074696 | $2.367696 | Yes |
| AMD `4gpu-128vcpu-768gb` | $3.807333 | $0.074696 | $3.882029 | Yes |
| AMD `4gpu-192vcpu-1152gb` | $4.586000 | $0.074696 | $4.660696 | Yes |

Only the smallest Intel preset fits this **scoped arithmetic scenario**; 11 of 12 exceed it. That does not establish a launchable sub-$0.75 experiment: provisioning, transition time or a larger actual boot disk can erase the margin. Nor does it compare workload performance. Every single-GPU preset still has the same 48 GB GPU memory; larger host RAM is not additional VRAM.

For Intel `1gpu-8vcpu-32gb`, the remaining allowance after the assumed disk cost buys about **26.17 minutes** of compute: `(0.75 − 32 × 0.071 × 24/730) / 1.5484 × 60`. The 25-minute scenario leaves only **about $0.0301**, or **1.17 minutes** of extra compute at that rate with disk lifetime held fixed. This is a sensitivity, **not a safe timer, recommended timeout or enforced cap**. A timer inside the guest cannot establish the control-plane stop boundary.

### Stopped compute still leaves a disk lifetime

The November 27 [billing rules](https://docs.nebius.com/compute/resources/pricing) say stopped VM compute is uncharged, while storage volumes continue charging. They do not establish a measured second-level cutoff during asynchronous stopping. Do not assume that a guest shutdown command, a successful API request or a local timer proves the billable state has ended.

Using the same **November 27 Network SSD rate**, a standalone 32 GiB disk retained for the following durations costs:

| Allocated disk lifetime | Storage-only estimate |
|---|---:|
| 1 hour | $0.003112 |
| 24 hours | $0.074696 |
| 168 hours | $0.522871 |
| 730 hours | $2.272000 |

These rows are alternative storage lifetimes, **not extra charges to add to the 24-hour disk already counted above**. They exclude compute and all other resources. An empty or detached disk does not become free. A VM stop and a disk cleanup therefore need separate deadlines.

Before a paid test, save the account-visible exact preset, region and currency quote; determine an image-compatible disk type and size; and enumerate all retained resources. Budget billable startup, stop transitions, delayed cleanup and storage separately from useful execution. Keep a control-plane cleanup path outside the guest, tied to exact VM and disk IDs. Observe the final resource state and inventory, then reconcile attributable usage before calling the cost measured. If delayed cleanup cannot be bounded for your budget, a read-only quote check is the next step—not a claim that a 25-minute run is capped. Nothing in this guide establishes quota, stock, measured teardown latency or a successful launch.

## Stop is not a universal billing boundary

Scaleway’s row was checked **December 14, 2026**. Hyperstack's row was checked **December 4, 2026**; Paperspace's billing row was rechecked **December 21, 2026**; Thunder's row retains its **October 24, 2026** check. The remaining rules in this table retain their linked official-documentation checks from **October 16, 2026**. Nebius's separately dated rule appears above. They establish documented state treatment, not exact asynchronous ledger timestamps.

| Product | Documented compute-release action | Remaining cost or operational boundary |
|---|---|---|
| [Thunder](https://www.thundercompute.com/docs/guides/stopping-instances.md) | Delete the instance; no native Stop feature | Snapshot/delete/restore workflow; retained snapshots bill separately; checked Oct. 24, 2026 |
| [Hyperstack](https://docs.hyperstack.cloud/docs/billing/states-and-billing/) | Hibernate or delete; **Stop/SHUTOFF remains billed** | Hibernate retains billable root data, any retained IP and attached volumes; checked Dec. 4, 2026 |
| [Scaleway](https://www.scaleway.com/en/docs/instances/reference-content/instance-states/) | Power off to **Stopped**; **Standby remains billed** | Retained volumes and reserved flexible IPv4 can remain billable; checked Dec. 14, 2026 |
| [Jarvis Labs](https://docs.jarvislabs.ai/faqs/) | Pause or delete releases GPU resources | Paused data bills separately; released GPU capacity is not guaranteed on resume |
| [RunPod](https://docs.runpod.io/pods/manage-pods) | Stop releases GPU; termination deletes the Pod | Container disk is cleared on stop; local volume survives stop, not termination; separate network volume survives either |
| [Koyeb](https://www.koyeb.com/docs/run-and-scale/scale-to-zero) | Eligible GPU Service can set minimum Instances to zero | Public preview; default idle period is five minutes, and idle/wake conditions apply |
| [Verda](https://docs.verda.com/cpu-and-gpu-instances/shutdown-hibernate-and-delete/) | Delete; **shutdown continues charging** | Storage not selected for deletion continues charging |
| [Vultr](https://docs.vultr.com/support/platform/billing/are-stopped-instances-still-billed-on-vultr) | Destroy; **stopped remains billed** | Reserved resources keep charging until destruction; preserve required data first |
| [Paperspace](https://docs.digitalocean.com/products/paperspace/pricing/) | Shut down or power off to stop Machine compute | Retained storage, static IPs and other add-ons keep billing until removed; dynamic IP is deleted on power-off; checked Dec. 21, 2026 |

For a Koyeb A100, one nominal five-minute default idle tail is `1.60 × 5/60 = $0.1333`, before useful work, startup, additional Instances or other costs. It is not a per-request fee or a measured cold-start result. Use the [serverless GPU matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) when request wake-up and warm minimums determine the architecture.

Verda's [billing documentation](https://docs.verda.com/welcome-to-verda/pricing-and-billing), checked October 16, describes prepaid **10-minute increments**, with an unused terminated portion refunded within the next billing period. Using the **November 18 headline $2.410/hour** input with that older billing rule, one nominal block is **$0.401667** (rounded to six decimals). That is cash-flow arithmetic, not a nonrefundable minimum-charge claim. Shutting down instead of deleting leaves another **$385.60** of estimated compute in the 160-hour failure case.

## Scaleway L4: Standby and Stopped have different costs

**PAR-1 public tariff and lifecycle checked December 14, 2026.** The [GPU price card](https://www.scaleway.com/en/pricing/gpu/) displays **€0.79/hour** before tax for the L4-1-24G. The same page’s structured price for `/instance/server/l4_1_24g/fr-par-1` is **€0.013125/minute**, equivalent to **€0.7875/hour**; the storefront marks its hourly and monthly entries as approximations. The [PAR-1 Instance catalog](https://api.scaleway.com/instance/v1/zones/fr-par-1/products/servers?page=1&page_size=100) lists one NVIDIA L4 with 24 GiB VRAM, 8 vCPU and 48 GiB RAM. Its legacy hourly and monthly fields both return zero, which conflicts with the public tariff and should not be used as a free quote. The catalog identifies the shape, not live capacity or account eligibility. This EUR example sits outside HostFleet’s USD comparison table.

**Model a one-hour window, not a one-hour minimum.** The [Instance pricing guide](https://www.scaleway.com/en/docs/instances/reference-content/understanding-instance-pricing/) describes billing in hourly terms; the storefront’s per-minute rate is a price input, not proof of partial-minute rounding or when an asynchronous stop lands in the ledger. The estimates below start from assumed **billable compute minutes**, not useful runtime. They exclude attached storage, reserved IPs, transfers, taxes, and any extra time from provisioning or delayed shutdown.

| What happens in the 60-minute window? | Assumed billed compute | Estimated compute, EUR before tax |
|---|---:|---:|
| Power-off has completed after 10 billed minutes; VM stays Stopped | 10 min | €0.13125 |
| VM enters Standby after 10 minutes and stays there | 60 min | €0.78750 |
| Power-off has completed after 30 billed minutes; VM stays Stopped | 30 min | €0.39375 |
| VM stays Running throughout | 60 min | €0.78750 |

In the 10-minute case, leaving the machine in Standby adds **€0.65625 in compute** versus a completed power-off. [Standby](https://www.scaleway.com/en/docs/instances/how-to/use-standby-mode/) preserves the allocation and keeps compute, storage and flexible IP billing running. The [power-off procedure](https://www.scaleway.com/en/docs/instances/how-to/power-off-instance/) separately instructs you to shut down the guest and then power off the Instance; the operation can take time. Check that the control plane reports **Stopped**. That is evidence of the documented compute-release state, not the exact invoice timestamp.

**Stopping compute is only one part of cleanup.** Add each retained volume’s rate × retention duration and any reserved flexible IPv4’s rate × reservation duration, using the account’s quoted units. The [console deletion guide](https://www.scaleway.com/en/docs/instances/how-to/delete-instance/) says it keeps Block Storage by default, while the option to delete associated flexible IPs is preselected. Check the actual options and verify the volume and IP inventory independently after deletion; don’t infer that a missing VM means its add-ons are gone. Before a paid test, confirm the exact zone quote and quota, meter rounding, and permissions to remove disposable add-ons. If you already have usage records, match them to the Instance, volume and IP IDs before comparing them with this estimate.

## Hyperstack: Stop keeps the GPU bill; Hibernate trades it for storage costs

**Prices and billing rules checked December 4, 2026.** The [VM billing guide](https://docs.hyperstack.cloud/docs/billing/states-and-billing/) says a stopped VM in **SHUTOFF** reserves its resources and incurs VM charges. In **HIBERNATED**, the GPU, CPU and RAM are released. Root data is saved at **$0.000096774 per billable GB-hour**. Any retained public IP and attached Shared Storage Volumes (SSVs) keep billing, even when the volumes show **RESERVED**. The [public price card](https://www.hyperstack.cloud/gpu-pricing) lists **$0.00672043/IP-hour**, which the state guide displays as $0.00672. Use the account [Pricebook](https://docs.hyperstack.cloud/docs/billing/pricebook/) for the effective tariff.

### What 24 idle hours could cost

| One-GPU catalog flavor | VM list rate | Stopped, no IP | Hibernated, no IP | Stopped, one IP | Hibernated, one IP |
|---|---:|---:|---:|---:|---:|
| RTX A4000 · NORWAY-1 | $0.15/hr | $3.60 | $0.23 | $3.76 | $0.39 |
| RTX A6000 · CANADA-1 | $0.50/hr | $12.00 | $0.23 | $12.16 | $0.39 |
| A100 80 GB PCIe · CANADA-1 | $1.40/hr | $33.60 | $0.23 | $33.76 | $0.39 |

**Calculated, not measured.** The rates match the Hyperstack entries in HostFleet’s dataset and the December 4 [public price card](https://www.hyperstack.cloud/gpu-pricing); region and configuration come from the [flavor catalog](https://docs.hyperstack.cloud/docs/hardware/flavors/). Each scenario assumes **100 billable GB** of saved root data, no additional SSVs and either zero IPs or one billable IP in **both** states, to isolate the VM-state difference. Multiply the stopped VM rate or hibernated storage rate by 24 and add any IP charge; round after adding. Configured disk size is not proof of billable stored GB. The figures exclude active time, retries, discounts, tax and meter rounding. For the eight-hour A100 job above, the same **160 extra hours** would add **$224.00** if left stopped or about **$1.55** for hibernated root storage alone. The trade-off is that hibernation does not reserve the GPU for the next run.

**Check what a restore will give you.** The [hibernation guide](https://docs.hyperstack.cloud/docs/virtual-machines/hibernation/) says ephemeral disk data is not saved and restoring requires the same flavor to be back in stock; organization members also need billing permissions to restore. Prepaid on-demand hibernation normally releases the public IP unless retained, while enrolled postpaid accounts with managed subnets retain it regardless of the request flag. For a root-persistence test, the listed one-GPU A4000 is cheaper than the A6000. Neither has an ephemeral disk, so neither can test ephemeral-data loss. Confirm flavor eligibility and inventory in the account.

**Do not use the credit balance as a stop switch.** The [billing policy](https://docs.hyperstack.cloud/docs/billing/billing-policies/) requires a prepaid balance covering at least one hour of combined cost, including existing resources; zero balance does **not** stop billing. Plan cleanup before launch: the state guide says further changes are locked during **HIBERNATING**, and the [delete API](https://docs.hyperstack.cloud/docs/api-reference/delete-vm/) documents a conflict response, not a guaranteed cleanup deadline. Verify the VM state and any retained IPs or volumes by ID, then reconcile Resource Activity. A state label or accepted request is not a settled billing record.

## RunPod: keep storage separate from the resolved GPU price

RunPod's [Pod pricing](https://docs.runpod.io/pods/pricing) and [storage documentation](https://docs.runpod.io/pods/storage/types), checked October 16, list local volume disk at **$0.10/GB-month running** and **$0.20/GB-month stopped**. A separate standard network volume below 1 TB lists **$0.07/GB-month**. Container disk is another charge while running; it is erased on stop.

Using the **November 18 GPU rate** and **October 16 storage rates**, for **100 GB** kept through eight running hours and 160 stopped hours, with **720 hours only as a planning divisor**:

    eight-hour GPU estimate = $2.09 × 8 = $16.72
    local volume = 100 × ($0.10 × 8 + $0.20 × 160) / 720
                 = $4.5556
    GPU plus local volume ≈ $21.28

A standard 100 GB network volume kept for all 168 hours gives:

    network storage = 100 × $0.07 × 168 / 720 = $1.6333
    GPU plus network volume ≈ $18.35

These scoped totals exclude required container-disk charges, transfer, other add-ons, tax and native-unit rounding. Pod-local storage bills per second; network volumes bill hourly. The lower network-storage number does not prove equivalent I/O or placement. Termination deletes local volume data, so verify any separate durable copy first. RunPod also warns that restarting a stopped Pod can return **zero GPUs** if capacity changed. Storage retention is not capacity reservation.

The [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/) explains the product split. For this example, use the November 18 GPU input above, not an older number in another article.

## Thunder Compute: price the snapshot as well as the GPU

**Four one-GPU Instance rates rechecked December 29, 2026.** Thunder's [Instances pricing table](https://www.thundercompute.com/pricing) and [public pricing API](https://api.thundercompute.com:8443/v2/pricing) agree on the four base rates below, unchanged from HostFleet's December 28 research audit. The included resource figures retain their October 24, 2026 check against the [specs API](https://api.thundercompute.com:8443/v2/specs). This is a public catalog check, not confirmed stock or an account quote.

| One-GPU Instance | Compute $/hour | Included vCPUs / RAM | First included disk | 24 running hours, compute only |
|---|---:|---|---|---:|
| RTX A6000, 48 GB VRAM | $0.35 | 6 / 48 GiB | 100 GB | $8.40 |
| L40, 48 GB VRAM | $0.79 | 6 / 48 GiB | 100 GB | $18.96 |
| A100, 80 GB VRAM | $1.09 | 8 / 64 GiB | 100 GB | $26.16 |
| H100 SXM, 80 GB VRAM | $3.20 | 4 / 32 GiB | 100 GB | $76.80 |

**All four base rates: official pricing page and API, December 29, 2026.** RAM uses the specs API's `ramPerVCPUGiB` unit; the marketing table labels RAM as GB. These are different GPU products, not equal-throughput alternatives. The daily column multiplies each base by 24 and excludes extra resources, snapshots and tax. The same pricing page lists extra vCPUs above the included allocation at **$0.04/vCPU-hour**, checked October 24. Do not add a mandatory extra-CPU surcharge to the six-core A6000 base.

### Check a 90-minute L40 Instance against your bill

Thunder’s [billing guide](https://www.thundercompute.com/docs/billing.md), rechecked December 29, 2026, says Instance compute bills per minute while the Instance runs. At the December 29 base rate of **$0.79/hour** for a single L40 Instance, **90 billed running minutes × $0.79 ÷ 60 = $1.185** in base compute, or about **$1.19** for planning. That is not a prediction of invoice rounding. It assumes the base configuration, excludes extra vCPU, disk, snapshot storage, taxes and credits, and does not apply to a Thunder Sandbox.

To reconcile an existing run, match the Instance ID and billing window first. Compare the estimate using **billed running minutes** against the compute line, not the time spent executing your script. Itemize extra resources and any retained snapshot separately. If the account view only gives you a combined total, don't treat the difference from $1.185 as proof of rounding or snapshot usage. This is a calculation from public rates, not a measured Thunder invoice.

### Deleting compute leaves a separate storage meter

Thunder's [stopping guide](https://www.thundercompute.com/docs/guides/stopping-instances.md) documents **no native Stop** for Instances. Its workflow is snapshot, delete the source once snapshot creation is underway, then restore into a new instance when needed. Snapshot creation alone does not release the GPU.

The [snapshot guide](https://www.thundercompute.com/docs/cli/operations/snapshots.md), checked October 24, says creation requires a `RUNNING` instance and proceeds in the background. The [create-snapshot API](https://www.thundercompute.com/docs/api-reference/snapshots/create-a-snapshot.md) returns **HTTP 202 and a snapshot ID**. That is acceptance, not proof of a `READY` snapshot or a successful restore. The guide explicitly provides no snapshot durability guarantee; keep an independent copy of irreplaceable outputs.

For storage, the October 24 [pricing page](https://www.thundercompute.com/pricing) advertises **$0.05/GB-month**, metered hourly with 730 hours in the monthly estimate. The [pricing API](https://api.thundercompute.com:8443/v1/pricing) gives the more precise input **$0.00006849/GB-hour**. Use that native hourly number for short retention:

    snapshot estimate = assumed billable GB × $0.00006849 × billed storage hours

At that input, 730 hours equals **$0.0499977 per GB**, essentially the rounded five-cent headline. It is not a second storage tariff.

| Assumed billable snapshot size | 24 billed storage hours | 730 billed storage hours |
|---|---:|---:|
| 10 GB | $0.0164376 | $0.499977 |
| 50 GB | $0.082188 | $2.499885 |
| 100 GB | $0.164376 | $4.999770 |

These are arithmetic sensitivities from the **October 24 API rate**, not measured storage charges. A 100 GB instance disk does **not** establish 100 billable snapshot GB. The [snapshot-list contract](https://www.thundercompute.com/docs/api-reference/snapshots/list-snapshots.md) exposes `minimumDiskSizeGb`, while the [instance-list contract](https://www.thundercompute.com/docs/api-reference/instances/list-instances.md) has other size-like fields. Neither checked contract defines those fields as billable snapshot bytes. Obtain the actual size basis and hourly rounding rule before treating a row as a budget bound.

### Can an A6000 snapshot test fit a $0.50 target?

Conditionally, the arithmetic can fit; the public rate card does not guarantee the run will. Consider **two sequential instance creations**, one source and one replacement, with at most one allocated at a time. Assume:

- a total **30-minute** allowance from create requests through confirmed instance absence, plus **two minutes** for compute rounding;
- no extra CPU or disk above the included six-vCPU, 100 GB base;
- at most **100 actually billable snapshot GB**;
- deletion of the snapshot by **26 hours**, plus one storage-hour allowance; and
- **$0.10** sufficient for every other charge, tax and cleanup contingency.

Using the October 24 rates:

    compute reserve = $0.35 × 32/60 = $0.1866667
    snapshot reserve = $0.00006849 × 100 × 27 = $0.184923
    other reserve = $0.10
    conditional total ≈ $0.47159

This is a **planning envelope, not a provider-enforced cap or a measured result**. None of those time, size or contingency bounds follows from the GPU price. If the account cannot establish them, the useful next step is a read-only quote, usage-attribution and cleanup check, not a promise of a sub-dollar test.

A watchdog can trigger cleanup early—for example at **20 aggregate potentially billable minutes**—but it cannot guarantee provider deletion completes inside the remaining reserve. Count source and replacement time, including unknown provisioning and restoring intervals, conservatively for planning; that is not a claim that every such interval is billed. The snapshot guide says restore can take up to **eight minutes per 100 GB**, but the checked public contracts do not settle restoring-state compute charges or supply a universal teardown-time bound.

### Record the release event without inventing a meter timestamp

Thunder's [deletion guide](https://www.thundercompute.com/docs/cli/operations/deleting-instances.md), checked October 24, says billing stops immediately when an instance is deleted; its [billing guide](https://www.thundercompute.com/docs/billing.md) specifies per-minute running compute. The [delete API](https://www.thundercompute.com/docs/api-reference/instances/delete-instance.md) returns a success message, not a deletion-completion or billing-cutoff timestamp. Record the exact resource ID, request/response times and inventory disappearance, then reconcile attributable account usage. Do not label an HTTP 200 response as second-exact billing evidence.

The billing guide also says preloaded credit is used **before a saved card**, and describes running-instance reminders and threshold card charges. The [public API contract](https://api.thundercompute.com:8443/openapi.json) describes `/credit-alert` as an **email** below a balance threshold, not a numerical spending stop. A prepaid balance or alert is therefore not evidence that this test is capped at $0.50 when saved-card charging remains available.

Delete snapshots on their retention deadline rather than keeping them merely while waiting for usage to post. Retain identifiers, event logs and hashes externally so reconciliation can continue after cleanup. No Thunder restore, data-survival test, account ledger or paid experiment was run for this article.

## Paperspace: an auto-shutdown timer is not a spending cap

**Official prices and documentation checked November 11, 2026.** This is a separate small-Machine budgeting example, not a claim that an M4000 can replace an A100. Use a workload-compatible GPU; no workload ran for this guide.

The [Paperspace pricing page](https://docs.digitalocean.com/products/paperspace/pricing/) lists:

| Selected resource | Hourly input | Monthly maximum, where published |
|---|---:|---:|
| GPU+ M4000 Machine compute | $0.45 | Not stated for this compute row |
| 50 GB block disk | $0.0074 | $5 |
| Public IP address | $0.0045 | $3 |

All three inputs and the two monthly maxima above are from that November 11 source check. Machines compute stops when the Machine is powered off; disk and retained add-ons have their own lifetimes. The [public-IP guide](https://docs.digitalocean.com/products/paperspace/machines/how-to/manage-public-ips/) distinguishes dynamic IPs, deleted on power-off, from static IPs retained until released.

For a **75-minute planning scenario**, assume compute, disk and one IP all last exactly 1.25 hours, with fractional-hour proration and no other resources, tax or monthly-maximum interaction:

    (0.45 + 0.0074 + 0.0045) × 1.25 = $0.577375

This is linear arithmetic, **not a predicted invoice or an enforced $0.75 cap**. If the same resources instead consumed two full hourly units, the sensitivity would be **$0.9238**. That second case is not an asserted vendor rounding policy either: the checked hourly wording does not settle partial-interval rounding. A disk retained after compute stops also breaks the equal-lifetime assumption. Obtain the billing granularity and cleanup allowance before claiming either total is a budget ceiling.

### Resolve the timer contract before relying on automation

The [auto-shutdown guide](https://docs.digitalocean.com/products/paperspace/machines/how-to/manage-auto-shutdown/) describes a setting from **one hour to one week**. Linux shutdown applies after the selected idle time regardless of connected users. It does not establish whether GPU utilization or incoming requests reset that timer; do not treat it as documented load-aware scale-to-zero.

There is also a direct documentation conflict. The guide says the API and CLI cannot enable or disable auto-shutdown on existing Machines, while the [Machine API reference](https://docs.digitalocean.com/reference/paperspace/api-reference/machine/) lists `autoShutdownEnabled`, `autoShutdownTimeout` and `autoShutdownForce` in **PUT Update a machine**. Field presence does not prove that mutation works. Neither an unconditional “console-only” claim nor a working API-update recipe is established. Resolve it through provider confirmation or a separately authorized disposable-resource test; preserve the saved configuration and GET readback.

### Stop compute, then remove retained resources

The API documents `PATCH /v1/machines/{id}/stop`, `GET /v1/machines/{id}` and `DELETE /v1/machines/{id}`. The [deactivation guide](https://docs.digitalocean.com/products/paperspace/machines/how-to/deactivate/) requires powering off before deletion; deletion permanently removes the Machine, files and snapshots. Preserve required data externally first. The checked contracts do not establish a force-stop or running-delete bypass.

For a later test, keep an independent control-plane cleanup path outside the guest. Record the immutable Machine ID, observe `off` and operation events, then delete that exact disposable Machine and inspect retained disk, IP and snapshot inventory. The [states reference](https://docs.digitalocean.com/products/paperspace/machines/reference/states-and-error-codes/) describes stuck-transition errors, so a watchdog deadline is not a guaranteed deletion deadline. An HTTP success response, event time or quoted `usageRate` is not a settled invoice cutoff. Reconcile attributable resource charges before labeling any cost measured.

### Paperspace A4000: what a powered-off Machine still costs

**Paperspace Machines only; USD public tariffs and lifecycle documentation checked December 21, 2026.** The [pricing page](https://docs.digitalocean.com/products/paperspace/pricing/) stops compute charges at power-off but prices the resources you retain separately. The [IP guide](https://docs.digitalocean.com/products/paperspace/machines/how-to/manage-public-ips/) says dynamic public IPs are deleted at power-off; a static public IP stays allocated and chargeable until you delete it, even if you stop using it. Do not apply this compute rule to DigitalOcean GPU Droplets.

| Resource in the estimate | USD per billed hour | Maximum per billing cycle |
|---|---:|---:|
| One A4000 Machine, powered on | $0.76 | Not used in this compute estimate |
| 50 GB block disk | $0.0074 | $5.00 |
| One 50 GB snapshot | $0.0015 | $1.00 |
| One public IP | $0.0045 | $3.00 |

Assume fresh resources within **one billing cycle**, two billed hours powered on, and no other charges, discounts or tax. For each non-GPU item, use the smaller of **its rate × its billed hours** and **its monthly maximum**. Count the disk from Machine creation through deactivation, the snapshot from shutdown (when it is taken in this example) through deletion, and the IP for two hours if dynamic or through release if static. For the immediate-cleanup scenario, assume all resources are released at the end of the second hour. Both IP scenarios include the same $1.52 of compute.

| Scenario | Disk | Snapshot | Dynamic IP | Static IP | Total with dynamic IP | Total with static IP |
|---|---:|---:|---:|---:|---:|---:|
| 2 h on; deactivate and release at shutdown, no snapshot | $0.0148 | $0.0000 | $0.0090 | $0.0090 | $1.5438 | $1.5438 |
| 2 h on; keep Machine and snapshot for 72 h off | $0.5476 | $0.1080 | $0.0090 | $0.3330 | $2.1846 | $2.5086 |
| 2 h on; keep Machine and snapshot for 700 h off | $5.0000 | $1.0000 | $0.0090 | $3.0000 | $7.5290 | $10.5200 |

Compared with immediate cleanup, keeping the disk and snapshot for 72 powered-off hours adds **$0.6408** with dynamic IP, or **$0.9648** if you also keep a static IP. At 700 hours off, the disk and snapshot hit their caps in both scenarios; only the static IP hits the IP cap. Do not apply one cap across a billing-cycle boundary: calculate the capped subtotal for each cycle separately. The four decimal places show tariff arithmetic, not invoice precision, partial-hour rounding or settlement timing.

**Choose retention if you need the Machine again; choose deactivation only after verifying an independent backup if you need the data.** The [deactivation guide](https://docs.digitalocean.com/products/paperspace/machines/how-to/deactivate/) and [snapshot guide](https://docs.digitalocean.com/products/paperspace/machines/how-to/manage-snapshots/) say deactivation permanently removes the Machine, its files and its snapshots. A snapshot of that Machine is not a backup that survives deactivation. Check for separately allocated static IPs, shared drives or templates you no longer need. Use resource IDs and attributable billing lines to verify what actually stopped; a power-off timestamp alone proves neither resource deletion nor a settled total.

### Paperspace multi-GPU pricing: verify the count before budgeting

**Public documentation checked December 20, 2026.** The [Paperspace pricing table](https://docs.digitalocean.com/products/paperspace/pricing/) says to multiply the single-GPU rate by the GPU count. But two rows labeled ×8 have prices that equal four times the single-GPU rate, and the [Machine types catalog](https://docs.digitalocean.com/products/paperspace/machines/details/machine-types/) lists only two- and four-GPU variants for those models.

| GPU | Single-GPU compute / hr | Price card row labeled ×8 / Machine-hr | Calculated ×8 at the documented multiplier |
|---|---:|---:|---:|
| A6000 | $1.89 | $7.56 | $15.12 |
| V100-32G | $2.30 | $9.20 | $18.40 |

The last column is arithmetic, **not an offered rate**. Neither source establishes that these are discounted eight-GPU Machines or that the price card simply mislabeled a four-GPU row. Leave both entries out of an eight-GPU budget until Paperspace confirms the exact SKU, GPU count, region, currency and rate per Machine-hour. Do not divide either disputed price by eight to compare per-GPU costs.

Other entries do reconcile: the same price card lists **A100 ×8 at $24.72**, **A100-80G ×8 at $25.44**, and **H100 ×8 at $47.60 per Machine-hour**, matching eight times their respective single-GPU rates of $3.09, $3.18 and $5.95. For example, two billed hours on one H100 ×8 Machine would cost **$95.20 in compute** at that list rate; do not multiply by eight again. That excludes retained disk, optional IP charges, tax and any effects of billing granularity. These are public prices, not quotes for your account or proof that a Machine is available in your region.

## DigitalOcean: a snapshot can break a small GPU-test budget

DigitalOcean's [GPU pricing page](https://www.digitalocean.com/pricing/gpu-droplets) and [Droplet billing documentation](https://docs.digitalocean.com/products/droplets/details/pricing/), checked **November 21, 2026**, both list the selected one-GPU **RTX 4000 Ada at $0.76/hour** and **H100 at $4.41/hour on demand**. These are whole selected Droplet compute rates, not a GPU component to which mandatory CPU and RAM must be added again. They are not reserved or Spot rates. The RTX 4000 Ada card lists eight vCPUs, 32 GiB RAM and a **500 GiB boot disk**, with no scratch allocation shown. This is a separate small-GPU retention example, not an A100 substitute or a claim that 20 GB VRAM fits your workload. The H100 is included below only to show how the minimum scales with the native rate; the two GPUs are not equal-throughput alternatives.

The billing docs say on-demand GPU billing begins at creation and ends at destruction, **including time powered off**. Snapshotting and powering off therefore do not themselves end compute billing. Count the potentially billable lifetime, not just seconds of useful work inside the guest.

### Calculate each creation under both published minimums

**Source conflict, rechecked November 21, 2026:**

| Official source | Published on-demand GPU minimum | Formula for one created Droplet |
|---|---|---|
| [GPU marketing FAQ](https://www.digitalocean.com/pricing/gpu-droplets) | Five minutes | `rate × max(lifetime_seconds, 300) / 3600` |
| [Droplet product billing docs](https://docs.digitalocean.com/products/droplets/details/pricing/) | 60 seconds or $0.01, whichever is higher | `max(rate × max(lifetime_seconds, 60) / 3600, 0.01)` |

These are **two public-source hypotheses**, not the low and high ends of a promised invoice range. Neither is silently selected as universal. Confirm the applicable terms before using a very short test as a budget commitment. The formulas concern on-demand GPU Droplets only, not CPU Droplets, Spot, or contractual reserved capacity.

The calculator must apply the minimum **per creation**, then sum:

    compute scenario = sum(minimum-adjusted cost of each created Droplet)

A retry that creates a replacement gets its own minimum. Reusing a still-allocated Droplet avoids a new creation, but the entire allocation, including idle time, keeps charging. It is not a free warm pool.

| One-GPU configuration | Sequential creations, each with 60-second billable lifetime | Product-docs hypothesis | Marketing-FAQ hypothesis |
|---|---:|---:|---:|
| RTX 4000 Ada, $0.76/hour | 1 | $0.012667 | $0.063334 |
| RTX 4000 Ada, $0.76/hour | 2 | $0.025334 | $0.126667 |
| RTX 4000 Ada, $0.76/hour | 10 | $0.126667 | $0.633334 |
| H100, $4.41/hour | 1 | $0.073500 | $0.367500 |
| H100, $4.41/hour | 2 | $0.147000 | $0.735000 |
| H100, $4.41/hour | 10 | $0.735000 | $3.675000 |

**Rates and minimum statements: official pages above, November 21, 2026. Calculated, not measured.** Assume one GPU per Droplet, sequential non-overlapping creations, each lasting exactly 60 seconds from creation to destruction; no other resources, tax, discounts, snapshot storage, outbound overage or add-ons. All table totals are rounded **up to six decimal places for display only**, after summing unrounded costs. This is not an assertion about DigitalOcean's invoice rounding or proof that a real deployment can be destroyed within 60 seconds.

Compare **ten one-minute creations** with **one ten-minute allocation** at the same native rate:

- **RTX 4000 Ada:** one 600-second allocation is approximately **$0.126667** under either hypothesis. Ten 60-second creations are approximately **$0.126667** under the product-docs hypothesis, or **$0.633334** under the FAQ hypothesis.
- **H100:** one 600-second allocation is **$0.735** under either hypothesis. Ten 60-second creations are **$0.735** under the product-docs hypothesis, or **$3.675** under the FAQ hypothesis.

These use the same **November 21 rate inputs** and upward six-decimal display rule. The comparison holds total billable lifetime at 600 seconds; it is not a same-work performance experiment. Under the FAQ hypothesis, ten short creations cost five times a single ten-minute allocation. Under the product-docs hypothesis, the modeled compute is equal because each creation already lasts 60 seconds and neither selected rate hits the separate one-cent floor. Startup, failed provisioning, deletion delays or extra idle time can make the real billable lifetime longer than the scenario.

For a disposable test, record creation count and exact IDs, save the account quote, and keep create/destroy request and inventory observations. Reconcile attributable usage before calling a minimum verified. Until the contradictory sources are resolved for the account, use the larger modeled minimum as a **planning allowance only**, plus teardown and add-on reserves—not as a spending cap.

### Convert disk units, then state the storage assumption

DigitalOcean's [snapshot pricing documentation](https://docs.digitalocean.com/products/snapshots/details/pricing/), checked October 16, prices **Droplet snapshots at $0.06/GB-month**, with a **$0.01 minimum**, based on snapshot size. Volume snapshots use a different published unit, GiB; do not mix the two.

The 500 GiB boot allocation converts to decimal GB like this:

    500 GiB × 2^30 / 10^9 = 536.870912 GB

That conversion does **not** prove the billed snapshot will be 536.870912 GB. Actual snapshot size, its relationship to allocated boot capacity, and the provider's proration convention need account-visible confirmation.

For an illustrative sensitivity only, combine the **November 21 $0.76/hour compute input** with the **October 16 storage input**. Assume billed snapshot size equals that converted full-disk allocation, storage is prorated over **730 hours**, one snapshot is retained for **24 hours**, and the source and replacement together incur **two billable compute hours**, without overlapping:

    compute = 2 × $0.76 = $1.52
    snapshot = 536.870912 × $0.06 × 24/730 ≈ $1.0590
    scoped estimate ≈ $2.58

That scenario already exceeds a **$2 planning target** before taxes, add-ons or failure contingency. It is not a predicted charge, a measured storage size, a source-verified hourly snapshot divisor, or an upper bound. The lesson is to obtain a defensible storage-size and proration quote before promising that a small GPU experiment fits its budget.

### Snapshot survival is narrower than machine survival

The [snapshot workflow](https://docs.digitalocean.com/products/snapshots/how-to/snapshot-droplets/), [limits](https://docs.digitalocean.com/products/snapshots/details/limits/) and [restore documentation](https://docs.digitalocean.com/products/snapshots/how-to/create-and-restore-droplets/), all checked October 16, establish these boundaries:

- GPU snapshots capture the **boot disk, not scratch**. Attached volumes require their own snapshot plan.
- A replacement needs disk at least as large as the source. A smaller image is not permission to recreate onto a smaller source-disk allocation.
- Snapshots preserve disk contents, not the Droplet's settings or IP. Live snapshots can compromise consistency; powering off for consistency still incurs GPU compute charges.
- The selected RTX 4000 Ada has no listed scratch disk, so it cannot establish a scratch-loss experiment result. Inspect the actual device layout before choosing data paths.

DigitalOcean's [destruction guide](https://docs.digitalocean.com/products/droplets/how-to/destroy/), checked October 16, says associated resources are **not destroyed by default**. Preserve the exact snapshot needed for recovery; later delete only the snapshot and other resources you actually intend to remove. A successful deletion request is not itself settled billing evidence, and a blocked or delayed teardown can exceed a planning reserve.

### DigitalOcean: budget each regional Droplet snapshot copy from January 1

Starting **January 1, 2027**, DigitalOcean says **new and existing** Droplet snapshot copies in additional regions will be billed at the same rate as the original: **$0.06 per snapshot GB per month**, with a published **$0.01 minimum**. Use the snapshot's billed size, not the provisioned boot disk capacity. This is the [Droplet snapshot tariff](https://docs.digitalocean.com/products/snapshots/details/pricing/), checked December 31, 2026; volume snapshots are a separate product billed by GiB and cannot be transferred across regions.

For a **100 GB** snapshot retained unchanged for a full month under the new tariff, multiply $0.06 × 100 × (1 + additional regions):

| Regional retention | Billable copies | Estimated full-month snapshot storage |
|---|---:|---:|
| Original region only | 1 | $6.00 |
| Original plus one additional region | 2 | $12.00 |
| Original plus two additional regions | 3 | $18.00 |

Two additional regions add **$12/month** in this example. These are storage-only estimates, not measured charges or a partial-month proration rule. They exclude tax, discounts, volume snapshots and any GPU compute after restoring. The snapshot minimum does not affect this example.

Before dropping a copy, check the snapshot's region list and confirm which copies the recovery plan actually needs. DigitalOcean documents how to [remove an extra regional copy independently](https://docs.digitalocean.com/products/snapshots/how-to/change-regions/); the original cannot be removed individually, and deleting the snapshot removes it and all copies. A copy preserves disk contents, [not Droplet settings or IP addresses](https://docs.digitalocean.com/products/snapshots/how-to/create-and-restore-droplets/). Confirm that the target region can provision the exact GPU SKU before relying on it for recovery. No restore was attempted. If you mean to stop GPU compute charges, [destroy the on-demand GPU Droplet](https://docs.digitalocean.com/products/droplets/details/pricing/#on-demand-gpu-droplet-billing) after securing the data you need; powering off does not end compute billing, and retained snapshots are separate.


## Alerts tell you about spend; they do not enforce the budget

DigitalOcean's [spend-alert documentation](https://docs.digitalocean.com/platform/billing/spend-alerts/), checked October 16, explicitly says a budget is **not a spending cap**. Notifications arrive within an hour of crossing a threshold, once per threshold per billing cycle. A short GPU test can finish—or overrun—before that email arrives.

Use alerts as a secondary signal. Before launching, define the maximum billable duration, exact resource IDs, storage-retention deadline, cleanup permissions, and an independent cleanup path. Include a failure allowance for provisioning, snapshot operations, failed requests and delayed deletion. If you cannot bound teardown sufficiently for the budget, the responsible next step is a read-only quote and permissions check, not a claim that the run is capped.

For reconciliation, DigitalOcean's [invoice documentation](https://docs.digitalocean.com/platform/billing/invoices/), checked October 16, says invoices cover the previous month's usage. The detailed invoice CSV includes resource projects and tags, with tag information for usage on or after **July 1, 2026**. Record source, replacement and snapshot IDs and a run-specific mapping; apply and verify tags where supported rather than assuming inheritance.

Compare those records with individual-resource charges. Month-to-date figures remain provisional. A project-spend CSV is a separate **beta estimate**, not the settled per-resource ledger, and it is not available to every account. Keep resource usage, credits, taxes and payment-card charges separate; a card debit does not establish a GPU metering timestamp. If the export cannot attribute the charge, call the result **unattributed**, not measured.

## Use the calculator before launch

1. **Choose a configuration that fits.** Record GPU model, memory, variant, count, CPU/RAM and region. Do not compare a GPU component with an all-in VM.
2. **Save the native quote and date.** Include required add-ons and account access conditions. Recompute from exact rates, not rounded table cells.
3. **Count billable allocation, not just useful execution.** Add startup, idle windows, retries and teardown time where charged. Apply minimums to each creation before summing; model conflicting public rules separately until confirmed.
4. **Model missed cleanup.** Price one day and one week of continued compute, then enumerate storage, IPs and snapshots separately.
5. **Specify release and recovery.** Identify the correct stop/delete action, data-loss boundary and retained-resource deadline.
6. **Reconcile actual usage.** Preserve resource mappings and timestamps, then compare attributable invoice lines with the estimate. Leave unmeasured cutoffs unmeasured.

For this mixed-date selected A100 set (Hyperstack December 4; RunPod/Verda November 18; other five November 11), eight useful hours cost an estimated **$8.72–$25.44 in compute**, while a week without release costs **$183.12–$534.24**. Those ranges are useful planning inputs, not all-in buyer rankings. Nebius adds a second input check: multiply the complete preset price by billable duration, then add the independently retained disk lifetime. A useful-runtime timer alone does not establish a total budget. Thunder adds a third check: use the exact storage meter, prove the billable-size assumption and price both source and replacement lifetimes. The DigitalOcean examples add two separate checks: short-run minimums apply per creation, while disk-unit and storage-proration assumptions have their own dates and meters.

## Continue the deployment decision

- **Still deciding whether an A100 is the right allocated shape?** Use the [A100 rental price guide](https://hostfleet.net/a100-rental-price-per-hour-2026/) to compare the wider 80 GB market, resource bundles and provider-specific billing traps before treating this calculator input as a recommendation.
- **Building a request-driven endpoint that should return to zero?** Check the [serverless GPU pricing matrix](https://hostfleet.net/serverless-gpu-pricing-matrix-2026/) for warm-minimum, idle-tail and billing-boundary differences. A VM or Pod hourly estimate is not a serverless endpoint cost model.
- **Choosing RunPod after the calculator?** Read the [RunPod pricing guide](https://hostfleet.net/runpod-pricing-guide-2026/) to select Pods versus Serverless and account for worker-state and retained-storage charges alongside the dated A100 input.

## Source notes

**Paperspace powered-off retention check, December 21, 2026:** rechecked the four published tariff inputs and the pricing, IP, snapshot and deactivation rules against the official pages linked above and HostFleet’s December 20 retention audit. The A4000 is a budgeting example, not an A100 substitute. No Machine was launched, no IP or Machine was released, and no invoice was inspected. The November timer/API checks and the December 20 multi-GPU examples retain their own dates.

**Paperspace multi-GPU targeted check, December 20, 2026:** rechecked the official pricing table and Machine types catalog against HostFleet’s December 19 audit. This check is scoped to the multi-GPU examples above; the earlier timer example retains its November 11 check date; the A4000 retention section has a separately dated December 21 check. No capacity, paid run or invoice was observed.

**Scaleway targeted check, December 14, 2026:** rechecked the public GPU price card, exact structured PAR-1 price, public Instance catalog and lifecycle references linked above against HostFleet’s December 13 saved capture and offline arithmetic. Neither the price precision nor the documented states establish real invoice rounding, stop latency or stock. No other rates were refreshed.

**Cloud Run Jobs attribution, December 12, 2026:** rechecked the official logging, Monitoring resource and metric references, and the detailed export schema and delivery documentation linked above. The hour-boundary example is illustrative. December 7 pricing inputs and all other dated rate checks are unchanged.

**Cloud Run Jobs targeted check, December 7, 2026:** rechecked the regular Jobs table for Iowa, its GPU shape and the linked task, retry, parallelism and cancellation contracts against live Google sources. Decimal calculations agree with HostFleet’s December 6 L4 Jobs evidence. The separately dated November 29 Services scenarios are not Jobs pricing evidence. No execution, capacity check, cancellation timing or settlement was measured.

**Hyperstack targeted check, December 4, 2026:** rechecked eight tracked on-demand list rates against the official price card and HostFleet’s local and live pricing JSON, plus the flavor catalog, state billing, hibernation, account billing, Pricebook and VM deletion references linked above. The A100 figure is newer than the calculator’s November 11 observation, not a vendor-announced effective date. These are public rates and derived scenarios, not an account quote or evidence of live stock, measured cleanup time, successful restore or actual charges.

**Cloud Run targeted check, November 29, 2026:** fresh public HTML captures of [pricing](https://cloud.google.com/run/pricing), [GPU configuration](https://docs.cloud.google.com/run/docs/configuring/services/gpu), [billing settings](https://docs.cloud.google.com/run/docs/configuring/billing-settings), [maximum instances](https://docs.cloud.google.com/run/docs/configuring/max-instances), [budget alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets) and [spend caps](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps). The six native prices are extracted from Services (Instance-based billing), displayed Iowa (`us-central1`), Default USD—not a discount column or another product table. Independent decimal calculations agree with HostFleet's November 29 Cloud Run envelope artifact. The four full-GPU configurations and twelve duration scenarios are hypothetical; fractional GPU pricing is outside scope. This adds a verified public price basis, not evidence of a tariff change since an earlier check. No authenticated quote, capacity, deployment, latency, cap enforcement, exact teardown cutoff or invoice was inspected. Other sources retain their individually stated dates.

**DigitalOcean targeted check, November 21, 2026:** the [GPU pricing page](https://www.digitalocean.com/pricing/gpu-droplets) and [Droplet billing docs](https://docs.digitalocean.com/products/droplets/details/pricing/) agree on the selected RTX 4000 Ada $0.76/hour and H100 $4.41/hour on-demand rates. They still disagree on the minimum. Both pages say powered-off GPU Droplets remain billed until destruction. Fresh public HTML captures were checked alongside HostFleet’s November 21 cost-floor evidence; no authenticated quote, launch, cleanup test or invoice was obtained. Other DigitalOcean storage, snapshot, alert and invoice claims retain October 16 checks.

**Two selected A100 inputs rechecked November 18, 2026:** RunPod Secure PCIe’s public visible row and structured offer, plus Verda `1A100.22V` headline and regional API prices and public offer. The five selected A100 rates other than Hyperstack, RunPod and Verda, their bundles and the Vultr API observation retain **November 11, 2026** checks; they were not rechecked today. These are public-source checks, not authenticated quotes or rendered account-console evidence. All six Nebius L40S PAYG component rates, 12 presets, region/platform identities, headline floors, Network SSD rate and cited Nebius billing rules were freshly checked on **November 27, 2026** against its [price overview](https://nebius.com/prices), [compute pricing](https://docs.nebius.com/compute/resources/pricing) and [VM types](https://docs.nebius.com/compute/virtual-machines/types). Nebius's baseline dataset cell matches the exact Intel minimum-preset formula. Fresh public HTML captures agree with HostFleet’s November 27 preset and spend-envelope notes. The 32 GiB disk, 24-hour retention, 25-minute runtime and $0.75 target are illustrative assumptions, not vendor requirements, a launch quote or a measured spending cap.

**Thunder’s four one-GPU base rates and per-minute running-compute rule were rechecked December 29, 2026.** The December 29 check uses the [visible pricing table](https://www.thundercompute.com/pricing), the [v2 pricing API](https://api.thundercompute.com:8443/v2/pricing), and the [billing guide](https://www.thundercompute.com/docs/billing.md). The resource bundle, snapshot tariffs and other lifecycle claims retain their older checks; the selected A100 bundle was also checked November 11. New integrations should use current mode-less specs; Thunder's [create-instance contract](https://www.thundercompute.com/docs/api-reference/instances/create-instance.md) says the legacy `mode` field does not select execution mode. Snapshot-size billing, restoring-state compute, partial-minute rounding and exact meter timestamps remain unresolved in the checked public contracts.

**The earlier Paperspace timer example and its pricing, auto-shutdown, states, deactivation, public-IP and Machine API checks retain their November 11, 2026 date. The timer-update contract remains contradictory and no timer or paid test was run. Apart from the separately dated Scaleway, Nebius, Hyperstack, Paperspace, Thunder and DigitalOcean checks above, the remaining release, storage, snapshot, spending-alert and invoice-attribution rules retain October 16 checks and were not rechecked in this refresh.** Their prices and examples remain explicitly dated. A newer check date on this article does not make those older inputs current purchase quotes. The wider HostFleet dataset retains its **September 24** full-table baseline. Conversions and scenarios are derived under the assumptions beside each example. No authenticated billing export, paid experiment, second-level meter cutoff, restoration success rate, workload performance or live inventory was measured.

*Comparing an allocated Pod with a GPU Droplet? These are labeled affiliate links: <a href="/go/runpod" rel="sponsored nofollow">RunPod signup (affiliate)</a> and <a href="/go/digitalocean-gpu" rel="sponsored nofollow">DigitalOcean GPU signup (affiliate)</a>. HostFleet may earn a commission at no extra cost to you. Check the launch-time card, region, quote, storage and cleanup behavior before buying; every evidence citation above remains direct.*
