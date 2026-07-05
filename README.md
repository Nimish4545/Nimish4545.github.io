# username.github.io

My personal life journal — built with Jekyll, hosted on GitHub Pages.

## Structure

```
_config.yml         Site settings, collections, front-matter defaults
_data/
  nav.yml            Navigation items (edit to add/remove/reorder nav icons)
  timeline.yml        Home page highlights strip
_layouts/
  default.html       Base HTML shell (head, navbar, footer)
  page.html          Static pages (About, Contact)
  listing.html       Auto-generated card grid for each collection
  entry.html         Individual write-up page
_includes/
  head.html, navbar.html, footer.html
assets/
  css/               variables.css (theme tokens), base.css, components.css
  js/                theme-toggle.js
  images/            profile.jpg and any entry cover images
_stories/, _anime-cinema/, _books/, _poetry/, _music/, _projects/, _random/
                     One markdown file per entry (see below)
index.html           Home page
about.md, contact.md Static pages
stories.md, books.md, etc.
                     Listing/hub page for each collection
```

## Adding a new entry

Pick the right collection folder (e.g. `_books/` for a new book note) and add a file named:

```
YYYY-MM-DD-a-short-title.md
```

with front matter like:

```yaml
---
title: "The Title"
date: 2026-03-12
tags: [tag-one, tag-two]
cover_image: /assets/images/your-image.jpg   # optional
---

Your write-up goes here in Markdown.
```

That's it — it will automatically appear on the relevant listing page (newest first) and get its own page.

## Adding a new home page highlight

Edit `_data/timeline.yml` and add one entry:

```yaml
- date: "2026"
  label: "Something worth remembering"
```

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then visit `http://localhost:4000`.

## Deployment

Push to the `main` branch of `username.github.io` — GitHub Pages builds and deploys automatically. No CI configuration needed.

## To personalize before going live

- [ ] Replace `Your Name` / `your.email@example.com` in `_config.yml`
- [ ] Add a real photo at `assets/images/profile.jpg`
- [ ] Replace the About page content in `about.md`
- [ ] Wire up the contact form in `contact.md` (Formspree or similar — GitHub Pages can't run server code)
- [ ] Replace sample entries in each collection folder with real content
- [ ] Update social links in `contact.md`
