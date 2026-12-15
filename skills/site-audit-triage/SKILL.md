---
name: site-audit-triage
description: "Turn a site audit into a short, ordered list of fixes that help AI assistants read and cite the website. Use for website health, technical AEO, llms.txt, structured data, thin content, or \"why don't AI answers cite our pages\". Not for visibility numbers (use ai-visibility-report)."
---

# Site audit triage

## Steps

1. **Find the project.** `get_context`, with `project` set to the one the user named.
2. **Overview.** `website_read`: operation `sites.list` for the site, then `issues.list` for open issues and `pages.list` for page scores (lowest first).
3. **Rank the fixes.** Site-wide problems first (llms.txt, robots, structured data), then the lowest-scoring pages that AI answers cite or that target tracked prompts. `get_recommendations` already ranks audit fixes alongside other work.
4. **Explain each fix** in a sentence: what's wrong, on which pages, and what to change. Quote the check's details rather than guessing.
5. **Check the fixes.** For site-wide fixes (robots.txt, sitemap, llms.txt, HTTPS), `website_write` (operation `siteAudits.start`) re-runs the site checks and is free. For page fixes, `website_write` (operation `pageAudits.start`) re-audits those pages at one page audit credit each; say how many credits before starting.

## Boundaries

- Report what the audit found; don't invent issues it didn't flag.
- If the site hasn't been audited, say so and offer to start a site audit (free), then page audits for the pages that matter (one credit each).
