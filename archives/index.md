
---
layout: default
title: Archives
permalink: /archives/
---

# Archives

Browse posts by year and month.

{% assign all_posts = site.pages | where: "layout", "post" | sort: "date" | reverse %}
{% assign current_year = "" %}

{% for post in all_posts %}
  {% assign post_year = post.date | date: "%Y" %}

  {% if post_year != current_year %}
    {% assign current_year = post_year %}
    <h2>{{ current_year }}</h2>
  {% endif %}

  <p>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <span> — {{ post.date | date: "%B" }}</span>
  </p>
{% endfor %}
