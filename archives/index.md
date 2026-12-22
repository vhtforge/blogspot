<h1>Archives</h1>

<p>Browse posts by year and month.</p>

{% assign all_posts = site.pages | where: "layout", "post" | sort: "date" | reverse %}

{% for post in all_posts %}
  <article class="archive-item">
    <span class="archive-date">{{ post.date | date: "%B %Y" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </article>
{% endfor %}
