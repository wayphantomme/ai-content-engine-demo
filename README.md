# AI Content Engine demo

Demo target for an n8n workflow that writes SEO articles with Claude, checks them, adds an Unsplash cover photo and commits each post here as a Markdown file.

- Posts: `content/posts/<slug>.md` (YAML frontmatter: title, description, slug, date, category, author, image, imageAlt, imageCredit, tags, draft)
- Each commit is made by the workflow ("Add post: <title>").
- Posts in this repo are AI-generated test output. Cover photos are from Unsplash and credited in each file.

Workflow and docs: n8n template "Publish SEO articles to a Markdown blog with Claude, Unsplash, Google Sheets and GitHub" by wayphantomme.

## About these posts

The 10 posts in [`content/posts/`](./content/posts/) were batch-generated on 7 December 2026 by a lean batch version of the n8n workflow, running on my self-hosted n8n and using Google Gemini (`gemini-3.5-flash-lite`). This was a **Gemini batch test, not Claude**.

- The frontmatter `date` is a **scheduled publish date**: one post per day from 8 to 17 December 2026, each at a different time (WITA, UTC+8). It is a content calendar, not the time the post was written.
- The frontmatter `generated` is the actual generation time (7 December 2026).
- The git commits are dated 7 December 2026. Commit dates were not backdated.
- These batch posts have no Unsplash cover image.
- The full engine (Claude, Google Sheets topic queue, Unsplash cover, Slack) is still in progress.

| Scheduled publish (WITA, UTC+8) | Post |
| --- | --- |
| 8 Dec 2026, 09:17 | [Turn Missed Leads Into Booked Calls with Automation](./content/posts/automated-lead-follow-up-for-founders.md) |
| 9 Dec 2026, 14:42 | [Turn Meeting Notes Into Tasks Without an Assistant](./content/posts/meeting-notes-to-tasks-automation.md) |
| 10 Dec 2026, 19:05 | [A Simple Client Onboarding Workflow That Starts at Sign-Off](./content/posts/automated-client-onboarding-for-small-business.md) |
| 11 Dec 2026, 07:33 | [Stop Chasing Invoices With Automated Payment Reminders](./content/posts/automated-invoice-reminders-for-small-business.md) |
| 12 Dec 2026, 11:28 | [How to Triage Support Inboxes and Surface Urgent Customer Issues](./content/posts/ai-support-triage-for-small-teams.md) |
| 13 Dec 2026, 16:51 | [Build a Weekly Business Report From Your Existing Tools](./content/posts/automated-weekly-reporting-for-founders.md) |
| 14 Dec 2026, 08:09 | [Draft Client Proposals Faster Without Wrong Case Studies](./content/posts/ai-proposal-drafting-for-founders.md) |
| 15 Dec 2026, 13:36 | [CRM Hygiene: A Simple Weekly Routine for Clean Data](./content/posts/crm-hygiene-routine-for-small-business.md) |
| 16 Dec 2026, 18:14 | [Turn One Blog Post Into a Week of Content](./content/posts/content-repurposing-workflow-for-founders.md) |
| 17 Dec 2026, 10:47 | [How to Build an Automated Hiring Pipeline](./content/posts/automated-hiring-pipeline-for-small-teams.md) |
