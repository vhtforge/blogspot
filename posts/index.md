---
layout: default
title: All Posts
permalink: /posts/
---

<h1>All Posts</h1>

{% assign all_posts = site.pages | where: "layout", "post" | sort: "date" | reverse %}
{% assign total_posts = all_posts.size %}

<div class="post-list" id="post-list">

  {% for post in all_posts %}
    <article class="post-list-item" {% if forloop.index > 20 %}style="display: none;"{% endif %}>

      <div class="post-list-heading">
        <h2>
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h2>
        <time>{{ post.date | date: "%Y-%m-%d" }}</time>
      </div>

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

</div>

{% if total_posts > 20 %}
  <div class="load-more-container">
    <button id="load-more-posts" class="load-more-posts">
      Load more posts →
    </button>
  </div>
{% endif %}

<script>
  document.addEventListener("DOMContentLoaded", () => {
    const list = document.getElementById("post-list");
    const button = document.getElementById("load-more-posts");

    if (!list || !button) return;

    button.addEventListener("click", () => {
      const hiddenPosts = Array.from(
        list.querySelectorAll(".post-list-item")
      ).filter(post => post.style.display === "none");

      hiddenPosts.slice(0, 20).forEach(post => {
        post.style.display = "";
      });

      const remainingPosts = list.querySelectorAll(
        '.post-list-item[style*="display: none"]'
      );

      if (remainingPosts.length === 0) {
        button.style.display = "none";
      }
    });
  });
</script>
