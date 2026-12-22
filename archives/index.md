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
    ## {{ current_year }}
  {% endif %}

  - [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B" }}
{% endfor %}
