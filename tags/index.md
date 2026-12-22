---
layout: default
title: Tags
permalink: /tags/
---

<h1>Tags</h1>

<p>Explore the archive by tags.</p>

{% assign all_posts = site.pages | where: "layout", "post" %}
{% assign all_tags = all_posts | map: "tags" | join: "," | split: "," | uniq | sort %}

{% assign total_tags = all_tags.size %}

<div class="tag-overview">
  <strong>Browse all tags</strong>
  <span>{{ total_tags }} tags</span>
</div>

<div class="tag-cloud">
  {% for tag in all_tags %}
    {% assign tag_count = 0 %}
    {% for post in all_posts %}
      {% if post.tags contains tag %}
        {% assign tag_count = tag_count | plus: 1 %}
      {% endif %}
    {% endfor %}

    <details class="tag-group">
      <summary>
        <span>#{{ tag }}</span>
        <small>{{ tag_count }}</small>
      </summary>

      <div class="tag-posts">
        <ul>
          {% for post in all_posts %}
            {% if post.tags contains tag %}
              <li>
                <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
              </li>
            {% endif %}
          {% endfor %}
        </ul>
      </div>
    </details>
  {% endfor %}
</div>
