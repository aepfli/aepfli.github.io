---
layout: post
title: "What Makes a Flag Vendor Special"
tags:
- OpenFeature
- flagd
author:
- Simon Schrottner
series: "Where OpenFeature Should Go"
image:
  path: /assets/posts/what-makes-a-flag-vendor-special.jpg
  width: 1600
  height: 900
  credit: Simon Schrottner
  alt: "A narrow cobbled lane beside an old wall built from stones of every shape and color."
excerpt_separator: <!--more-->
date: 2026-12-14 08:00:00 +0100
---

OpenFeature gave applications one way to ask for a flag.
I feel like it has to evolve from there, to a state where it helps vendors focus on their core business.

<!--more-->

## Two things are special

In the end, what is special about each vendor is two things: their approach to managing flags, and their evaluation engine.
The rest looks the same from vendor to vendor.
Everybody uses the same transport and the same ways of communicating, and only the evaluation and the format of the flags differ.

flagd fits that picture better than it first looks.
It is a format and an engine, more than a whole provider, and the format doesn't define the transport, whether that is gRPC, HTTP, or a protocol of your own.

The [OpenFeature Relay README](https://github.com/open-feature-forking/openfeature-relay) names the cost of that: "A vendor that wants OFREP, flag sync, event streams and telemetry for its own flag engine has to build all of it again."

Vendors also differ in what happens around an evaluation, data enrichment and the like.
OpenFeature already has concepts for that: hooks, event listeners and the Track API.

## The rest could be standard

I see three pieces that could be built once and shared:

- **A generic way to build a multi-language evaluation engine.** [flagd-evaluator](https://github.com/open-feature/flagd-evaluator) does this for flagd, one Rust core with thin wrappers for Go, Java, .NET, JavaScript and Python.
- **A generic way to build a proxy.** [OpenFeature Relay](https://github.com/open-feature-forking/openfeature-relay) is an experimental way to build flagd from components, inspired by the [OpenTelemetry Collector Builder](https://opentelemetry.io/docs/collector/custom-collector/).
- **Maybe a generic provider**, with pluggable connectors, notifiers, tracking options and evaluations.

A vendor would bring its management approach and its engine, and plug them into the parts everybody shares.

The benefit goes beyond saving work.
As a community, we can harden the transports together, instead of every vendor running into the same issues again.
OpenFeature would provide the tools to build your own solution, in a hardened way, and you pick the tools for your job.
It's a collaborative effort to get the basics running, and it still holds the door open for innovative approaches, just without the moat.

## Collecting notes

I want to explore this in public, and this series is where I collect my notes along the way.
The next part, in two days, is a long look at how flagd-evaluator got fast, and then small, the first of those pieces.
