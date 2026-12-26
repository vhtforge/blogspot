---
layout: default
title: STACK
permalink: /stack/
subtitle: "Apps, software, devices and digital tools."
description: "A collection of software setups, useful applications and system configurations."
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
