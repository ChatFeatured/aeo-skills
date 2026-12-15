---
name: content-gaps
description: "Find the prompts where competitors get mentioned in AI answers and the brand doesn't, and turn the best ones into article ideas. Use when the user wants content that improves AI visibility, asks what to write next, or wants to fill citation gaps. Hand off to article-pipeline to write and publish."
---

# Content gaps

## Steps

1. **Find the project.** `get_context`, with `project` set to the one the user named.
2. **Find the gaps.** `query_visibility` for 30 days, `groupBy: ["prompt"]`, then `["prompt", "competitor"]`. A gap is a prompt where the brand has 0% visibility and competitors are mentioned often. `get_recommendations` lists the content gaps ChatFeatured has already found; use those first.
3. **Check what's already covered.** `articles_read` (operation `articles.list`) for published and in-progress articles, so you don't propose a duplicate.
4. **See what wins.** For each top gap, `get_answers` with its `promptId` lists the answers; `get_answers` with an `answerId` shows one answer with the pages it cites. Read two or three. The idea should beat those pages.
5. **Propose ideas.** For the top three: a title, the angle, the prompt it targets, and the pages it has to beat. Show them to the user.
6. **Save the ones they pick** with `save_articles` as ideas. Don't set `write` unless the user asks to start writing: writing uses the plan's monthly article allowance.

## Boundaries

- Ask before saving, and never start writing without the user saying so.
- Gaps on a platform with a thin sample may be noise; prefer gaps that show up on several platforms.
