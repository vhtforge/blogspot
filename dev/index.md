---
layout: default
title: DEV
permalink: /dev/
---

<h1>DEV</h1>

<h2 class="category-page-subtitle">
  Code, scripts, snippets, programming and experiments.
</h2>

<p class="category-page-description">
  A collection of development notes and useful code.
</p>

<hr>
<span style="display: inline-block; width: 10px; height: 10px; background-color: orange; border-radius: 50%;"></span>

<p class="category-publications-label">PUBLICATIONS</p>

{% assign all_posts = site.pages | where: "layout", "post" %}
{% assign category_posts = all_posts | where: "category", "DEV" | sort: "date" | reverse %}
{% assign total_posts = category_posts.size %}

<div class="post-list" id="category-post-list">

  {% for post in category_posts %}
    <article class="post-list-item" {% if forloop.index > 20 %}style="display: none;"{% endif %}>

      <div class="post-list-heading">
        <h2>
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h2>
        <time>{{ post.date | date: "%Y-%m-%d" }}</time>
      </div>

      <p>Posted by {{ post.author | default: site.author }}</p>

      {% if post.tags.size > 0 %}
        <div class="category-post-tags">
          {% for tag in post.tags %}
            <span>#{{ tag }}</span>
          {% endfor %}
        </div>
      {% endif %}

    </article>
  {% endfor %}

</div>

{% if total_posts > 20 %}
  <div class="load-more-container">
    <button id="load-more-category" class="load-more-posts">
      Load more posts →
    </button>
  </div>
{% endif %}

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const list = document.getElementById("category-post-list");
    const button = document.getElementById("load-more-category");

    if (!list || !button) return;

    button.addEventListener("click", () => {
      const hiddenPosts = Array.from(
        list.querySelectorAll(".post-list-item")
      ).filter(post => post.style.display === "none");

      hiddenPosts.slice(0, 20).forEach(post => {
        post.style.display = "";
      });

      if (hiddenPosts.length <= 20) {
        button.style.display = "none";
      }
    });
  });
</script>

