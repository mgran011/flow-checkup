# Flow Checkup

A free Claude skill that finds the dead, stale, and money-losing email flows in your Klaviyo account, then writes you a plain-English report on what to fix first.

On most brands we audit, about 7 out of 10 have at least one flow that is broken, half-built, or still running the default Klaviyo copy from years ago. They still send, so nobody touches them. This skill finds them in minutes.

## What it does

1. Reads your live Klaviyo flows (read-only, it never changes anything).
2. Checks each flow for 5 problems: default copy, stale content, over-sending, no engagement gate, and missing core flows.
3. Hands you a one-page "Dead Flow Report" that ranks the fixes by money.

## What you need

- Claude Code (or Claude Desktop with skills).
- A Klaviyo account connected over MCP. A read-only key works and is safer.

## Install

1. Drop the `flow-checkup` folder into your skills directory:
   - Claude Code: `.claude/skills/flow-checkup/` in your project, or `~/.claude/skills/flow-checkup/` for all projects.
2. Connect Klaviyo (read-only). If you do not have it set up, the skill will tell you what is missing.
3. In Claude, say: **"run a flow checkup on my Klaviyo account."**

That is it. Claude pulls your flows and writes the report.

## What is inside

- `SKILL.md` - the instructions Claude follows.
- `references/checklist.md` - the 5 checks and exactly how each one is scored.
- `references/klaviyo-pull.md` - which Klaviyo tools it reads and what data it grabs.
- `references/report-template.md` - the shape of the report you get back.

## Safety

Read only. The skill never sends, edits, or deletes anything in Klaviyo. It tells a human what to do. The human makes the changes.

---

Built by Rev Scale. Want us to fix the dead flows for you instead of doing it yourself? [link]
