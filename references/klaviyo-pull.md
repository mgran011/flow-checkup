# How to pull the data from Klaviyo

This skill only reads from Klaviyo. It never edits or sends anything.

If you do not have Klaviyo tools available, stop and tell the user to connect their Klaviyo account (read-only key is fine).

## Tools you will use

These come from the Klaviyo connection. Load them first if they are not already available (search "klaviyo").

| Tool | What it gives you |
|------|-------------------|
| `klaviyo_get_account_details` | Account name, so the report is labeled right. |
| `klaviyo_get_flows` | The list of all flows: name, status (live/draft/paused), created date, updated date, trigger type. |
| `klaviyo_get_flow` | One flow in detail. |
| `klaviyo_get_flow_report` | Performance for flows: opens, clicks, revenue. |
| `klaviyo_get_lists` | List sizes, for the over-sending check. |
| `klaviyo_get_segments` | Whether an engaged segment exists. |
| `klaviyo_get_campaigns` | Regular (non-flow) sends, to judge total send volume. |

## Step-by-step pull

1. **Account name.** Call `klaviyo_get_account_details`. Save the brand name for the report header.

2. **All flows.** Call `klaviyo_get_flows` with fields `name, status, created, updated, trigger_type` and no filters. This is your master list.
   - Note the `status`. Only `live` flows can cost money right now. `draft` and `paused` flows are findings too (a half-built flow that was never turned on).
   - Note the `updated` date. If a flow has not been updated in over 12 months, that feeds Check 2 (stale).
   - Note the `trigger_type`. Use it to figure out which of the 5 core flows exist (Check 5).

3. **Performance.** Call `klaviyo_get_flow_report` to get opens, clicks, and revenue per flow. Use this to:
   - Rank fixes by money (Step 4 of the main skill).
   - Spot dead flows that send but earn almost nothing.

4. **List size and send volume.** Call `klaviyo_get_lists` for the main list size. Call `klaviyo_get_campaigns` (channel email) to see how often the brand sends to the whole list. This feeds Check 3 (sends too often).

5. **Engaged segment.** Call `klaviyo_get_segments` and look for a segment based on recent opens or clicks (often named "Engaged" or "30/60/90 day"). If none exists, that feeds Check 4 (no engagement gate).

## If a tool will not return something

- The MCP connection is read-only. It cannot read the actual email body text or design in every case. When you cannot see the copy directly, judge "default copy" and "stale" using what you can see: the updated date, the flow name, the number of emails, and the revenue. A live flow not updated in over a year with near-zero revenue is almost always dead. Flag it and say in the report that a human should open it to confirm.
- It also cannot read **Smart Sending windows, trigger filters, flow filters, or identity-resolution / profile-merge settings**. These are what stop a shopper from getting two similar flows at once. So never claim "over-sending" or "overlap" from the flow list alone. Mark similar flows **Verify** and ask the human to confirm the dedup.
- Never make up open rates, revenue, or dates. If you did not pull it, leave it out and say so.

## Important

Read only. Do not call any Klaviyo tool that creates, updates, or sends. The whole point of this report is to tell a human what to do. The human makes the changes.
