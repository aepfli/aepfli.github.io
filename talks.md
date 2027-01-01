---
layout: default
title: Talks
permalink: /talks/
eyebrow: Speaking
---

I speak regularly on feature flagging, observability, developer experience, and the craft of open standards, and I'm available to hire for conferences, meetups, and in-house sessions. Every public recording is collected in one [YouTube playlist](https://www.youtube.com/playlist?list=PLaXAUTJVYhCw), and slides and abstracts for most talks live on [Sessionize](https://sessionize.com/simon-schrottner).

<figure class="stage-photos">
  <img src="{{ '/assets/stage/kcd-sofia-2026.jpg' | relative_url }}" width="2000" height="1334" loading="lazy" alt="Simon in a straw hat and lederhosen on the main stage at KCD Sofia 2026, a co-speaker across the stage, the audience in silhouette">
  <img src="{{ '/assets/stage/devoxx-belgium-2026-portrait.jpg' | relative_url }}" width="1334" height="2000" loading="lazy" alt="Simon mid-sentence on stage at Devoxx Belgium 2026, clicker in hand">
  <figcaption>KCD Sofia and Devoxx Belgium, 2026.</figcaption>
</figure>

{% assign upcoming = site.data.talks | where: "section", "upcoming" %}
{% if upcoming.size > 0 %}

## Upcoming

{% include talk-list.html items=upcoming %}
{% endif %}

## Book me for your event

I take the stage as a CNCF Ambassador, an AAIF Ambassador, and an OpenFeature maintainer and technical steering committee member, which means the talks come from inside the projects rather than from the outside looking in. Every session is built around something I've actually had to make work in production, never a vendor pitch and never a slide deck read aloud.

### Topics I speak on

<dl class="split-list">
  <dt>Feature flagging</dt>
  <dd>Flags that survive contact with production: patterns, failure modes, and OpenFeature.</dd>

  <dt>Observability</dt>
  <dd>Release confidence with OpenTelemetry, and what SREs actually need to see.</dd>

  <dt>Developer experience</dt>
  <dd>Platform engineering, and the plumbing that decides whether shipping is a strength or a tax.</dd>

  <dt>Open standards</dt>
  <dd>Vendor neutrality, and the governance that keeps them honest.</dd>

  <dt>Agents at runtime</dt>
  <dd>Which model answers, what an agent is allowed to do, and the switch that turns it off, with OpenTelemetry and OpenFeature.</dd>

  <dt>Engineering with agents</dt>
  <dd>Shifting engineering left, the <a href="{{ '/series/left-of-the-loop/' | relative_url }}">Left of the Loop</a> thesis.</dd>
</dl>

### Formats

<dl class="split-list">
  <dt>Conference session</dt>
  <dd>30&ndash;45 minutes, or a lightning talk.</dd>

  <dt>Keynote</dt>
  <dd>Including co-delivered keynotes, which I enjoy more than the solo kind.</dd>

  <dt>Workshop</dt>
  <dd>Hands-on, half or full day.</dd>

  <dt>Meetup or user group</dt>
  <dd>Talk, podcast, or panel.</dd>

  <dt>In-house session</dt>
  <dd>Same material, tuned to your stack and your problems.</dd>
</dl>

### Practicalities

<dl class="split-list">
  <dt>Language</dt>
  <dd>English or German (native), and I'll happily do a German-language keynote.</dd>

  <dt>Travel</dt>
  <dd>Based in Austria, and I travel for the right event wherever it is.</dd>

  <dt>Fees</dt>
  <dd>Community conferences, meetups, and CNCF events are usually travel-only. Corporate events and in-house sessions are paid engagements, so <a href="{{ '/services/' | relative_url }}">ask me</a>.</dd>

  <dt>Fit</dt>
  <dd>Give me a rough audience profile and I'll tell you honestly whether one of my sessions fits, or propose something that does.</dd>
</dl>

<p class="cta">
  <a href="mailto:simon@schrottner.at" class="cta-button">Invite me to speak</a>
  <a href="https://calendar.app.google/XiivjTTvJAGM9mkE8" class="cta-button cta-button-secondary">Book a call</a>
  <a href="https://sessionize.com/simon-schrottner" class="cta-button cta-button-secondary">Session catalogue</a>
  <a href="https://www.youtube.com/playlist?list=PLaXAUTJVYhCw" class="cta-button cta-button-secondary">Watch the recordings</a>
</p>

## Featured

<div class="featured">
  <h3>OpenFeature as a Control Plane for OpenTelemetry</h3>
  <p class="meta">KubeCon + CloudNativeCon NA 2026 · Salt Lake City · with Juliano Costa</p>
  <p>Telemetry settings read from flagd through OpenFeature, so sampling and detail can be turned up for the one request that failed and back down again, per service and without a redeploy. I played the OpenFeature person, Juliano the OpenTelemetry one, and we spent the end asking the room where this belongs.</p>
  <p><a href="https://www.youtube.com/watch?v=tvc7MmpJ82Y">Watch the recording on YouTube →</a> · <a href="{% post_url 2026-11-12-openfeature-as-a-control-plane-for-opentelemetry %}">Read the write-up →</a></p>
</div>

<div class="featured">
  <h3>OpenFeature's Positive Impact on Confidence at Dynatrace</h3>
  <p class="meta">OpenFeature Summit @ KubeCon EU 2025 · London · with Todd Baert</p>
  <p>How OpenFeature changed the way we ship at Dynatrace, including the OpenTelemetry integration that gave SREs real visibility into flag evaluation in production.</p>
  <p><a href="https://www.youtube.com/watch?v=pvjmPTTyCfc">Watch the recording on YouTube →</a></p>
</div>

## 2026

{% assign conf2026 = site.data.talks | where: "section", "conference" | where: "year", "2026" %}
{% include talk-list.html items=conf2026 %}

## 2025

{% assign conf2025 = site.data.talks | where: "section", "conference" | where: "year", "2025" %}
{% include talk-list.html items=conf2025 %}

## Meetups & community

{% assign meetups = site.data.talks | where: "section", "meetup" %}
{% include talk-list.html items=meetups %}

## Organizing & community

{% assign organizing = site.data.talks | where: "section", "organizing" %}
{% include talk-list.html items=organizing %}

## Interviews & mentions

{% assign mentions = site.data.talks | where: "section", "mention" %}
{% include talk-list.html items=mentions %}

---

Want me to speak at your event? [Get in touch](mailto:simon@schrottner.at) with the date, the audience, and roughly what you want them to walk away with. I'll come back honestly about whether I'm the right fit.
