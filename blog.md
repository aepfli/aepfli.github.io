---
layout: default
title: Blog
permalink: /blog/
eyebrow: Writing
---

Brain dumps, mostly. Thoughts that needed somewhere to go.
Unstructured by nature, shaped with AI help. The ideas are mine, the readability is a team effort.
Read it like a conversation starter, not a finished argument.

Four series hold the longer threads.
[Left of the Loop]({{ '/series/left-of-the-loop/' | relative_url }}) is a working mental model for how AI shifts the engineering process left, brain-dumped a post at a time.
[Telemetry on Demand]({{ '/series/telemetry-on-demand/' | relative_url }}) asks what happens when telemetry is decided at runtime, lean by default and turned up where something goes wrong.
[Dancing the Limbo]({{ '/series/dancing-the-limbo/' | relative_url }}) is an open, ongoing reflection on the in-between, written from inside the uncertainty after a layoff.
[Where OpenFeature Should Go]({{ '/series/where-openfeature-should-go/' | relative_url }}) collects my notes on an OpenFeature that lets flag vendors focus on managing and evaluating flags, with the rest built once and shared.

<ul class="links">
{% for post in site.posts %}
  {% assign postyear = post.date | date: "%Y" | plus: 0 %}
  {% if postyear >= 2026 %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }} <span class="handle">{{ post.date | date: "%Y-%m-%d" }}</span></a>
    {% if post.question %}<span class="blurb">{{ post.question }}</span>{% endif %}
    {% if post.tags %}
    <ul class="tags">
      {% for tag in post.tags %}
      <li class="tag"><a href="{{ '/tags/' | relative_url }}#{{ tag | slugify }}">{{ tag }}</a></li>
      {% endfor %}
    </ul>
    {% endif %}
  </li>
  {% endif %}
{% endfor %}
</ul>
