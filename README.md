# Financial Guide Online

The new home of financialguideonline.com: plain Markdown notes (open the `content` folder as an Obsidian vault), built into a website by Quartz and hosted free on GitHub Pages. It uses the same design as taxguideonline.com.

## What's here

| Path | What it is |
| --- | --- |
| `content/index.md` | Home page (hero + latest updates list) |
| `content/updates/` | All update posts, one note each |
| `content/images/` | Hero photo and chart |
| `quartz.config.yaml` | Site title, colors, fonts, which features are on |
| `quartz/styles/custom.scss` | The custom look (cream background, blue buttons, card grid) |
| `quartz/static/icon.png` | Favicon |
| `redirects.txt` | Short links (financialguideonline.com/name → another address) |
| `.github/workflows/deploy.yml` | Builds and publishes the site on every push |

## Adding a new update

Create a note in `content/updates/` with this at the top, write the post, and push:

```
---
title: "Your Post Title"
date: 2027-01-15
description: "One sentence that shows in Google and link previews."
---
```

The file name becomes the web address (`content/updates/2027-mileage-rates.md` → `financialguideonline.com/updates/2027-mileage-rates`), so use lowercase words joined by dashes.

## Old links keep working

Every post lists its old WordPress addresses under `aliases:`, so links like `financialguideonline.com/2026/08/17/...` and `financialguideonline.com/child-tax-credit/` redirect to the new page.
