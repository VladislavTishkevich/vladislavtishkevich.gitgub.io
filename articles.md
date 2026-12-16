---
layout: page
title: Статьи
permalink: /articles/
---

Здесь собраны мои технические заметки и практические кейсы

# Все статьи

{% raw %}{% assign posts = site.posts | sort: 'date' | reverse %}{% endraw %}

<div class="category-grid">

{% for category in categories %}

    {% assign category_name = category[0] %}
    {% assign category_count = category[1].size %}

    <a href="{{ '/categories/' | append: category_name | slugify | append: '/' | relative_url }}"
       class="category-card">

        <h3>{{ category_name }}</h3>

        <p>{{ category_count }} публикаций</p>

    </a>

{% endfor %}

</div>

<hr>

## Все публикации

{% for post in site.posts %}

<article class="post-card">

    <small>{{ post.date | date: "%d.%m.%Y" }}</small>

    <h3>
        <a href="{{ post.url | relative_url }}">
            {{ post.title }}
        </a>
    </h3>

    <p>{{ post.excerpt | strip_html | truncate: 180 }}</p>

</article>

{% endfor %}{% endraw %}
