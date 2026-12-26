---
layout: default
title: Categories
permalink: /categories/
---

<h1>Categories</h1>

<p>Browse publications by category.</p>

{% assign all_posts = site.pages | where: "layout", "post" %}
{% assign categories = all_posts | group_by_exp: "post", "post.category" | sort: "name" %}

{% assign total_categories = categories.size %}

<div class="tag-overview">
  <strong>Browse all categories</strong>
  <span>{{ total_categories }} categories</span>
</div>

<div class="tag-cloud">
  {% for category in categories %}
    <details class="tag-group">
      <summary>
        <span>{{ category.name }}</span>
        <small>{{ category.items.size }}</small>
      </summary>

      <div class="tag-posts">
        <ul>
          {% assign category_posts = category.items | sort: "date" | reverse %}
          {% for post in category_posts %}
            <li>
              <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
            </li>
          {% endfor %}
        </ul>
      </div>
    </details>
  {% endfor %}
</div>
