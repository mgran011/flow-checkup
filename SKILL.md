---
name: flow-checkup
description: Use when a Shopify/DTC brand wants to find dead, stale, or money-losing Klaviyo email flows. Pulls live flows from Klaviyo, checks them against a fix-list, and writes a plain-English "Dead Flow Report" that ranks what to fix first. Trigger phrases - "check my flows", "flow audit", "are my flows broken", "flow checkup", "dead flows".
---

# Flow Checkup

## What this does

It looks at your live Klaviyo flows and tells you which ones are quietly costing you money.

On most brands we look at, about 7 out of 10 have at least one flow that is broken, never finished, or still using the default Klaviyo copy from years ago. Those flows still "work," so nobody touches them. That is the trap. A flow that sends does not mean a flow that sells.

This skill finds those flows for you and hands you a short report that says: keep it, fix it, or turn it off.

## What you need first

- A Klaviyo account connected (read-only is fine). This skill never changes anything in Klaviyo. It only reads.
- If Klaviyo is not connected, tell the user and stop. Do not guess at flow data.

## The 5 things we check

Read `references/checklist.md` for the full rules. The short version:

1. **Default copy still live.** The flow is still using Klaviyo's out-of-the-box template text or design. This is the number one sign of a flow nobody finished.
2. **Stale flow.** The copy, offer, or products have not been touched in a long time. Old discount codes, dead product links, last year's promo.
3. **Sends too often.** The flow fires too many emails too close together, or the brand as a whole sends so much that it is burning out the list.
4. **No engagement gate.** The flow sends to people who have not opened or clicked in months. That hurts your inbox placement for everyone.
5. **Missing flow.** A core flow that should exist does not. (Welcome, abandoned cart, browse, post-purchase, win-back.)

## How to run it

Work through these steps in order. Do not skip ahead.

### Step 1 - Pull the flows

Get the live flow list and the basic stats for each one. See `references/klaviyo-pull.md` for the exact tools and fields to grab. Pull:

- Every flow, its name, and whether it is live or off.
- For each live flow: number of emails, send timing, open rate, click rate, and revenue if available.
- The brand's overall send volume and list size (for the over-sending check).

If a flow has no data yet, mark it "too new to judge" and move on.

### Step 2 - Score each flow

Run every flow through the 5 checks. For each check, mark it **Pass**, **Verify**, or **Flag**. Use the rules in `references/checklist.md`. Do not soften a real flag. If it is broken, say it is broken.

But know what you cannot see. This read-only connection cannot read Smart Sending windows, trigger or flow filters, or identity-resolution / profile-merge settings. Those are exactly the things that prevent double-sends across similar flows. So when two flows trigger on similar events, that is a **Verify**, not a Flag. Say "confirm these are deduped" instead of "this is over-sending." Never present a guess about something you cannot see as a fact.

### Step 3 - Sort into three buckets

- **Keep** - passes all checks, or only tiny issues. Leave it alone.
- **Fix** - works but is leaking money. Worth a rewrite or a setting change.
- **Kill or rebuild** - default copy, dead links, or doing harm. Turn it off or start over.

### Step 4 - Rank the fixes

Put the **Fix** and **Kill** items in order of money impact. The flows that touch the most people and the most revenue go first. A broken welcome flow beats a stale win-back every time, because more people hit it.

### Step 5 - Write the report

Use the template in `references/report-template.md`. Fill it in with the real data you pulled. Keep the writing simple. No jargon. A store owner with no email training should understand every line.

## Rules for the writing

- 8th grade reading level. Short sentences. Plain words.
- No fluff. Every line is either a finding or a fix.
- Always give the "why it costs money" in one sentence the owner can repeat to their team.
- Never invent numbers. If you did not pull it from Klaviyo, do not put it in the report.
- Do not change anything in Klaviyo. Read only. The report tells the human what to do.

## What "good" looks like

A finished Dead Flow Report is one page or less per flow bucket, ranks the fixes by money, and could be handed to a busy founder who reads it in two minutes and knows exactly what to fix Monday morning.
