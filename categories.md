---
title: Categories
layout: page
permalink: /blog/categories/
---
{% for cat in site.categories %}
<h2 id="{{ cat[0] | slugize }}">{{ cat[0] }}</h2>
<ul>{% for post in cat[1] %}<li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>{% endfor %}</ul>
{% endfor %}
