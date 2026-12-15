---
name: project-setup
description: "Set up a new brand in ChatFeatured from its website: create the project, review the brand book and topics it drafts, pick prompts to track, and start a trial. Use when the user wants to start tracking a brand or a client's site, or is new to ChatFeatured."
---

# Project setup

## Steps

1. **Create the project.** `projects_write` (operation `projects.create`) with the website's domain. Setup starts as a job: it reads the website, writes a brand book and proposes topics with sample prompts. Follow it with `wait_for_job`.
2. **Review the brand book.** `projects_read` (operation `setup.get`) shows where setup is and what it wrote, with `next`, the step to take now. Show the user the description, category and competitors it found, and confirm with `projects_write` (operation `setup.confirmBrandBook`), passing any changes.
3. **Review the topics.** Show the topics and their sample prompts. Add or remove topics (`setup.addTopic`, `setup.removeTopic`), then confirm them (`setup.confirmTopics`).
4. **Pick prompts.** Suggested prompts are in `prompts_read` (operation `suggestedPrompts.list`). Help the user pick 10 to 25 that match how their buyers ask, then track them with `save_prompts`. Each tracked prompt uses a prompt slot per country.
5. **Start the plan.** If a call answers `plan_required`, use `connect` with `to: "checkout"`, the organization id and a plan from `organization_read` (operation `billing.get`). Give the user the link: a person enters the card in the browser, and the first plan starts with a free trial. `wait_for_job` tells you when it's done.

## Boundaries

- Don't track prompts or start checkout without the user's yes.
- The first numbers arrive after the first daily run; say so rather than reporting an empty brief.
