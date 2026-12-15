# AEO skills by ChatFeatured

Which pages does ChatGPT cite when it recommends a competitor? What should you change first? These [Agent Skills](https://skills.sh) teach your agent how to answer those questions using [ChatFeatured](https://chatfeatured.com).

## Install

Run this in a terminal with Node.js installed:

```sh
npx skills add ChatFeatured/aeo-skills
```

Choose the skills you want, then select Claude Code, Codex, Cursor or another supported agent. To install just one, add `--skill competitor-brief`. Run `npx skills update` to check for updates.

## Connect your project

Installation adds instructions. For live answers and analytics, add `https://chatfeatured.com/api/mcp` as a remote HTTP server in your agent's MCP settings and sign in to ChatFeatured. Project data requires an active plan or trial. See the [connection guide](https://docs.chatfeatured.com/integrations/mcp) for setup by client. If you use the [Claude plugin](https://github.com/ChatFeatured/claude-plugin), it already includes these skills and the connector.

## Try it with ChatFeatured

| Skill | Ask your agent |
| --- | --- |
| [project-setup](skills/project-setup/SKILL.md) | Set up tracking for my site and show me the prompts before saving them. |
| [ai-visibility-report](skills/ai-visibility-report/SKILL.md) | Where did our visibility change most last month? |
| [competitor-brief](skills/competitor-brief/SKILL.md) | Which buying questions does Acme win on Perplexity? |
| [answer-deep-dive](skills/answer-deep-dive/SKILL.md) | Compare two answers to the same question. Why did only one mention us? |
| [content-gaps](skills/content-gaps/SKILL.md) | Which questions do competitors answer that our site misses? |
| [citation-outreach](skills/citation-outreach/SKILL.md) | Find a comparison page worth pitching and draft the email. |
| [article-pipeline](skills/article-pipeline/SKILL.md) | Draft an article for our biggest content gap. Stop before publishing. |
| [site-audit-triage](skills/site-audit-triage/SKILL.md) | Which issues in our latest site audit should engineering fix first? |
| [ai-traffic-attribution](skills/ai-traffic-attribution/SKILL.md) | Which AI platforms sent visitors who converted in the last 28 days? |

Example competitor brief (illustrative):

> For "best payroll software for contractors", 8 of 12 answers mentioned Acme and 3 mentioned us. Five cited Acme's contractor pricing table. Our pricing page only lists employee rates. Add the verified contractor rate and billing unit, then check the same prompt and models in four weeks.

## Feedback

This repo updates with ChatFeatured releases. [Open an issue](https://github.com/ChatFeatured/aeo-skills/issues) with the skill name and a redacted example. Direct edits to this mirror are overwritten. [MIT license](LICENSE).
