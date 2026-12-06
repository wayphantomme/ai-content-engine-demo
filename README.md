# AI Content Engine demo

Demo target for an n8n workflow that writes SEO articles with Claude, checks them, adds an Unsplash cover photo and commits each post here as a Markdown file.

- Posts: `content/posts/<slug>.md` (YAML frontmatter: title, description, slug, date, category, author, image, imageAlt, imageCredit, tags, draft)
- Each commit is made by the workflow ("Add post: <title>").
- Posts in this repo are AI-generated test output. Cover photos are from Unsplash and credited in each file.

Workflow and docs: n8n template "Publish SEO articles to a Markdown blog with Claude, Unsplash, Google Sheets and GitHub" by wayphantomme.






