---
layout: default
title: Home
---
# {{ site.title }}

{{ site.tagline }}

I am at the start of a data engineering career. This site documents what I build, what broke, and how I fixed it. Each project shows its real status.

## Projects

{% assign projects = site.projects | sort: "order" %}
<ul class="ledger">
{% for p in projects %}
  <li>
    <h3><a href="{{ p.url | relative_url }}">{{ p.title }}</a></h3>
    <span class="st st-{{ p.status | slugify }}">{{ p.status }}</span>
    <p>{{ p.summary }}</p>
    <span class="stack">{{ p.stack | join: ", " }}</span>
  </li>
{% endfor %}
</ul>

{% if site.posts.size > 0 %}
## Writing

<ul class="ledger">
{% for post in site.posts limit: 5 %}
  <li><h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3><span class="stack">{{ post.date | date: "%-d %B %Y" }}</span></li>
{% endfor %}
</ul>
{% endif %}
