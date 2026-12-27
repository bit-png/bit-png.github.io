---
layout: default
---

<div class="archive-header">
  <div class="container">
    <p class="archive-type">
      {% if page.type == "tag" %}Tag{% elsif page.type == "category" %}Category{% endif %}
    </p>
    <h1 class="archive-title">{{ page.title }}</h1>
    <p class="archive-count">{{ page.posts | size }} post{% if page.posts.size != 1 %}s{% endif %}</p>
  </div>
</div>

<div class="container">
  <div class="post-list">
    {% for post in page.posts %}
      {% if forloop.index0 > 0 %}
        <hr>
      {% endif %}

      <article class="post-card">
        <h2 class="post-card__title">
          <a href="{{ post.url }}">{{ post.title }}</a>
        </h2>
        {% if post.description %}
          <p class="post-card__excerpt">{{ post.description }}</p>
        {% else %}
          <p class="post-card__excerpt">{{ post.excerpt | truncatewords: 30 }}</p>
        {% endif %}
        <!-- tags are redundant...
        <div class="post-card__tags">
          {% for tag in post.tags %}
            <a href="/tag/{{ tag | downcase | replace: ' ', '-' }}/" class="tag">{{ tag }}</a>
          {% endfor %}
        </div>
        -->
        <time class="post-card__date" datetime="{{ post.date | date_to_xmlschema }}">
          {{ post.date | date: "%B %d, %Y" }}
        </time>
      </article>
    {% endfor %}
  </div>
</div>
