---
layout: page
title: Tags
permalink: /tags/
nav: false
---

{% assign tags_list = site.tags | sort %}

{% for tag in tags_list %}
  {% assign tag_name = tag[0] %}
  {% assign posts = tag[1] %}
  ## {{ tag_name }}

  <ul>
    {% for post in posts %}
      <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> <span class="post-meta">{{ post.date | date: "%Y" }}</span></li>
    {% endfor %}
  </ul>
{% endfor %}
