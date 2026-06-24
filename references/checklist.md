# The Flow Checkup Rules

Use these to mark each flow Pass or Flag. When in doubt, Flag it. A false alarm costs a five-minute look. A missed broken flow costs months of lost sales.

---

## Check 1 - Default copy still live

Flag the flow if any of these are true:

- The email still says "We miss you!" or "Thanks for signing up!" with no brand voice, no product, no offer. That is Klaviyo's starter text.
- The design is the gray Klaviyo default box with a logo dropped in and nothing else.
- The from-name or subject line is still a placeholder like "Your Store" or "Newsletter."
- The flow has one email where there should clearly be three or four (a half-built flow someone never finished).

Why it costs money: a default email looks like spam to the reader and like a stranger to the inbox. It trains people to ignore you.

---

## Check 2 - Stale flow

Flag the flow if:

- It links to a product that is sold out or no longer exists.
- It uses a discount code that has expired or that the brand stopped honoring.
- It mentions a holiday, season, or sale that has already passed.
- The copy has not been edited in over 12 months on a brand that has changed its products or pricing since.

Why it costs money: a dead link or dead code is a customer who wanted to buy and could not. That is the most expensive kind of broken.

---

## Check 3 - Sends too often

Flag the flow if:

- Two emails in the same flow fire less than 24 hours apart with no new reason (not part of a planned cart push).
- The flow stacks on top of the regular campaign calendar so a person could get 2+ emails in one day.

Flag the whole account if:

- The brand sends to its full list 5 or more times a week.
- Open rates are sliding down month over month while send volume is flat or rising. That is the burnout signal.

Why it costs money: too much email lands you in spam. Once you are in spam, even your good emails stop getting seen. Less email often makes more money.

### Do NOT call overlap a problem on its own

Two live flows triggered by similar events (for example a native abandoned cart and a Triple Whale abandoned cart, or two browse flows) is NOT automatic over-sending. Brands run dual setups on purpose: server-side tracking catches abandons the native pixel misses, and the double-send is prevented by things the read-only API cannot see:

- **Smart Sending** - a time window that blocks a profile from getting two messages too close together.
- **Trigger / flow filters** - "skip if already in flow X," "only if not converted," etc.
- **Identity resolution / profile merging** - the same shopper is one profile, so dedup logic applies across flows.

You cannot read any of these over the API. So when you see similar live flows, do not say "this is over-sending." Say: "two flows trigger on similar events. Confirm Smart Sending, trigger filters, or identity resolution dedupe them. If they do, this is fine." Mark it **Verify**, not **Flag**. Only call it a real problem if the human confirms there is no dedup.

---

## Check 4 - No engagement gate

Flag the flow or campaign if:

- It sends to people who have not opened or clicked in 90+ days, with no separate handling for them.
- There is no win-back or sunset step that pulls dead contacts out of the main sends.

Why it costs money: inbox providers watch who ignores you. Keep mailing people who never open, and they start dumping your mail in spam for everyone, even your best customers.

---

## Check 5 - Missing flow

These five flows should exist on almost every store. If one is missing, Flag it.

1. **Welcome** - fires when someone joins the list.
2. **Abandoned cart** - fires when someone adds to cart and leaves.
3. **Browse** - fires when someone views a product and leaves.
4. **Post-purchase** - fires after someone buys (thank you, what to expect, next step).
5. **Win-back** - fires when a past buyer goes quiet.

Why it costs money: these flows catch people at the exact moment they are deciding. A missing flow is money you are leaving on the table every single day, on autopilot.

---

## Scoring

- **0 flags** = Keep.
- **Verify** = it looks off, but the reason might be a setting the API cannot see (Smart Sending, trigger filters, identity resolution). Ask the human to confirm before judging. Never score a Verify as a Fix or Kill until confirmed.
- **1 small flag** (like slightly stale copy) = Fix.
- **2+ flags, or any "default copy" or "dead link" flag** = Kill or rebuild.

Rank Fix and Kill items by how many people hit the flow and how much revenue it touches. Most traffic and most money goes to the top of the list.
