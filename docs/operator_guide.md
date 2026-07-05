# VendReckoning Pro — Operator Guide

<!-- last updated: march something, 2026. Kofi said to put a real date here, I will do it tomorrow -->
<!-- TODO: add screenshots. JIRA-1142. been saying this for 6 weeks -->

> **Version:** 2.3.1 (or 2.3.2? check with Renata, she merged the hotfix on friday)
> **Audience:** Route operators, route supervisors, anyone who's ever lost a Thursday afternoon to a spreadsheet

---

## Before You Start

You need:
- VendReckoning Pro account (ask your admin, or email support@vendreck.io — we actually respond)
- A DEX-capable handheld or the USB cable from your audit device
- At least one route configured in the system
- Coffee. Seriously.

If you're still on the old CSV import workflow from v1.x — stop. That path is deprecated and honestly it was always kind of broken. Lo siento. Use DEX now.

---

## 1. Importing DEX Data

### 1.1 What is DEX

DEX (Data Exchange) is the industry-standard protocol that lets your vending machine talk to your audit device. When you walk your route and plug in at each machine, the device pulls sales totals, cash-in, product counts, error logs — all of it. VendReckoning ingests that file and does the rest.

<!-- this explanation is probably too basic. but then again Marcus couldn't figure it out at the Louisville demo so maybe not -->

### 1.2 Connecting Your Audit Device

1. Plug your device into the USB port on your PC or Mac
2. Navigate to **Routes → Import → DEX Upload**
3. The system will look for your device automatically. If it doesn't find it within about 10 seconds, click **Scan Again**

> ⚠️ **Windows users:** You may need to install the driver manually. See `docs/driver_install_windows.md`. I know, it's annoying. это не моя вина, Windows просто такой.

4. Select your route from the dropdown — this matters, don't skip it
5. Click **Begin Import**

Import typically takes 30–90 seconds depending on how many machines are on the route and how old your laptop is.

### 1.3 Wireless / Cloud DEX (Beta)

Some newer machines (Crane, USI 3000-series, some Naturals 2 Go units) support wireless DEX polling. If your account has this feature enabled, go to **Settings → Integrations → Wireless Poll** and add your machine MAC addresses.

<!-- TODO: this feature is actually half-broken for Crane units as of 2.3.1. see CR-2291. Priya is on it but no ETA. don't document the Crane stuff too prominently -->

Wireless polling runs on a schedule you define. Default is every 6 hours. You can also trigger a manual poll anytime.

### 1.4 Troubleshooting Import Errors

| Error | What it means | What to do |
|---|---|---|
| `DEX_PARSE_FAIL` | File is corrupted or wrong format | Re-pull from device, try again |
| `ROUTE_MISMATCH` | Machine ID not found in selected route | Check that machine is assigned to this route |
| `DUPLICATE_AUDIT` | You already imported this audit period | Safe to ignore, or use **Force Re-import** |
| `CLOCK_SKEW > 15m` | Machine clock is off | Note it, fix machine clock on next visit |

If you get `AUTH_TOKEN_EXPIRED` just log out and back in. 我知道这很烦, but the session tokens are only 8 hours right now. That's changing in v2.4.

---

## 2. The Margin Dashboard

### 2.1 Getting There

**Dashboard → Route Performance → Margin View**

Or click the little speedometer icon on the left nav. The icon is slightly wrong but Theo says redesigning it is "low priority." sure.

### 2.2 Reading the Dashboard

The margin dashboard shows you gross margin by machine, by route, and by product category. The default view is the last 30 days — change that in the top-right date picker.

**Columns you care about:**

- **Gross Sales** — total vended value at retail price
- **COGS** — what you actually paid for the product (pulled from your cost entries, see section 3)
- **Gross Margin $** — Sales minus COGS
- **Gross Margin %** — (Gross Margin / Gross Sales) × 100
- **Turns** — how many times per week the machine's capacity turns over on average
- **Cash Variance** — difference between expected cash and what the cash box actually had. should be close to zero. if it's not, you have a problem.

<!-- note: Cash Variance is the thing operators care most about in demos. make sure this section is clear. todo: expand with example -->

### 2.3 Color Coding

The dashboard uses a simple traffic light system:

- 🟢 **Green** — margin ≥ your target (set in Settings → Business Rules)
- 🟡 **Yellow** — within 5 points below target
- 🔴 **Red** — more than 5 points below target, or negative margin

Default target is 35% gross margin. That's a starting point, not a rule. Adjust it to match your actual business. If you're doing hospital accounts you can probably set it higher. Gas station accounts, maybe lower. Ask someone who knows your market. No me preguntes a mí.

### 2.4 Drilling Down

Click any machine row to open the detail view. You'll see:

- Sales by product (and by day if you have wireless)
- The last 5 audit imports for this machine
- Margin trend chart
- A "Compare to Similar Machines" button — this compares against other machines on the same route type. useful for benchmarking. Marlena on the beta team loved this feature.

---

## 3. Setting Up Cost Data

The dashboard is useless without accurate COGS. Two ways to get cost data in:

### 3.1 Manual Cost Entry

**Products → Cost Catalog → Add/Edit**

Enter your cost per unit for each product. VendReckoning applies the cost to every sale of that product across all machines. Simple.

<!-- TODO: explain that costs are effective-dated. if you negotiated a better price from Vistar in January, you can backdate it and the old margins recalculate. this is actually really cool and nobody knows it exists because I never documented it properly. see ticket #441 -->

### 3.2 Distributor Invoice Import

If you're on a plan with the invoice integration (Pro tier and above), you can forward your Vistar, McLane, or Eby-Brown invoices to **invoices@import.vendreck.io** and the system will parse them and update your cost catalog automatically.

This works about 85% of the time. The other 15% is usually formatting weirdness on the invoice. You'll get an email if the parse fails.

---

## 4. Underperformer Alerts

### 4.1 How Alerts Work

VendReckoning watches your machines after every DEX import and flags anything that crosses a threshold. Alerts show up in:

- The **Alerts** panel on your main dashboard (bell icon)
- Email (if you have notifications enabled — check Settings → Notifications)
- SMS if you're on the plan that includes it

### 4.2 Alert Types

**MARGIN_BELOW_THRESHOLD**
The machine's gross margin for the current period dropped below your target. Could be pricing, could be cost changes, could be someone's been stealing product. Could be you're selling too many cheap items.

**STALE_MACHINE**
No audit data received in more than X days (configurable, default 14). Either the machine hasn't been visited or the DEX pull failed silently.

**HIGH_CASH_VARIANCE**
Cash variance is outside acceptable range. The default trigger is ±$15. This is the one that usually means something is wrong wrong.

**LOW_TURNS**
Machine is moving product slowly. Might be the wrong planogram, wrong location, or just a bad account. Sometimes it's seasonal. Use your judgment.

**NEGATIVE_MARGIN**
You are losing money on this machine. This should be rare. If it's persistent, the machine needs a price review or a planogram overhaul or you need to have a hard conversation with the account.

<!-- Dmitri asked if we should add SHRINK_ANOMALY as an alert type. maybe in v3. the math gets complicated because DEX doesn't reliably track physical inventory. not documenting something that doesn't exist yet -->

### 4.3 Acting on an Alert

Click the alert to open it. You'll see:

1. Which machine, which route
2. What the current metric is vs. the threshold
3. A suggested action (these are generic, use your brain)
4. A notes field — write in what you actually did
5. A **Resolve** button

Resolving an alert doesn't fix the problem, it just acknowledges that you've seen it and done something. The system will re-fire the alert on the next import if the condition persists.

> You can also bulk-resolve alerts by route. This is for operators who have a lot of accounts and need to clear the queue after a route refresh. Don't use bulk-resolve to ignore problems. I mean — I can't stop you, but don't.

### 4.4 Snoozing Alerts

If you know a machine is temporarily low (machine was down for repairs, you're switching planograms, account is closed for a holiday) you can snooze an alert for up to 30 days.

**Alert → ⋮ menu → Snooze**

Snoozed alerts still appear in your history. Your supervisor can see them too if they have account access. Just so you know.

---

## 5. Reports

Quick reference for the reports operators use most:

| Report | Where to find it | Good for |
|---|---|---|
| Route Margin Summary | Reports → Route Performance | Weekly review |
| Machine Profitability | Reports → By Machine | Finding your dogs |
| Product Movement | Reports → Inventory → Velocity | Planogram decisions |
| Cash Variance Log | Reports → Financial → Variance | Investigating shrink |
| Alert History | Reports → Alerts | Accountability |

All reports export to Excel and PDF. The Excel export preserves formulas in some columns — don't overwrite them and then complain that the numbers changed.

---

## 6. Tips From People Who Actually Use This

A few things we learned from the beta operators (gracias, Louisville and Columbus teams):

- **Run your import the same day as your route.** The longer you wait, the more out-of-sync your data gets and the harder it is to remember what actually happened at the machine.
- **Set your margin targets by route type, not one global number.** Hospital ≠ factory floor ≠ college campus.
- **Look at Turns alongside Margin.** A machine with 40% margin but 0.5 turns per week might be less valuable than one at 30% margin turning 3x a week.
- **The variance log is your friend.** Seriously. Operators who check it weekly catch problems operators who ignore it never see coming.

---

## 7. Getting Help

- In-app chat: click the ? in the lower right
- Email: support@vendreck.io
- The knowledge base has some stuff in it: help.vendreck.io
- If something is on fire: call Renata directly. Her number is in the account portal under your CSM contact.

<!-- man I should really flesh out section 5 more. the reports section is embarrassingly thin. adding to the pile of things I owe the docs before launch. Kofi is going to yell at me -->

---

*VendReckoning Pro — stop running your empire out of a notebook*