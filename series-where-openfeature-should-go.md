---
layout: default
title: "Where OpenFeature Should Go"
permalink: /series/where-openfeature-should-go/
eyebrow: The series
---

What if a flag vendor only had to build what makes it special?

I feel like OpenFeature has to evolve to a state where it helps vendors focus on their core business.
What is special about each vendor is their approach to managing flags and their evaluation engine, and the rest, the transport, the proxy and the provider, could be standardized.

These posts explore that idea, with experiments like flagd-evaluator and OpenFeature Relay, and collect my notes along the way.

{% assign parts = site.posts | where: "series", "Where OpenFeature Should Go" | sort: "date" %}
<ul class="links">
{% for part in parts %}
  <li>
    <a href="{{ part.url | relative_url }}">{{ part.title }} <span class="handle">{{ part.date | date: "%Y-%m-%d" }}</span></a>
  </li>
{% endfor %}
</ul>
