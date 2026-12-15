---
name: competitor-brief
description: "Explain where one competitor beats the brand in AI answers and why, with what to change. Use when the user asks about a specific competitor, why a rival shows up more in ChatGPT or Perplexity, or how to win prompts a competitor owns."
---

# Competitor brief

## Steps

1. **Find the project and the competitor.** `get_context` for the project, with `project` set to the one the user named. `competitors_read` (operation `competitors.list`) shows the tracked competitors; if the one the user named isn't tracked, offer to add it with `save_competitors`.
2. **Their position.** `get_brief` (30d) for their visibility and rank next to the brand's.
3. **Where they win.** `query_visibility` for 30 days with `groupBy: ["competitor", "model"]` (by platform) and `["prompt", "competitor"]` (by prompt). Find the prompts and platforms where they're mentioned and the brand isn't.
4. **Why.** For two or three of those prompts, `get_answers` with the `promptId`, then read one or two answers in full (`get_answers` with `answerId`): what the answer says about them, and which pages it cites.

## Writing the brief

- Their visibility and rank against the brand's, with the sample behind each number.
- The prompts and platforms where they lead, with the gap in points.
- What the answers cite for them: their own pages, reviews, comparison articles, directories.
- Two concrete things the brand could change, each tied to a prompt. Content ideas go to the content-gaps skill; don't start writing articles from here.
