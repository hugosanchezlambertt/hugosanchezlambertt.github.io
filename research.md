---
layout: page
title: Research
permalink: /research/
---

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) · {{ post.date | date: "%b %d, %Y" }}
{% endfor %}
