---
layout: post
title: "One Runtime for Every Flag Provider"
tags:
- OpenFeature
- flagd
- Architecture
author:
- Simon Schrottner
series: "Where OpenFeature Should Go"
image:
  path: /assets/posts/provider-toolkit-boardwalk.jpg
  width: 1600
  height: 900
  credit: Simon Schrottner
  alt: "A wooden boardwalk running straight toward a town, its planks converging in the distance."
excerpt_separator: <!--more-->
date: 2026-12-20 08:00:00 +0100
---

> I wrote this post with the help of AI, from my proposal for a provider toolkit.
> Read it as an easy-to-use summary of the idea, which is still taking shape.

Every OpenFeature provider re-implements the same runtime: connection handling, retries, change events, staleness, caching and telemetry.
Only a few things differ per vendor: how flag data arrives, how it gets evaluated, and where outbound data goes.

This is a proposal for a provider toolkit that fixes the runtime once and makes those few parts pluggable.

<!--more-->

In the [first part of this series]({{ site.url }}{% post_url 2026-12-14-what-makes-a-flag-vendor-special %}) I listed three pieces that could be built once and shared, and the third was "maybe a generic provider".
This post is what that could look like.

*This is my idea, and I don't know yet where it should be discussed or where it should live, as an OFEP, as a prototype in one of the OpenFeature repositories, or somewhere else. If you have thoughts on that, or on the design, I'd like to hear them.*

## The split already exists

flagd's rpc, in-process, file and HTTP modes already share one evaluator.
The Quarkus extension swaps transports and reuses flagd-core, Yggdrasil, Flipt's WASM engine and GO Feature Flag's WASM engine unchanged.
Each vendor has done this split once, by hand.
The toolkit would do it once for everybody.

## Five slots

A provider becomes a composition of five slots:

| Slot | Role | Examples |
| ---- | ---- | -------- |
| Fetcher | gets a full snapshot | HTTP with ETag, file, gRPC `FetchFlags` |
| Notifier | says *when* to fetch, or delivers a snapshot itself | polling, SSE, gRPC sync stream, file watch |
| LocalEngine | holds a snapshot and evaluates in-process | flagd JSON Logic, GO Feature Flag WASM, Yggdrasil |
| RemoteEvaluator | evaluates over the network | flagd rpc, OFREP |
| Exporter (optional) | receives evaluation details and `track()` calls | OpenTelemetry, GO Feature Flag data collector |

The runtime *is* the `FeatureProvider`, and nobody subclasses it.
Between the slots there is one data contract, a `SyncEvent` with a payload, a cursor and metadata.
Transport components deliver raw bytes with a content type, and a codec that belongs to the engine turns them into the engine's format.
One `HttpFetcher` can then serve a flagd configuration, a Flagsmith environment document and a GO Feature Flag configuration alike.

A few principles keep the runtime small:

- **One source per provider instance.** Merging sources stays in the proxy, and two sources means two providers behind the multi-provider.
- **Snapshots only.** No deltas at the runtime level, and a delta-based notifier folds patches into a snapshot itself.
- **Transport is format-agnostic.** Fetchers and notifiers move bytes, and only the codec and the engine know the format.
- **A guest in someone's process.** No listening ports, bounded memory and bounded threads.
- **The exporter only receives.** It never affects evaluation or provider state.

## Fixed runtime rules

The runtime owns the state machine, `NOT_READY`, `READY`, `STALE`, `ERROR` and `FATAL`, and nine rules drive it, from init through apply, disconnect and reconnect to shutdown.
A few of them carry most of the value:

- **Applies are serialized on one loop**, and evaluation never blocks on an apply, because a local engine holds an immutable snapshot behind an atomic reference.
- **A bad payload doesn't break the provider.** A decode failure keeps the last snapshot serving, emits `PROVIDER_STALE` and doesn't advance the cursor, so the next good payload applies.
- **Sources without a version still work.** When a source has no real version, the runtime hashes the raw payload and uses that as the cursor, so a reconnect that delivers the same configuration doesn't apply it again.
- **A disconnect means stale, then error.** The provider keeps serving after a disconnect and moves to `ERROR` only after a configurable grace period, the same knob as flagd's `retryGracePeriod`.
- **Remote evaluation gets a cache and a rate-limit gate**, which honors `Retry-After` and returns the default value without calling the backend.

`track()` is its own API on the provider, and hooks never see it, so outbound data has two flows, evaluation details and track events.
One optional exporter receives both, and the runtime owns the batching, a bounded buffer with a drop policy, retries, flushing on shutdown, and the guarantee that `track()` never blocks the caller.

## How existing providers fit

The proposal maps today's modes onto the slots.
A few of them, to show the shape:

| Provider and mode | Fetcher | Notifier | Evaluation |
| ----------------- | ------- | -------- | ---------- |
| flagd in-process, gRPC sync | optional `GrpcFetcher` | `GrpcSyncNotifier`, carries the payload | `FlagdEngine` |
| flagd in-process, HTTP + SSE | `HttpFetcher` | `SseNotifier`, invalidation only | `FlagdEngine` |
| flagd rpc | none | `GrpcEventNotifier`, changed keys | `RpcEvaluator` (remote) |
| OFREP server | none | none, or polling | `OfrepEvaluator` (remote) |
| GO Feature Flag in-process | `HttpFetcher` | `PollingNotifier` | `GoffWasmEngine` |
| Flagsmith local evaluation | `HttpFetcher` | `PollingNotifier` | `FlagsmithEngine` |

Flagsmith tests the design in three places.
Its offline fallback is the same fallback chain as flagd's file bootstrap, just the other way round, so bootstrap order becomes configuration, not a mode.
Its SDK analytics use the exporter slot with a sink that isn't OpenTelemetry.
And its remote evaluation returns every flag for an identity in one call, so the runtime's cache has to be keyed per flag for flagd and OFREP and per context for Flagsmith.

## Roles, not classes

The interfaces are roles, and a vendor decides how many classes fill them.
A vendor with an existing SDK wraps one client object that fills every slot it covers, flagd rpc shares one gRPC channel between its notifier and its remote evaluator, and flagd in-process splits into one class per slot.
The runtime still calls each role through its own contract, so conformance holds however the code is packaged.

Composition is plain construction:

```java
// flagd in-process: HTTP + SSE, file bootstrap, OTel export
ModularProvider.builder()
    .fetcher(Fetcher.firstOf(List.of(
        new FileFetcher(path), new HttpFetcher(uri))))
    .notifier(new SseNotifier(eventsUri))
    .engine(new FlagdEngine())
    .exporter(new OtelExporter())
    .build();

// OFREP server
ModularProvider.builder()
    .evaluator(new OfrepEvaluator(endpoint))
    .cache(Duration.ofSeconds(30))
    .build();
```

## Conformance once

The toolkit would have contract tests per component: fetchers for cursors, failures and chain order, notifiers for disconnect ordering and staying silent after stop, local engines through the flagd Gherkin suite, and the runtime once, with fakes, for all nine rules.
The Provider TCK then runs outside-in against an assembled provider, and its `@events`, `@stale` and `@caching` scenarios pass by construction.
What's left for the TCK are the backend-contract issues, which is what it is for.

A vendor supplies a fetcher and an engine, runs two small contract suites, and inherits the runtime's conformance.
That's the same idea as the first part of this series, applied to the provider: build the basics together, hardened once, and keep the special parts with the vendor.

## The plan, and what's open

flagd is the first consumer, by extraction, and OFREP the second, in Java first:

1. A Java prototype in java-sdk-contrib with the contracts, `ModularProvider`, and a first set of fetchers, notifiers and engines.
2. Port the flagd in-process resolver and run the flagd Gherkin suite against it unchanged.
3. Build OFREP on `RemoteEvaluator`, where any runtime change only one of the two needs is a design signal.
4. The OpenTelemetry exporter and `track()` support.
5. Contract suites wired into the Provider TCK.
6. Switch the flagd provider behind its existing public API.
7. An OFEP that describes the contracts and runtime rules independently of the language.

None of this is built yet, and some questions are still open:

- **Static context**, on web and mobile, where a context change has to trigger a fetch, which changes the `Fetcher` signature.
- **Cache granularity** for remote evaluators, per flag or per context.
- **Ordering**, because cursors are only compared for equality, so an older replica's snapshot after a reconnect gets applied.
- **Context in exports**, and whether redaction belongs to the runtime or to the exporter.
- **The thread model outside the JVM**, where the OFEP would specify serialized apply and non-blocking evaluation and leave the mechanism to each language.
- **Component API versioning**, which needs a rule before the first external component exists, and which was the OpenTelemetry Collector's largest ongoing cost.

And one test for the whole idea: if flagd needs a runtime hook that OFREP doesn't, the cut is wrong.
