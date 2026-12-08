# Tax Guide Online

The new home of taxguideonline.com: plain Markdown notes (open the `content` folder as an Obsidian vault), built into a website by Quartz and hosted free on GitHub Pages.

## What's here

| Path | What it is |
| --- | --- |
| `content/index.md` | Home page (hero + latest updates list) |
| `content/updates/` | All 50 tax update posts, one note each |
| `content/order-forms.md` | The "Download Order Forms" page (unlisted, same as before: reachable by its link only) |
| `content/forms/` | Put the 6 order-form PDFs here (see below) |
| `content/images/` | Hero photo, logo, chart |
| `quartz.config.yaml` | Site title, colors, fonts, which features are on |
| `quartz/styles/custom.scss` | The custom look (cream background, blue buttons, card grid) |
| `quartz/static/icon.png` | Favicon |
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

The file name becomes the web address (`content/updates/2027-mileage-rates.md` → `taxguideonline.com/updates/2027-mileage-rates`), so use lowercase words joined by dashes.

## Order form PDFs

Download these 6 files from the current WordPress site (Media Library, or the Download Order Forms page) and put them in `content/forms/` with the same names:

- 2027-Tax-Pocket-Tables-Order-Form.pdf
- 2027-Tax-Pocket-Tables-Order-Form_Order-Page.pdf
- 2026-2027-Tax-Planning-Guide-Order-Form_Full-Form.pdf
- 2026-2027-Tax-Planning-Guide-Order-Form_Order-Page.pdf
- 2026-2027-Financial-Planning-Guide-Order-Form_Full-Form.pdf
- 2026-2027-Financial-Planning-Guide-Order-Form_Order-Page.pdf

## Old links keep working

Every post lists its old WordPress addresses under `aliases:`, so links like `taxguideonline.com/2026/12/08/...` and `taxguideonline.com/child-tax-credit/` redirect to the new page.
