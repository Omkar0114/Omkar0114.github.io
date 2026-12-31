# omkar0114.github.io

My personal website: about me, tech writing and life posts. Built with Jekyll and hosted on GitHub Pages.

## Write a post

Add a file to `_posts/` named `YYYY-MM-DD-your-title.md`:

```markdown
---
title: Your title
categories: tech
---

Write here in Markdown.
```

Use `categories: tech` for the Blog page or `categories: life` for the Life page. Commit and push, and GitHub Pages publishes it. For Marathi posts, add `lang: mr`.

`_drafts/example-tech-post.md` shows headings, code blocks and quotes. Drafts are never published.

## Change things

| What | Where |
|---|---|
| About, "Now" and "Outside of work" | `index.html` |
| Articles on other sites | `_data/articles.yml` |
| Email and social links | `_config.yml` |
| Colours and type | `assets/css/main.css` |

## Preview locally

```bash
bundle install
bundle exec jekyll serve --drafts
```

Then open http://localhost:4000.
