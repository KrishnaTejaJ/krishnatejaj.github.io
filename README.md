# krishnatejaj.github.io

Personal site: AI engineering and AI safety posts, research notes and projects. Built with [Quarto](https://quarto.org) and published to GitHub Pages on every push to `main`.

## Layout

| Path | What it is |
|---|---|
| `index.qmd` | Home page: intro, then latest posts, notes and projects (each section appears once it has an item) |
| `about.qmd` | About page |
| `blog/<name>/index.qmd` | Engineering posts, one folder each (images live beside the post) |
| `notes/<name>.qmd` | Research notes, one file each (`.ipynb` works too) |
| `projects/<name>.qmd` | Projects, one page each (card image beside it) |
| `references.bib` | Shared BibTeX for citations |
| `styles/` | Fonts and colours (`light.scss`, `dark.scss`) |
| `_quarto.yml` | Site settings and navigation |

## Write something

**Blog post:** copy `blog/template-engineering-post/` to `blog/my-post/`, edit the header, delete the `draft: true` line.

**Research note:** copy `notes/template-research-note.qmd` to `notes/2026-12-my-topic.qmd`, edit the header, delete the `draft: true` line.

Header fields:

```yaml
---
title: "Title"
description: "One-line summary shown in listings"
date: 2026-12-04
categories: [evals, interpretability]   # shared by blog and notes
image: cover.png                          # card image (optional)
draft: true                               # remove to publish
---
```

Cite a paper by adding it to `references.bib` and writing `[@key]`.

**Project:** copy `projects/template-project.qmd` to `projects/my-project.qmd`, edit the header, delete the `draft: true` line.

## Preview and publish

```sh
quarto preview --profile drafts   # live preview at localhost, drafts included
git add -A && git commit -m "New note" && git push   # publishes in about a minute
```

`quarto preview` without the profile shows exactly what will go live. Drafts are never published.

Code cells you run (`{python}` blocks or notebooks) execute only on your machine. Their output is saved in `_freeze/`; commit that folder, so the GitHub build doesn't need Python.

## Setup on a new machine

Install Quarto from <https://quarto.org/docs/get-started/> (or `brew install --cask quarto`).
On this Mac it's installed without admin rights at `~/.local/quarto`. To use the plain `quarto` command, add this to `~/.zshrc`:

```sh
export PATH="$HOME/.local/quarto/bin:$PATH"
```
