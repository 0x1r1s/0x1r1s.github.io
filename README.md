# 0x1r1s.github.io

Personal site of Antoine Breton, built with Jekyll and served by GitHub Pages from `main:/docs`.

## Editing

| What | Where |
|---|---|
| CV content (experience, skills, certs, education) | `docs/_data/cv.yml` |
| Name, tagline, social links, email | `docs/_config.yml` |
| Projects | `docs/_projects/*.md` |
| Blog posts | `docs/_posts/YYYY-MM-DD-slug.md` |
| Unpublished drafts | `docs/_drafts/` |
| Styles | `docs/assets/css/main.css` |

### Add a project

Create `docs/_projects/my-project.md`:

```yaml
---
title: My Project
summary: One-line description shown on the card.
period: "2026"
tags: [Python, Tooling]
repo: https://github.com/0x1r1s/my-project   # optional
link: https://example.com                   # optional
featured: true    # also show it on the home page
order: 3          # lower numbers come first
---

Markdown write-up here.
```

### Add a blog post

Create `docs/_posts/2026-12-10-my-post.md`:

```yaml
---
title: My Post
description: One-sentence summary for SEO and social previews.
tags: [writeup]
---

Markdown here.
```

Posts automatically appear on `/blog/`, on the home page and in `/feed.xml`.

## Local preview

```bash
cd docs
bundle install
bundle exec jekyll serve --drafts   # http://localhost:4000
```
