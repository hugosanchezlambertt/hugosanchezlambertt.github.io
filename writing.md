---
layout: default
title: Writing
permalink: /writing/
---

# Writing

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) · {{ post.date | date: "%b %d, %Y" }}
{% endfor %}