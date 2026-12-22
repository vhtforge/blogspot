
---
layout: default
title: Archives
permalink: /archives/
---

<h1>Archives</h1>

<p>Browse posts by year and month.</p>

{% assign all_posts = site.pages | where: "layout", "post" | sort: "date" | reverse %}
{% assign current_year = "" %}

{% for post in all_posts %}
  {% assign post_year = post.date | date: "%Y" %}

  {% if post_year != current_year %}
    {% unless forloop.first %}
      </ul>
    {% endunless %}
    <h2>{{ post_year }}</h2>
    <ul>
    {% assign current_year = post_year %}
  {% endif %}

  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    — {{ post.date | date: "%B" }}
  </li>
{% endfor %}

{% if all_posts.size > 0 %}
  </ul>
{% endif %}
