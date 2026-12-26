---
layout: post
title: "A Collector on the Machine"
tags:
- OpenTelemetry
- Observability
- Braindump
author:
- Simon Schrottner
image:
  path: /assets/posts/a-collector-on-the-machine.jpg
  width: 1600
  height: 900
  credit: Simon Schrottner
  alt: "Hundreds of blue and white lights strung overhead at night, receding into a single bright point."
excerpt_separator: <!--more-->
date: 2026-12-28 08:00:00 +0100
---

In [A Full Plate]({% post_url 2026-12-26-a-full-plate %}) I mentioned an idea around [OpenTelemetry](https://opentelemetry.io/) and the companies around Graz.
It is still only an idea, and this post is me thinking it through in public.

<!--more-->

## What is already standardized

Machines have been producing telemetry for a long time, and a lot of it is standardized.
[CAN](https://en.wikipedia.org/wiki/CAN_bus) moves the signals around inside the machine, farming equipment builds [ISOBUS](https://en.wikipedia.org/wiki/ISO_11783) on top of it, and construction fleets have [ISO 15143-3](https://www.iso.org/standard/90851.html) for getting telematics data out of a vendor's cloud, from one server to another.

What I can't find is a shared answer for the part in between, the way from the machine to the backend.
How to batch, how to sample, what to do on the edge when the connection is gone, and how to change any of that later.
As far as I know, a lot of companies with farming machines, logistics fleets, and similar equipment write that software themselves, with their own tools and their own formats, often on top of MQTT.

OpenTelemetry is an open source project in the [Cloud Native Computing Foundation](https://www.cncf.io/projects/opentelemetry/), a vendor-neutral standard for how telemetry is produced, transported, and processed, and practically every observability vendor supports it.
It has been working on exactly this part for years.
It is hardened and production proven, and it [shows up on edge devices](https://developers.redhat.com/articles/2025/05/29/boost-red-hat-device-edge-observability-opentelemetry) already.
In factories there is [OpenTelemetry Industrial](https://github.com/otel-industrial), a community group with experimental Collector receivers for Modbus and EtherNet/IP.
On farm machines or other mobile machines I have not found anything yet.

## What if the machine ran a Collector

What if we could simply run an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) on the machine and load all this data into an observability tool?

Integration suddenly gets easier.
A new sensor only has to speak OpenTelemetry, with its data standardized and labeled correctly, and everything from there onward is OpenTelemetry.
Integrating multiple different systems gets easier, and adding new functionality does too.
The same data can go to several destinations at once, the manufacturer's portal and the operator's own tooling, without a custom integration for each.

Since September 2026 the [EU Data Act](https://www.matheson.com/insights/the-data-act-access-by-design-requirement-comes-into-force/) requires new connected products to give users access to their data by design, and it does not say how, so that question is on the table anyway.
OpenTelemetry already handles the data and how to ingest it, so the only part left to figure out is the machine side, how to get local data into the Collector.

It could even take care of time synchronization.
Instead of making every system on the machine agree on a clock, the Collector could stamp the data with the time it receives it, one clock for the whole machine.
That is not exact, and for many signals it might be exact enough.

The rest is one module for the way over the air, maybe even for air-gapped setups, and solutions for that exist already.
The Collector can be [built with only the parts a device needs](https://opentelemetry.io/docs/collector/extend/ocb/), and it could be configured remotely via [OpAMP](https://opentelemetry.io/docs/specs/opamp/).
That would be a flexibility which might not have been there before, changing what a machine in the field reports without touching the machine.
In theory.

## Where I am with this

All of this is theory, and it is not my daily domain any more.
About 13 years ago I worked at Ecovas.
CAMOS devices sat in the vehicles, waste disposal trucks, police cars, and others, and read from the CAN bus.
[Sledenje](https://www.sledenje.com/en/), a fleet management and telematics platform, was the software on the other end that ingested the data.
In projects with two waste collection companies, one in Styria and one in Serbia, we used that data to analyze patterns and optimize routing.

That was long before OpenTelemetry existed, and I have not looked at how it is done since.
There are probably good reasons why things are the way they are, bandwidth, hardware, certification, and I would like to hear them.
Any serious attempt would have to be measured against what runs today, on data volume, on loss, on recovery after an outage, and on what the hardware can carry.

So I am currently trying to find companies to just chitchat with, to learn what problems they have, to see if OpenTelemetry could be a solution, and maybe, just maybe, to explore this path together.
I feel like this could also be a research project, with a university as a partner and research funding behind it, which would make it a smaller bet for a company to say yes to.

If you work with telemetry from machines and want to chat, [get in touch]({{ '/#contact' | relative_url }}).
