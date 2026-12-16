
---
layout: page
title: Статьи
permalink: /articles/
---

# Статьи

Здесь собраны мои технические заметки и практические кейсы.

## Темы

{% assign categories = site.categories %}

{% for category in categories %}
{% assign category_name = category[0] %}
{% assign category_count = category[1].size %}
{% assign category_slug = category_name | slugify %}

### [{{ category_name }}]({{ '/categories/' | append: category_slug | append: '/' | relative_url }})

{{ category_count }} публикаций

{% endfor %}

---

## Все публикации

{% assign posts = site.posts | sort: 'date' | reverse %}

{% for post in posts %}

**{{ post.date | date: "%d.%m.%Y" }}**

### [{{ post.title }}]({{ post.url | relative_url }})

{{ post.excerpt | strip_html | truncate: 180 }}

{% endfor %}
