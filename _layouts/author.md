---
layout: default
---

<div class="author-profile">
  <div class="author-header">
    {% if page.avatar %}
      <img src="{{ page.avatar }}" alt="{{ page.name }}" class="author-avatar-large">
    {% endif %}

    <div class="author-info">
      <h1>{{ page.name }}</h1>
      {% if page.title %}<p class="author-title">{{ page.title }}</p>{% endif %}
      <p class="author-bio">{{ page.bio }}</p>

      <div class="author-social">
        {% if page.twitter %}
          <a href="https://twitter.com/{{ page.twitter }}" rel="noopener">Twitter</a>
        {% endif %}
        {% if page.github %}
          <a href="https://github.com/{{ page.github }}" rel="noopener">GitHub</a>
        {% endif %}
        {% if page.linkedin %}
          <a href="https://linkedin.com/in/{{ page.linkedin }}" rel="noopener">LinkedIn</a>
        {% endif %}
        {% if page.website %}
          <a href="{{ page.website }}" rel="noopener">Website</a>
        {% endif %}
      </div>

      {% if page.expertise %}
        <div class="author-expertise">
          {% for skill in page.expertise %}
            <span class="tag">{{ skill }}</span>
          {% endfor %}
        </div>
      {% endif %}
    </div>
  </div>

  <!-- Extended bio from body of author file -->
  {% if content != "" %}
    <div class="author-extended-bio">
      {{ content }}
    </div>
  {% endif %}

  <!-- Posts by this author -->
  {% assign author_posts = site.posts | where: "author", page.name %}
  <section class="author-posts">
    <h2>Posts by {{ page.name }} ({{ author_posts.size }})</h2>

    {% for post in author_posts %}
      {% if forloop.index0 > 0 %}
        <hr>
      {% endif %}
      <article class="post-card">
        <h3><a href="{{ post.url }}">{{ post.title }}</a></h3>
        <time>{{ post.date | date: "%B %-d, %Y" }}</time>
        {% if post.description %}
          <p>{{ post.description }}</p>
        {% endif %}
      </article>
    {% endfor %}
  </section>
</div>

