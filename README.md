# The Waterline

Plain-English guides to home water filters, hard water, kitchen gear and everyday wellness: what labels mean, what to check and what to skip.

This repo holds the source and the built pages for my blog, [thewaterline.org](https://thewaterline.org). Each weekly edition is saved here as a set of posts.

## What's in here

| Path | What it is |
| --- | --- |
| `content/posts/` | The posts, one Markdown file each. **Write and edit here.** |
| `static/images/` | Original images for the posts |
| `site.json` | Site title, home page search title (`home_title`), About page text (`about_page`), categories, homepage headline and featured week |
| `affiliate_links.json` | Affiliate link names and their real URLs |
| `theme/` | Page template and styles |
| `public/` | The finished website. Generated, so don't edit it by hand. |

## Branches

- `main` is the finished version of the blog.
- `trends-YYYY-MM-DD` holds one weekly edition while it is being worked on. It is merged into `main` when it's ready.

## Adding an edition

1. Create a branch from `main` named `trends-YYYY-MM-DD`.
2. Add one file per post in `content/posts/`, such as `my-post-title.md`.
3. Put post images in `static/images/`.
4. Update `headline`, `intro` and `featured_week` in `site.json`.
5. Rebuild the site so `public/` has the new pages.
6. Check that the rebuild kept the home page `<title>` (`home_title`), `public/about/index.html` (`about_page`) and its line in `public/sitemap.xml`. Restore them if the build script does not support those fields yet.
7. Open a pull request into `main`, check it, and merge.

Older posts stay in `content/posts/`, so past editions are never lost.

## Post template

```markdown
---
title: Your Post Title
date: 2026-12-21
category: home-kitchen
description: One or two sentences for search results.
trend_week: 2026-12-21
image: /images/your-image.jpg
image_alt: Short description of the image
image_credit: ""
image_ai: false
affiliate: true
tags: [tag one, tag two]
---

Your opening paragraph.

## First heading

Text with an [affiliate link](AFFILIATE:link-name).
```

Categories: `home-kitchen`, `wellness-selfcare`, `smart-home-tech`, `florida-outdoor`

Each `link-name` needs a matching entry in `affiliate_links.json`. Without a URL there, the link shows as plain text.

## Affiliate disclosure

Some links on the site are affiliate links. I may earn a commission at no extra cost to you.
