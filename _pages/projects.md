---
layout: single
title: "Portfolio"
permalink: /projects/
---
Selected research and applied finance projects spanning quantitative analysis, market risk, economics and investments.

<div class="project-grid" markdown="0">
{% for post in site.portfolio %}
{% if post.url contains 'private-credit-deals' %}{% continue %}{% endif %}
<a class="project-card" href="{{ post.url | relative_url }}"><span class="eyebrow">Selected project</span><h2>{{ post.title | escape }}</h2><p>{{ post.excerpt | strip_html | escape }}</p><span class="more">Explore project →</span></a>
{% endfor %}
</div>
