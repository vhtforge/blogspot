
---
layout: default
title: Tags
permalink: /tags/
---

# Tags

Explore the archive by tags.

{% assign all_posts = site.pages | where: "layout", "post" %}
{% assign all_tags = all_posts | map: "tags" | join: "," | split: "," | uniq | sort %}

{% for tag in all_tags %}
  {% assign tagged_posts = all_posts | where_exp: "post", "post.tags contains tag" %}

  <section class="tag-section">
    <h2>#{{ tag }}</h2>

    <ul>
      {% for post in tagged_posts %}
        <li>
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </li>
      {% endfor %}
    </ul>
  </section>
{% endfor %}
