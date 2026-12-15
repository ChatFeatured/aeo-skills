---
name: ai-visibility-report
description: "Report how a brand shows up in AI answers (ChatGPT, Perplexity, Gemini, Claude, Google AI and others) for a period, with what changed and what to do next. Use for \"how are we doing in AI search\", weekly or monthly visibility reports, share of voice, and citation questions. Works as a scheduled task for a Monday report. Not for website health (use site-audit-triage) or writing content (use content-gaps)."
---

# AI visibility report

## Steps

1. **Find the project.** If the user named one, call `get_context` with `project` set to that name or domain. Otherwise `get_context` lists the projects you can reach: use the only one, or ask which.
2. **Read the brief.** `get_brief` with `dateRange` 7d for a weekly report, 30d for a monthly one. One call returns visibility with its `sampleSize`, mentions, citations, each AI platform, the competitor ranking, the prompts that moved, the most cited domains, and prompts added or paused in the period.
3. **See what changed.** `get_changes` with `since` set to the start of the period: prompts that moved, competitors that gained, citations won and lost.
4. **Go deeper only where something moved.** `query_visibility` with the ids the brief gave: `groupBy: ["date"]` for when a drop happened, `["prompt", "competitor"]` for where a competitor wins, the `cited_urls` preset for which pages get cited. Use `query_sql` for anything else, after `explain: true` for the schema.
5. **Pick the next steps.** `get_recommendations` gives one ranked list; take the top two or three.

## Writing the report

- Lead with visibility and its change, then the one change that matters most.
- Then platforms (where the brand is strong and weak), competitors (who leads and by how much), citations (which sites AI trusts where the brand is missing), and the next steps.
- Give numbers as returned. When a platform has `thinSample`, or a visibility range (`visibilityLow` to `visibilityHigh`) is wide, say the number rests on few answers instead of calling it a trend.
- Before explaining a drop, check the brief's tracking section: prompts added or paused move the numbers on their own.
- If the period has no data, say so and suggest checking that prompts are being tracked.

## On a schedule

In Cowork, set this up as a weekly scheduled task ("every Monday at 9, write my AI visibility report"). Each run reads the last 7 days, so reports line up week to week.
