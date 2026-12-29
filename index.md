---
layout: default
title: Home
---

# TDS Bob Demos

A collection of demos and proof-of-concepts from the [TDS-Bob-Demos](https://github.com/TDS-Bob-Demos) team.

Browse the demos below or check out the [GitHub organization](https://github.com/orgs/TDS-Bob-Demos/repositories) for source code.

---

## Demos

{% if site.demos.size > 0 %}
<div class="demo-grid">
{% for demo in site.demos %}
  <div class="demo-card">
    <h3><a href="{{ demo.url | relative_url }}">{{ demo.title }}</a></h3>
    <p>{{ demo.description }}</p>
    {% if demo.repo %}
      <p><a href="https://github.com/TDS-Bob-Demos/{{ demo.repo }}">View Source</a></p>
    {% endif %}
    {% if demo.tags %}
      <p class="tags">{% for tag in demo.tags %}<code>{{ tag }}</code> {% endfor %}</p>
    {% endif %}
  </div>
{% endfor %}
</div>
{% else %}
_No demos published yet. Add markdown files to the `_demos/` folder to get started._
{% endif %}
