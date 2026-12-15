---
name: ai-traffic-attribution
description: "Compare ChatFeatured visibility with AI referral sessions and conversions. Use when the user asks whether AI mentions are bringing visitors, signups or sales."
---

# AI traffic attribution

1. Use `get_context` to resolve the project. Call `web_analytics_read` (operation `webAnalytics.report`) with `input` containing `projectId` and `period` (7d, 28d or 90d, default 28d). If the provider is disconnected or has no data, explain what is missing and stop. Missing traffic is not zero traffic.
2. Report the provider, dates, AI sessions out of total sessions, and AI conversions from the overview. Show which platforms contributed most using `aiPlatforms`. Check provider limits before interpreting zeros. Fathom reports conversions for the whole period only. Databuddy reports visitors instead of sessions and cannot attribute conversions. Label those counts as visitors and conversions as unavailable. If tracking isn't configured, label conversions unavailable. Don't infer purchases from generic conversion events.
3. For a trend, use the last two equal blocks of complete days inside the report, excluding today. Sum daily AI sessions for each block and include daily conversion totals only for GA4 or Plausible with tracking enabled. For Databuddy compare average daily AI visitors, not sums of unique visitors. If days are missing, flag the gap rather than filling it with zeros. Call `query_visibility` for each block with `startDate` and `endDate` under `filters` in UTC and `metrics: ["visibility"]`. Use the overall summary and show mentionRuns for each period.
4. Show the two windows side by side, visibility change in percentage points and referral changes in counts. Flag thin samples and tracking gaps. Give one follow-up check based on the largest change. Referrers can be missing, and a visit cannot be tied to a particular answer from these reports.
