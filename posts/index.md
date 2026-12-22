
---
layout: default
title: All Posts
permalink: /posts/
---

# All Posts

{% assign all_posts = site.pages | where: "layout", "post" | sort: "date" | reverse %}

{% for post in all_posts %}
  <article class="post-list-item">
    <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    <p>Posted by {{ post.author | default: site.author }}</p>
    {% if post.tags.size > 0 %}
      <div class="post-tags">
        {% for tag in post.tags %}
          <span>#{{ tag }}</span>
        {% endfor %}
      </div>
    {% endif %}
  </article>
{% endfor %}
