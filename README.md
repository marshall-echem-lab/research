# Research

Website of the Marshall Electrochemical Engineering Lab at the University of Canterbury.

**Live site:** https://marshall-echem-lab.github.io/research/

## Files

| Path | Contents |
|---|---|
| `index.qmd`, `projects.qmd`, `members.qmd` | Standalone pages |
| `posts/` | One file per post or news item |
| `posts.qmd`, `news.qmd` | Automatic listings of `posts/`, filtered by category |
| `data/publications.bib` | Master publication list |
| `data/curation.json` | Publication curation data, including the reject list |
| `scripts/` | Publication scripts, run by GitHub Actions |
| `_quarto.yml` | Navbar and theme |

## Adding a post or news item

Create `posts/YYYY-MM-DD-short-topic.qmd`:

```markdown
---
title: New eScience paper on N-doped graphene for lithium-sulfur batteries
date: 2025-11-10
categories: [Publication]
---

Text of the post.
```

The category decides where it is listed. Spelling and capitals must match.

| Page | Categories |
|---|---|
| News | Publication, People, Graduation, Award, Media |
| Posts | Hardware, Methods, Calculations, Teaching |

A post with none of these categories is not listed on either page.

## Publications

The publications page is built from `data/publications.bib` on every deployment. Do not edit `publications.qmd`, because the build overwrites it.

New papers are found automatically:

1. Every Monday morning (NZ time), `find-publications.yml` checks for papers missing from the list and opens a GitHub issue for each one.
2. Add the `approved` label to include the paper, or `rejected` to exclude it permanently.
3. `publication-decision.yml` records the decision, closes the issue and, if approved, rebuilds the site.

To check sooner, run "Find New Publications" from the Actions tab. You can also edit `data/publications.bib` directly.

## Deployment

Commit and push to `main`. `publish.yml` builds the publications page, renders the site with Quarto and deploys it to GitHub Pages. Check the live page afterwards.
