---
layout: compress
---

{% include head.html %}

<main>
    {% include header.html %}

    
    <h1>{{ page.title }}</h1>
    <i>
      {{ page.date | date: "%b %d, %Y" }}
      {%- if page.author -%}
        <span class="author"> by <a href="/authors/{{ page.author }}">{{ page.author }}</a></span>
      {%- endif  -%}
    </i>
    <h4 class="subtitle">{{ page.subtitle }}</h4>

    {{ page.content }}


    {%- if page.tags -%}
        <nav>
          {% for tag in page.tags %}
              <a href="{{site.baseurl}}/tag/{{tag | slugize}}">
                  #{{ tag }}
              </a>
          {% endfor %}
        </nav>
    {%- endif -%}

</main>

{% include footer-post.html %}

</body>

</html>
