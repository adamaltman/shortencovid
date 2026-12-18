# shortencovid.com

Personal notes and home measurements from a post-COVID recovery, written in Markdown using Redocly Framework and the `@redocly/framework-plugin-blog` plugin.

## Structure

- `redocly.yaml` — Redocly Framework & `redocly.blog` configuration (authors, categories, custom fonts, light/dark logos)
- `@theme/styles.css` — Custom warm editorial lab-notebook theme (Newsreader serif headings, Plus Jakarta Sans body, botanical pine & terracotta palette)
- `index.md` — Home page featuring the latest posts via `{% blog-posts /%}`
- `about.md` — Notebook ground rules
- `blog/` — Markdown blog posts + `blog/images/` (`adam.png` author avatar & post cover graphics)
- `images/` — Custom light/dark editorial wordmarks and favicon
- `drafts/index-2026-11-15.html` — Earlier single-file HTML lab notebook draft kept for future post ideas (ignored by `redocly.yaml`)

## Content rules

- Report personal experience, methods, and results only. Make no treatment claims and sell nothing.
- Publish Adam's own numbers only. No family health history.
- No doctor names, no clinic names, no contact address.

## Local preview

```bash
pnpm install
pnpm dev
```
