---
layout: post
title: "A Flag Relay Built from Parts"
tags:
- OpenFeature
- flagd
- Architecture
author:
- Simon Schrottner
series: "Where OpenFeature Should Go"
image:
  path: /assets/posts/relay-underpass.jpg
  width: 1600
  height: 900
  credit: Simon Schrottner
  alt: "A paved path running under a bridge beside a canal, with graffiti on the walls."
excerpt_separator: <!--more-->
date: 2026-12-18 08:00:00 +0100
---

> I wrote this post with the help of AI, from the relay's README, specification and benchmark runs.
> Read it as an easy-to-use summary of my work on OpenFeature Relay, and the repository has the full detail.

A flag relay syncs flag configuration from somewhere, keeps it, evaluates it and serves it to OpenFeature clients.
flagd is one, and so is every vendor's edge proxy or relay proxy, each built again from scratch.
[OpenFeature Relay](https://github.com/open-feature-forking/openfeature-relay) is my attempt to build that process once, from parts.

<!--more-->

It's a proof of concept in a forking organization, not an OpenFeature or CNCF project, and the TC hasn't endorsed any of it.
If the idea holds up, the pieces are shaped so they can be proposed to flagd later.

## One binary with everything

flagd ships as one binary with every sync provider, file, HTTP, gRPC, Kubernetes, GCS, Azure Blob and S3, every service endpoint and the full OpenTelemetry SDK.
The relay's README counts roughly 700 transitive dependencies in flagd's `core` module, whatever you actually use.
Adding a sync provider or an endpoint means changing flagd itself, and a vendor that wants the same endpoints for its own engine has to start over, which is the cost [the first part of this series]({{ site.url }}{% post_url 2026-12-14-what-makes-a-flag-vendor-special %}) quoted.

## Components and a builder

The relay borrows its shape from the [OpenTelemetry Collector Builder](https://opentelemetry.io/docs/collector/custom-collector/).
A manifest lists the components, the builder generates and compiles a distribution with exactly those in it, and anyone can write a component in their own Go module and build it in without forking.

| Component | What it does |
| --------- | ------------ |
| Sync provider | reads flag configuration from one kind of source |
| Configuration format | validates configuration of one format and keeps it in the store |
| Evaluator | resolves flags from its format's documents, and emits no telemetry |
| Service endpoint | serves flags over a protocol, such as OFREP, flagd's evaluation API or flag sync |
| Middleware | wraps an endpoint, for auth, CORS or rate limits |
| Telemetry provider | tracing and metrics for endpoints and middleware |
| Event sink | delivers configuration changes, evaluations and tracking events elsewhere |

A configuration format and its evaluator ship together as an engine module, and that is how a vendor brings its engine.
Each format keeps its own documents in the store, so flagd's flag model stays flagd's and a vendor's stays the vendor's.
Polling, the store, change events, OFREP with its event stream, flag sync and telemetry are shared by every distribution.

## Distributions

Today's flagd becomes the flagd-full distribution, with the same CLI, configuration, ports and behavior, built by the builder from its manifest.
flagd-sync drops the evaluator and serves validated configuration to in-process providers from one place.
Smaller subsets like flagd-minimal leave out the SDKs a deployment doesn't use.

A vendor distribution puts a vendor's sync provider and engine behind OFREP, in place of the vendor's own edge proxy.
A Flagsmith distribution already exists on `main`, which is the first time the shape was tested with an engine that isn't flagd's.

## What it costs and what it saves

I compared flagd-minimal with released flagd v0.19.0 on one laptop, two rounds with k6 at fixed arrival rates, each server pinned to the same four cores.
Two rounds is thin, so a difference only counts where both rounds agree, and it still isn't a significance test.
The method and the discussion are in [#399](https://github.com/open-feature-forking/openfeature-relay/issues/399).

| | flagd v0.19.0 | flagd-minimal |
| --- | --- | --- |
| Binary size | 115 MiB | 28.2 MiB |
| Idle memory, 100 flags | 64.2 MiB | 24.1 MiB |
| Ready, 10,000 flags | 173 ms | 192 ms |
| OFREP single evaluation at 10,000/s, p50 | 0.087 ms | 0.142 ms |
| OFREP bulk, 100 flags, 10,000/s offered | 7,831/s achieved, p99 332 ms | 9,990/s achieved, p99 4.2 ms |

Most of the gain comes from leaving things out, and most of the loss is in two places, an 11% slower start with 10,000 flags and a higher median for a single OFREP evaluation under heavy load.

The experimental WASM distribution, with [flagd-evaluator]({{ site.url }}{% post_url 2026-12-16-how-flagd-evaluator-got-fast-and-then-small %}) as its evaluator, matches flagd-minimal's latency within a few percent, but takes about a second to become ready and uses more memory than released flagd in every scenario.
That memory is what the end of the evaluator post was about, and it's still open.

## How it's built

The specification came first, written with the AI Unified Process: a vision, requirements, a glossary and use cases.
AI agents write the code in a fixed loop, a planner, an opposer that attacks the plan before any code exists, an implementer and a reviewer, and I approve each plan and can stop any pull request.
flagd's own gates, unit tests, lint, benchmarks and the acceptance suites, have to stay green on every slice, and the repository merges flagd upstream regularly.

There are no releases yet, so trying it means building from source.
The next step is releasing the distributions and component modules, and running the flagd testbed as a distribution of its own.
