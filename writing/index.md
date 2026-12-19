---
layout: default
title: Writing
permalink: /writing/
---
# Writing

<ul class="ledger">
{% for post in site.posts %}
  <li><h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3><span class="stack">{{ post.date | date: "%-d %B %Y" }}</span></li>
{% endfor %}
</ul>
