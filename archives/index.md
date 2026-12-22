<h1>Archives</h1>

<p>Browse posts by year and month.</p>

{% assign all_posts = site.pages | where: "layout", "post" | sort: "date" | reverse %}
{% assign years = all_posts | group_by_exp: "post", "post.date | date: '%Y'" %}

<div class="archive-list">
  {% for year in years %}
    <details class="archive-year">
      <summary>
        <span class="archive-folder">📁</span>
        <strong>{{ year.name }}</strong>
        <span class="archive-count">{{ year.items.size }} posts</span>
      </summary>

      {% assign months = year.items | group_by_exp: "post", "post.date | date: '%m'" %}

      <div class="archive-months">
        {% for month in months %}
          <details class="archive-month">
            <summary>
              <span class="archive-folder">📂</span>
              {{ month.items.first.date | date: "%B" }}
              <span class="archive-count">{{ month.items.size }}</span>
            </summary>

            <ul>
              {% for post in month.items %}
                <li>
                  <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
                </li>
              {% endfor %}
            </ul>
          </details>
        {% endfor %}
      </div>
    </details>
  {% endfor %}
</div>

