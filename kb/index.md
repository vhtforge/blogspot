---
layout: default
title: KB
permalink: /kb/
subtitle: "How-to guides, tips, cheat sheets and technical notes."
description: "A practical collection of procedures, documentation and useful knowledge."
---

<h1>KNOWLEDGE BASE</h1>

<h2 class="category-page-subtitle">
  {{ page.subtitle }}
</h2>

<p class="category-page-description">
  {{ page.description }}
</p>

<span style="display: inline-block; width: 10px; height: 10px; background-color: orange; border-radius: 50%;"></span>

{% include category-posts.html category=page.title %}
