# IT7 Networks: The Quiet Infrastructure Giant Behind BandwagonHost, Powering 500,000+ Users on Enterprise-Grade CN2 GIA

If you've spent any time in developer forums asking about reliable VPS hosting — especially anything involving China connectivity — someone's probably dropped the name "BandwagonHost" into the chat. But fewer people know the company actually running the whole show: **IT7 Networks**. No flashy homepage, no Super Bowl ads, no VC-funded hype machine. Just 22+ years of quietly building infrastructure that, frankly, a lot of people depend on more than they realize.

This article is about IT7 Networks — what it is, what it actually operates, and whether the VPS products under its umbrella are worth your money in 2026.

---

## IT7 Networks: Who Are These People?

IT7 Networks Inc. (AS25820) is a Canadian technology company headquartered in White Rock, British Columbia. Founded in 2003–2004 by Dmytro Postrigan, the company has been running hosting and network services for technical teams worldwide for over two decades. It operates under several trademarks across Europe, North America, and the Asia-Pacific region.

The most well-known of those trademarks is **BandwagonHost** — the consumer-facing VPS brand that's earned a near-cult following among developers and technically-minded users who need reliable cross-border network connectivity, particularly between China and the rest of the world.

What makes IT7 Networks unusual in an industry full of resellers and "cloud providers" who rent rack space from Amazon is this: they own their hardware. They own their IP space. They run their own NOC (Network Operations Center) teams covering all points of presence 24/7/365. That's not common. And it shows in the product.

The company also built **KiwiVM** — its in-house VPS control panel — entirely from scratch. In a market where most providers just slap their logo on cPanel or Plesk, IT7 built their own management interface with datacenter migration workflows, snapshot systems, bandwidth monitoring, and an API. It's not the prettiest thing you've ever seen, but it works, and it works reliably.

---

## Why Does IT7 Networks Have a Reputation at All?

Here's the thing about this company: they didn't build their reputation through marketing. There's no aggressive affiliate army, no "#1 Best VPS" banner ads. What happened is that developers started talking to each other.

The pattern is predictable: someone needs reliable connectivity to China, mentions it in a forum, and within a few replies, BandwagonHost/IT7 Networks comes up. That word-of-mouth loop has been spinning for over a decade. Over 500,000 customers globally now use the platform — not because of a sponsored post, but because the product consistently does what it promises.

The core of what IT7 Networks has to offer is their **CN2 GIA network infrastructure**. Understanding this is key to understanding why people talk about them.

---

## The CN2 GIA Advantage: What IT7 Networks Actually Built

China Telecom provides four levels of IP transit. Without going into an entire networking lecture, here's the short version:

- **AS4134 (ChinaNet/163 Net)**: The common route. Cheap, congested, packet loss during peak hours can hit 30%+.
- **AS4809 CN2 GT (Global Transit)**: More expensive, was supposed to solve congestion. By 2019, it was basically as congested as the 163 network.
- **AS4809 CN2 GIA (Global Internet Access)**: The premium route. Very expensive — CN2 GIA transit can run $120 per megabit in some markets. Very limited capacity. Very stable.
- **AS23764 CTGNet**: China Telecom's newest offering, essentially equivalent to CN2 GIA in both quality and price.

IT7 Networks runs **8 × 10 Gbps CN2 GIA/CTGNet links across two Los Angeles datacenters**. Combined with direct peering with Google and local carriers in Los Angeles, this is genuinely premium infrastructure — not a marketing claim. They also operate CN2 GIA connections in Hong Kong, Tokyo, Osaka, Vancouver, Singapore, and other locations.

For anyone serving users in mainland China — or businesses with offices there — this network layer is the actual value proposition. Standard international routing to China during peak hours is often unusable. CN2 GIA stays stable.

---

## Recent Infrastructure Upgrades (2025–2026)

IT7 Networks hasn't been standing still. Recent updates worth knowing about:

- **AMD EPYC servers with NVMe RAID-10 storage** rolled out in Hong Kong (HK3 and HK8 datacenters)
- **AMD EPYC + NVMe** also deployed in Los Angeles DC9 (USCA_9)
- **AMD High-frequency CPUs with NVMe storage** added in Vancouver, Canada
- **Debian 13** added to the KiwiVM OS template library
- **Official partnership with NodeSeek** announced — a community-driven hosting discussion platform
- **CMIN2 routes** (China Mobile's premium network) added across key datacenters
- **New DC5 SLA plan** launched with 99.99% uptime guarantee and free IP changes every two weeks

The move to AMD EPYC with NVMe at multiple locations is meaningful. It's not just a spec sheet upgrade — NVMe RAID-10 in a shared VPS environment has real-world impact on disk I/O performance, which affects everything from database queries to application load times.

---

## BandwagonHost Plan Overview: Full Comparison Table

BandwagonHost (IT7 Networks' consumer brand) currently offers plans across three major tiers: **Basic VPS**, **E-Commerce (CN2 GIA-E)**, and **Ultra** (Hong Kong/Tokyo/premium). Here's a comprehensive breakdown of current plans:

### 🖥️ Basic KVM VPS Plans

Entry-level plans suitable for personal websites, dev environments, and learning projects. CN2 GT routing, multiple US datacenter options.

| Plan | vCPU | RAM | Storage | Bandwidth | Speed | Price | Buy |
|---|---|---|---|---|---|---|---|
| 20G KVM VPS | 2 cores | 1 GB | 20 GB SSD RAID-10 | 1 TB/mo | 1 Gbps | **$49.99/year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=44) |
| 40G KVM VPS | 3 cores | 2 GB | 40 GB SSD RAID-10 | 2 TB/mo | 1 Gbps | **$52.99/half-year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=45) |
| 80G KVM VPS | 4 cores | 4 GB | 80 GB SSD RAID-10 | 3 TB/mo | 1 Gbps | **$19.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=46) |
| 160G KVM VPS | 5 cores | 8 GB | 160 GB SSD RAID-10 | 4 TB/mo | 1 Gbps | **$39.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=47) |
| 320G KVM VPS | 6 cores | 16 GB | 320 GB SSD RAID-10 | 5 TB/mo | 1 Gbps | **$79.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=48) |
| 480G KVM VPS | 7 cores | 24 GB | 480 GB SSD RAID-10 | 6 TB/mo | 1 Gbps | **$119.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=49) |

### 🚀 CN2 GIA-E Plans (E-Commerce Tier — Most Popular)

These are the plans most people in technical communities are actually recommending. They include access to 13+ datacenters, CN2 GIA routing for China Telecom, AS9929 for China Unicom, and CMIN2 for China Mobile.

| Plan | vCPU | RAM | Storage | Bandwidth | Price | Buy |
|---|---|---|---|---|---|---|
| CN2 GIA-E 20G (1TB) | 2 cores | 1 GB | 20 GB SSD | 1 TB/mo | **$49.99/quarter** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=87) |
| CN2 GIA-E 40G (2TB) | 3 cores | 2 GB | 40 GB SSD | 2 TB/mo | **$89.99/quarter** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=88) |
| CN2 GIA-E 80G (3TB) | 4 cores | 4 GB | 80 GB SSD | 3 TB/mo | **$169.99/year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=89) |
| CN2 GIA-E 160G (5TB) | 5 cores | 8 GB | 160 GB SSD | 5 TB/mo | **$289.99/year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=90) |
| CN2 GIA-E 320G (8TB) | 6 cores | 16 GB | 320 GB SSD | 8 TB/mo | **$549.99/year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=91) |
| CN2 GIA-E 640G (10TB) | 7 cores | 32 GB | 640 GB SSD | 10 TB/mo | **$879.99/year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=92) |
| CN2 GIA-E 1280G (10TB) | 8 cores | 64 GB | 1280 GB SSD | 10 TB/mo | **$1599.99/year** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=93) |

### 🇭🇰 Hong Kong CN2 GIA Plans (Ultra Tier)

Lowest latency to mainland China. Equinix HK2/MEGA2 facilities. Single-digit millisecond ping to many Chinese cities. Priced at a premium — but for latency-sensitive workloads, there's no substitute.

| Plan | vCPU | RAM | Storage | Bandwidth | Price | Buy |
|---|---|---|---|---|---|---|
| HK CN2 GIA 40G | 2 cores | 2 GB | 40 GB SSD | 500 GB/mo | **$89.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=95) |
| HK CN2 GIA 80G | 4 cores | 4 GB | 80 GB SSD | 1 TB/mo | **$155.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=96) |

### 🇯🇵 Tokyo CN2 GIA Plans (Ultra Tier)

Equinix TY8 datacenter. CN2 GIA for China Telecom, 9929 for China Unicom, CMI for China Mobile. Second-lowest latency to mainland China after Hong Kong.

| Plan | vCPU | RAM | Storage | Bandwidth | Price | Buy |
|---|---|---|---|---|---|---|
| Tokyo CN2 GIA 40G | 2 cores | 2 GB | 40 GB SSD | 500 GB/mo | **$89.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=108) |
| Tokyo CN2 GIA 80G | 4 cores | 4 GB | 80 GB SSD | 1 TB/mo | **$155.99/month** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528&pid=109) |

### 🏷️ E-Commerce SLA Plans (DC5 — New in Late 2025)

The newest plan category from IT7 Networks. DC5 SLA datacenter in Los Angeles with 99.99% uptime guarantee, AMD CPU dedicated cores, NVMe RAID-10 SSD, and free IP changes every two weeks.

| Plan | vCPU | RAM | Storage | Bandwidth | Price | Buy |
|---|---|---|---|---|---|---|
| 20G SLA | 2 AMD cores | 1 GB ECC | 20 GB NVMe | 1 TB/mo | **$65.89/quarter** | [ Get This Plan](https://bwh81.net/aff.php?aff=77528) |
| 40G SLA | 3 AMD cores | 2 GB ECC | 40 GB NVMe | 2 TB/mo | Contact for pricing | [ See All Plans](https://bwh81.net/aff.php?aff=77528) |

> **Note:** Limited edition plans (MiniBox, BiggerBox Pro, MegaBox Pro, The Plan, SakuraBox, Tokyo Plan v2, etc.) are sold in flash sales and frequently sell out within hours. Check availability directly and act fast if you spot one — they typically offer 2–3x the value of regular plans at the same price point. 👉 [Check Current Availability](https://bwh81.net/aff.php?aff=77528)

---

## Current Promo Codes

IT7 Networks doesn't run aggressive sale events, but they do offer recurring discount codes. As of early 2026:

- **NODESEEK2026** — A newer code released in partnership with NodeSeek; percentage discount applies sitewide on regular plans
- **BWHCGLUKKB** — 6.77% recurring discount on all plans (note: some sources report this may have become inactive in late 2025; verify at checkout)
- **ireallyreadtheterms8** — 5.5% recurring discount, frequently mentioned in community forums

The important detail here: these codes apply to **renewals**, not just the first order. That's actually unusual in the hosting industry, and it adds up meaningfully over a multi-year subscription.

---

## What the Data Actually Shows

Real-world performance numbers that show up consistently across user reports and benchmark tests:

- CN2 GIA routes from China average around **120–160ms latency** with minimal packet loss, even during evening peak hours
- Page load times for typical static sites hosted on BandwagonHost VPS hover around **1.5 seconds** during peak periods
- Download speeds from servers to Chinese networks have been clocked at **30+ MB/s**
- AMD EPYC instances at the newer datacenters (DC9, HK3/HK8) show NVMe read/write speeds significantly above the older SAS-based configurations

The consistency is what the long-term users keep mentioning. Not "fastest I've ever seen" — but stable, predictable, and not degrading over months of use.

---

## Who Is This Actually For?

Let's be direct about the fit.

**IT7 Networks / BandwagonHost is a strong choice if you are:**

- A developer who knows their way around a Linux terminal and wants a VPS that doesn't need babysitting
- Running a website, application, or service that needs reliable connectivity to mainland China
- An individual or small business controlling hosting costs without wanting to sacrifice infrastructure quality
- Comfortable with a self-managed model (no cPanel hand-holding, no managed WordPress support)
- Someone who values transparent, consistent pricing over introductory rate games

**It's probably not the right fit if you are:**

- A non-technical user who needs managed hosting with phone support
- Expecting DDoS protection as a core feature (CN2 GIA's limited capacity means IP nullrouting during attacks)
- Needing a managed database, control panel like cPanel, or white-glove server setup

The self-managed model isn't a flaw — it's a design choice that keeps costs down and gives technically capable users full control. But it does mean you need to know what you're doing, or be willing to learn.

---

## The Honest Bottom Line

IT7 Networks has been doing one thing for 22+ years: building and maintaining hosting infrastructure that works. BandwagonHost, their consumer brand, has turned that into a VPS product that earns its reputation through performance rather than marketing.

The CN2 GIA network advantage is real. The AMD EPYC upgrades at key datacenters are meaningful. The pricing — especially at the entry level ($49.99/year for the basic plan, $49.99/quarter for the CN2 GIA-E entry) — is genuinely competitive when you consider what's under the hood.

If you've been sitting on the fence, the infrastructure updates across 2025 and early 2026 make this a better time than most to jump in.

👉 [Browse all current IT7 Networks / BandwagonHost plans and check live availability](https://bwh81.net/aff.php?aff=77528)

---

*Plan pricing and availability are accurate as of April 2026 based on publicly available information. Limited edition plans are subject to stock availability. Always verify current pricing at checkout.*
