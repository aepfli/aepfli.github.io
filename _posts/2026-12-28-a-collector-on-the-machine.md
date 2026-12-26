---
layout: post
title: "A Collector on the Machine"
tags:
- OpenTelemetry
- Observability
- Braindump
author:
- Simon Schrottner
excerpt_separator: <!--more-->
date: 2026-12-28 08:00:00 +0100
---

In [A Full Plate]({% post_url 2026-12-26-a-full-plate %}) I mentioned an idea around [OpenTelemetry](https://opentelemetry.io/) and the companies around Graz.
I want to use this post to dig into it.

<!--more-->

A lot of things are standardized in the industry already.
We have [CAN](https://en.wikipedia.org/wiki/CAN_bus) and other standards to collect telemetry, but I am not sure if there is a standard for sending it over the air, for how to handle batching and sampling, and for what to do on the edge.
OpenTelemetry has been working on this for ages already.
It is hardened and production proven, just not in the IoT space, at least not that I am aware of.

And there are industries, with farming machines, logistics, and more, which rely heavily on telemetry data.
As far as I know, a lot of them use their own software and their own tools, and implement all of it themselves.

But what if we could simply run an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) on the machine and load all this data into an observability tool?
Integration suddenly gets easier.
We only need to make a new sensor work with OpenTelemetry, standardize the data, label it correctly, and use OpenTelemetry from there onward.
Integrating multiple different systems gets easier, and adding new functionality does too.
As OpenTelemetry already handles the data and how to ingest it, there is only the machine part left to figure out, how to get local data into OpenTelemetry.

One module for over the air, maybe even air-gapped, and we already have such solutions.
And a flexibility which might not have been there before.
The Collector could be configured via [OpAMP](https://opentelemetry.io/docs/specs/opamp/), and there could be a flexibility gain, in theory.

I am currently trying to find companies to just chitchat with, to find the problems they have, to see if OpenTelemetry could be a solution, and maybe, just maybe, to explore this path.
I feel like this could also be some kind of research project, but this is way out of my domain.

If you work with telemetry from machines and want to chat, [get in touch]({{ '/#contact' | relative_url }}).
