---
name: article-pipeline
description: "Take article ideas through writing, review, edits and publishing in ChatFeatured. Use when the user wants to write an article, check on drafts, edit an article's text, or publish to WordPress, Webflow, Ghost, Framer, HubSpot, Sanity, Wix, Duda or the ChatFeatured CMS."
---

# Article pipeline

## Steps

1. **Start writing.** `write_articles` with the idea ids. Each article uses one from the plan's monthly allowance, so say how many it will use and get a yes first. It returns a job per article.
2. **Wait.** `wait_for_job` with the job ids; each call waits up to 50 seconds, so call it again while they run. Writing takes 2 to 5 minutes. If the user doesn't want to wait, tell them to come back later; the drafts stay in review.
3. **Review.** `get_article` returns the outline; read only the sections you need with `sectionId`. Summarize or quote it for the user.
4. **Edit.** `edit_article` with the `revision` you read: replace exact text, insert, or rewrite whole sections. Leave the rest alone. If it answers `revision_conflict`, someone changed the article; its details have the changed sections, so re-target your edit and send the new revision.
5. **Featured image.** Pick one from the project's image library (`images_read`, operation `images.list`) or a stock photo (`images_read`, operation `images.stock.search`, then `images_write`, operation `images.create`), and set it with `articles_write`, operation `articles.update`, field `featuredImage`.
6. **Publish, only when the user confirms.** `integrations_read` (operation `integrations.list`) shows the connected sites; if there are several, ask which. `publish_article` publishes now, or later with `publishAt`. If they published it themselves, `publish_article` can record the URL instead.

## Boundaries

- Writing spends the allowance and publishing changes their public site: both need the user's explicit yes in this conversation.
- A published article is locked; the error says to reopen it before editing. Reopening keeps the live copy up until it's published again.
- If no site is connected, finish the draft and tell the user to connect their CMS under **Integrations** in the ChatFeatured dashboard; the credentials go in there, not in the chat.
