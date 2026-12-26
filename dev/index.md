---
layout: default
title: DEV
permalink: /dev/
subtitle: "Code, scripts, snippets, programming and experiments."
description: "A collection of development notes and useful code."
---

<h1>{{ page.title }}</h1>

<h2 class="category-page-subtitle">
  {{ page.subtitle }}
</h2>

<p class="category-page-description">
  {{ page.description }}
</p>

<span style="display: inline-block; width: 10px; height: 10px; background-color: orange; border-radius: 50%;"></span>

{% include category-posts.html category=page.title %}
