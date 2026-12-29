# The Underworld Blog

A personal technical archive built with Jekyll and hosted on GitHub Pages.

The Underworld is a personal corner of the internet dedicated to notes, knowledge, experiments, useful tools, technical documentation, and things worth keeping.

## Overview

The project combines the simplicity of a static website with the familiar feel of a classic personal blog.

It is designed as a long-term archive where information can be documented, preserved, organized, and easily retrieved.

- **Website:** https://vhtforge.github.io/blogspot/
- **Repository:** https://github.com/vhtforge/blogspot

## Features

- Static website powered by Jekyll.
- Hosted on GitHub Pages.
- Category-based post organization.
- Dynamic category listings.
- Tag-based navigation.
- Chronological post archives.
- Individual post pages with author attribution.
- Responsive layout.
- Custom favicon and avatar.
- GitHub Discussions integration for new post submissions.
- Global and individual website visit counters.

## Content Organization

Posts are organized into category folders at the repository root.

Each post is stored in its own folder and uses an `index.md` file.

Categories are dynamically retrieved from the `category` field in each post's Front Matter.

This structure keeps content organized and allows new posts to be added without maintaining a separate central post directory.

## Post Front Matter

Each post must include the following Front Matter structure:

```yaml
---
layout: post
title: "Post Title"
subtitle: "Optional subtitle"
date: 2026-12-29
author: Alicia
category: KB
tags:
  - reference
  - documentation
permalink: /kb/post-title/
---
```

### Conventions

- Dates must use the `YYYY-MM-DD` format, without time or timezone.
- Tags must use YAML block-list syntax, with one tag per line.
- The category must match the corresponding category folder.
- The author is displayed as "Alicia" unless otherwise specified.
- Posts are displayed in reverse chronological order.

## Visitor Statistics

The website uses a Cloudflare Worker connected to Cloudflare KV to maintain visitor counters.

The counter system supports:

- A global counter shared across participating websites.
- Individual counters for each website.
- Browser session-based counting using `sessionStorage`.

The counters track registered page visits and should not be interpreted as unique visitor statistics.

## Technologies

- HTML5
- CSS3
- JavaScript
- Liquid
- Jekyll
- GitHub Pages
- GitHub Discussions
- Cloudflare Workers
- Cloudflare KV

## Deployment

The website is hosted through GitHub Pages.

The repository uses GitHub Actions to build and deploy the Jekyll website. Changes pushed to the configured publishing branch trigger the deployment workflow.

## Documentation References

Before creating, modifying, or maintaining the website, consult the following documentation:

- [KB: Code Reference](https://vhtforge.github.io/blogspot/kb/post-elements-code-reference/).
- [KB: Cloudflare Visitor Counter](https://vhtforge.github.io/blogspot/kb/cloudflare-visitor-counter/).

These references document the established post structure, formatting conventions, supported elements, implementation examples, and visitor counter configuration.

Existing project conventions and architectural decisions should be preserved unless explicitly revised.

---
*VHTForge*
