---
layout: page
title: Blog
permalink: /blog/
nav: true
nav_order: 4
---

Notes, build instructions, code snippets, and tutorials for students and colleagues.

<div class="post">
  <ul class="post-list">
    {% for post in site.categories.blog %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        <span class="post-meta">{{ post.date | date: "%B %-d, %Y" }}</span>
      </li>
    {% endfor %}
  </ul>
</div>
