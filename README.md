# RackNerd How to Upgrade: Step-by-Step Guide for Beginners, Only ~1 Minute of Downtime

You've been running your RackNerd VPS for a while, and things are going fine — until they're not. The site gets slower, the memory maxes out every other day, and you keep getting those "disk almost full" warnings. You know you need to upgrade, but you're not sure exactly how it works at RackNerd.

Good news: upgrading a RackNerd VPS is actually pretty painless. This guide is written for people who don't want a lecture on server architecture — just a clear answer to "how do I get more RAM / storage / CPU on my RackNerd VPS?"

Let's walk through it from scratch.

---

## First, What Kind of "Upgrade" Are We Talking About?

Before you do anything, it helps to know that RackNerd handles upgrades in two different ways:

**1. Plan upgrade** — You move from your current plan to the next tier up. For example, going from the 1 GB RAM KVM VPS to the 2 GB RAM plan. This is the most common scenario.

**2. "À la carte" resource upgrade** — You ask to increase individual resources: just more RAM, just more disk space, or just more bandwidth, without switching plans entirely. This isn't available as a self-serve option in the client area — you need to contact the sales team.

For most beginners, a plan upgrade is what they actually need.

---

## Why Would You Need to Upgrade in the First Place?

Here are the signs that it's time:

- Your website is loading slowly even with no traffic spikes
- `top` or `htop` shows your RAM hovering near 100% constantly
- You're running out of disk space and can't install new software
- Your VPS is hitting CPU limits during normal operation
- You're scaling up a project and the current plan just doesn't fit anymore

None of these are emergencies — they're just growth. And upgrading is designed for exactly this.

---

## How RackNerd Upgrades Work: The Basics

Here's what most people want to know: **will I lose my data?** The short answer is no — if everything goes smoothly with an in-place upgrade.

RackNerd performs **in-place upgrades** whenever the host node has available resources. This means your existing data, configs, and settings stay intact. The only disruption is a brief reboot — typically about one minute of downtime.

If the current node doesn't have enough spare resources for an in-place upgrade, RackNerd's support team will discuss migration options with you. Either way, they handle the heavy lifting.

👉 [Check available RackNerd VPS plans and start your upgrade](https://my.racknerd.com/aff.php?aff=16470)

---

## Step-by-Step: How to Upgrade Your RackNerd VPS

### Step 1: Log Into the Client Area

Go to the RackNerd client portal and log in with your account credentials. This is the WHMCS-based billing and account management dashboard where all your services live.

### Step 2: Navigate to Your Service

Once logged in, click on **"Services"** → **"My Services"**. Find the VPS you want to upgrade and click on it to open the service detail page.

### Step 3: Look for the Upgrade Option

On the service detail page, look for an **"Upgrade/Downgrade"** button or link. Shared hosting and reseller hosting plans have a self-serve upgrade option directly in the client area. For VPS plans, this button may or may not appear depending on your specific plan and node configuration.

### Step 4: If Self-Serve Isn't Available — Open a Support Ticket

This is actually the most reliable path for VPS upgrades at RackNerd. Open a ticket with the **Sales department** (not Technical Support) and tell them:

- Which VPS service you want to upgrade (include the service ID or IP)
- Which plan you want to move to, or what resource increase you're looking for
- Whether you have time-sensitive data you want to preserve

The support team is available 24/7. Based on community reports, response times are often well under an hour.

### Step 5: Pay the Prorated Difference (If Applicable)

If you're upgrading mid-billing cycle, RackNerd will typically calculate a prorated cost for the remaining time in your billing period. This is usually a small amount. The sales team will walk you through the payment steps before making any changes.

### Step 6: The Reboot

Once the upgrade is processed on the backend, your VPS will need a brief reboot — about one minute — for the new resources to take effect. Your data remains untouched.

### Step 7: After the Reboot — Expand Your Disk Partition (If Needed)

This is the step most guides skip, and it trips up a lot of people. After a disk space upgrade, your VPS may not automatically recognize the new space at the OS level. You'll need to expand the root partition manually.

The quick way: if you don't have critical data to worry about, just **reinstall the OS** via the SolusVM control panel at `nerdvm.racknerd.com`. After reinstallation, the full upgraded disk space will be available automatically.

The manual way: log into SolusVM and reboot (use the panel's reboot button, not an OS-level reboot), then use `fdisk` in SSH to restructure the partition layout. This is a bit more involved — RackNerd has a detailed blog guide on this exact process if you're comfortable with Linux commands. Make sure to back up your data first.

---

## Common Mistakes Beginners Make

**Rebooting from the OS instead of SolusVM.** After a disk upgrade, you need to reboot via the SolusVM control panel so the hypervisor recognizes the new disk allocation. A normal `sudo reboot` won't do it.

**Assuming the upgrade is instant.** Plan upgrades generally go through pretty fast, but submitting a ticket and waiting for a human to process it means you should plan for it to happen within a few hours, not seconds.

**Confusing "upgrade" with "migration."** If you bought a special deal VPS and now want to switch to a completely different promo plan, that's usually not a simple upgrade — it's more of a migration. RackNerd handles these on a case-by-case basis.

**Not backing up before touching partitions.** If you're doing the manual disk expansion, please back up first. Partition operations can go wrong.

---

## What Plans Can You Upgrade To?

Here's a full overview of the KVM VPS and AMD Ryzen VPS plans currently available at RackNerd, so you can see where you're headed:

### KVM VPS Plans (Intel Xeon, RAID-10 SSD)

| Plan | vCPU | SSD Storage | Bandwidth | IPv4 | Price | Order |
|------|------|-------------|-----------|------|-------|-------|
| 512 MB RAM | 1 vCore | 30 GB RAID-10 SSD | 500 GB @ 1Gbps | 1 IP | $22.99/year |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=1&aff=16470) |
| 1 GB RAM | 2 vCores | 50 GB RAID-10 SSD | 1 TB @ 1Gbps | 1 IP | $17.99/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=20&aff=16470) |
| 2 GB RAM | 3 vCores | 75 GB RAID-10 SSD | 2 TB @ 1Gbps | 1 IP | $20.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=21&aff=16470) |
| 4 GB RAM | 4 vCores | 130 GB RAID-10 SSD | 3 TB @ 1Gbps | 1 IP | $24.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=22&aff=16470) |
| 6 GB RAM | 5 vCores | 170 GB RAID-10 SSD | 4 TB @ 1Gbps | 1 IP | $27.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=23&aff=16470) |
| 8 GB RAM | 6 vCores | 220 GB RAID-10 SSD | 5 TB @ 1Gbps | 2 IPs | $36.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=24&aff=16470) |
| 12 GB RAM | 7 vCores | 300 GB RAID-10 SSD | 6 TB @ 1Gbps | 2 IPs | $55.99/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=25&aff=16470) |

### AMD Ryzen VPS Plans (Ryzen 3900X, Pure NVMe)

| Plan | vCPU | NVMe Storage | Bandwidth | IPv4 | Price | Order |
|------|------|--------------|-----------|------|-------|-------|
| 512 MB RAM | 1 vCore | 10 GB NVMe | 500 GB @ 1Gbps | 1 IP | $22.99/year |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=500&aff=16470) |
| 1 GB RAM | 1 vCore | 15 GB NVMe | 1 TB @ 1Gbps | 1 IP | $17.99/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=501&aff=16470) |
| 2 GB RAM | 2 vCores | 20 GB NVMe | 2 TB @ 1Gbps | 1 IP | $20.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=502&aff=16470) |
| 4 GB RAM | 2 vCores | 30 GB NVMe | 3 TB @ 1Gbps | 1 IP | $24.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=503&aff=16470) |
| 6 GB RAM | 3 vCores | 45 GB NVMe | 4 TB @ 1Gbps | 1 IP | $27.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=504&aff=16470) |
| 8 GB RAM | 3 vCores | 75 GB NVMe | 5 TB @ 1Gbps | 2 IPs | $36.59/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=505&aff=16470) |
| 12 GB RAM | 4 vCores | 90 GB NVMe | 6 TB @ 1Gbps | 2 IPs | $55.99/month |  [Order Now](https://my.racknerd.com/cart.php?a=add&pid=506&aff=16470) |

If you're not sure which plan to pick for your upgrade target, the general rule is: go one tier up from where you are and see how that handles things. You can always upgrade again later.

---

## KVM vs. Ryzen: Which One to Upgrade Into?

If you're already on a KVM plan and considering jumping to Ryzen (or vice versa), here's the quick breakdown:

The **KVM VPS** lineup uses Intel Xeon processors with RAID-10 SSD storage. It's the more established option, widely compatible, and covers locations across all of RackNerd's 20+ data centers.

The **AMD Ryzen VPS** lineup runs on Ryzen 3900X chips with pure NVMe storage, which means noticeably faster disk I/O — over 1 GB/s speeds. If your workload is disk-heavy (databases, high-traffic WordPress, media servers), the Ryzen line is worth looking at.

Both product lines are available at identical price points across equivalent RAM tiers, so the choice is mostly about CPU architecture and storage type preference.

👉 [Browse all RackNerd VPS options and pick your upgrade](https://my.racknerd.com/aff.php?aff=16470)

---

## Can You Downgrade Instead?

Officially, RackNerd sells its promotional plans at very competitive rates and typically does not process downgrades or exchange unused services for credits. The upgrade path is one direction: up. If you bought an annual plan and want to go smaller, your best option is usually to wait until renewal and pick a different plan then.

---

## Final Word

The whole RackNerd upgrade process is genuinely not that scary. You submit a ticket, the team handles the backend work, your VPS reboots for about a minute, and you're running on better hardware. The only manual step is expanding your disk partition afterward, and even that has a quick shortcut if you're okay with an OS reinstall.

If you're hitting resource limits right now and need more headroom, don't overthink it. Check which plan is a tier above yours, open a ticket with the sales department, and you'll typically be sorted out within the same day.

👉 [Get started — view RackNerd VPS plans here](https://my.racknerd.com/aff.php?aff=16470)
