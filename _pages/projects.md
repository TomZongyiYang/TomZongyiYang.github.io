---
layout: page
title: projects
permalink: /projects/
description:
nav: true
nav_order: 2
---

{% assign sorted_projects = site.projects | sort: "importance" %}

{% for project in sorted_projects %}
<div class="mb-4">
  <div class="d-flex flex-wrap justify-content-between">
    <div style="flex: 1 1 20rem"><a href="{{ project.url | relative_url }}" style="font-weight: 500">{{ project.title }}</a></div>
    <div>{{ project.period }}</div>
  </div>
  <div><em>{{ project.organization }}</em></div>
  <div>{{ project.description }}</div>
</div>
{% endfor %}
