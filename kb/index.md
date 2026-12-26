---
layout: default
title: KB
permalink: /kb/
subtitle: "How-to guides, tips, cheat sheets and technical notes."
description: "A practical collection of procedures, documentation and useful knowledge."
---

<h1>{{ page.title }}</h1>

<h2 class="category-page-subtitle">
  {{ page.subtitle }}
</h2>

<p class="category-page-description">
  {{ page.description }}
</p>

<hr>

{% include category-posts.html category=page.title %}
