---
layout: post
title: "Four Layers, and Only One Is the Vendor's"
tags:
- OpenFeature
- flagd
- Architecture
author:
- Simon Schrottner
series: "Where OpenFeature Should Go"
image:
  path: /assets/posts/vendor-kit-woodpile.jpg
  width: 1600
  height: 900
  credit: Simon Schrottner
  alt: "Split firewood stacked into a long, even pile at the edge of a forest path."
excerpt_separator: <!--more-->
date: 2026-12-22 08:00:00 +0100
---

> I wrote this post with the help of AI, from my notes on how the pieces of this series fit together.
> Read it as an easy-to-use summary of where the idea stands, which is still an idea.

The last three posts looked at an evaluator, a relay and a provider runtime, one at a time.
Put next to each other, they stop looking like three projects and start looking like layers of one kit, where a vendor brings the engine and gets the rest.

<!--more-->

## Four layers

| Layer | What it does | Vendor-specific? | What exists today |
| ----- | ------------ | ---------------- | ----------------- |
| 1. Engine | the flag format, the rule language, evaluation | yes | flagd-evaluator, GO Feature Flag's TinyGo module |
| 2. Engine host, per language | loads the engine, pooling, memory, binary results, answers on the host | no | the flagd-evaluator wrappers for Go, Java, .NET, JavaScript and Python |
| 3. Provider shell, per language | the OpenFeature provider API, syncing configuration, events, hooks, tracking export | mostly no, only the sync source and its auth | the [provider toolkit]({{ site.url }}{% post_url 2026-12-20-one-runtime-for-every-provider %}) idea, while today every flagd provider repeats it |
| 4. Relay | serves and syncs configuration, and fans it out to many clients | no | [OpenFeature Relay]({{ site.url }}{% post_url 2026-12-18-a-flag-relay-built-from-parts %}) |

Only the bottom layer is the vendor's.
A vendor would ship one compiled engine and maybe a sync adapter, and get providers in five languages with the same behavior, the same speed and the same tests.

Layer 2 is where [the long post about flagd-evaluator]({{ site.url }}{% post_url 2026-12-16-how-flagd-evaluator-got-fast-and-then-small %}) spent most of its time.
The pools, the binary results, the memory work and the Java lock are engine-agnostic, so in a kit they would be paid for once instead of once per vendor.
Python is the honest exception, because flagd-evaluator went native there after wasmtime-py's per-call cost made WASM slower than pure Python, and a kit would need an answer for engines that only ship as WASM.

Layer 3 is the provider toolkit from the last post, with the engine host filling its `LocalEngine` slot.
Layer 4 doesn't care which engine sits below it, because it moves configuration, not decisions.

## Where vendors compete

It's tempting to call this removing the moat, but I think it moves where vendors compete rather than taking their advantage away.
Hand-written evaluation in every SDK is expensive to maintain, and vendors already share it among their own providers.
GO Feature Flag built exactly this for itself, one WASM module embedded in its Python, Java, .NET and JavaScript providers.

The value of a flag vendor is in management, the UI, analytics and experiments, much more than in the evaluator.
A shared kit takes away the cost of building SDKs in many languages, which helps smaller vendors and OpenFeature users most.
Bigger vendors may read it as a threat or as a relief, and that's a question for the community, not one I can settle in code.

If the kit works, some of what vendors sell today stops being a selling point.
Evaluation speed is the same for everyone on the shared layers, and supporting one language or twenty becomes a build step instead of a roadmap.
What's left to compete on is the product, the quality of the UI, how easy flags are to manage, and how well it fits into the systems a team already runs.
So the question for every vendor is whether the transport is its business value, or whether it brings more to the table.
How much vendors want that is the real test of collaboration, because it asks them to give up arguments they sell with today.

## What has to hold first

Four things decide whether this goes anywhere:

- **Naming and governance.** A name like "OpenFeature evaluator kit" or "OpenFeature vendor kit" speaks for the project, so it needs OpenFeature's agreement, through the TC or a proposal, before anyone uses it. Until then, flagd-evaluator stays the honest name.
- **A stable interface.** Today I change the evaluator's exports freely, because nobody else depends on them. Once a second engine does, they need versioning and a conformance suite.
- **Scope.** flagd-evaluator still has open work in its own wrappers and releases, and a kit is a multi-month effort, so the reference engine should be solid first.
- **A second engine before a generic one.** One engine makes every interface look generic. GO Feature Flag is the right test, because a second engine forces the interface to become generic, and its existing Java provider gives a direct before and after.

## Next

The first step is a short design document, with the four layers, the engine interface as it exists today, what in it is flagd-specific, and how GO Feature Flag would map onto it.
I want to share it gradually, first with the people who maintain the engines that would be affected, and then as an OpenFeature proposal.

In parallel, a proof of concept: GO Feature Flag's evaluation compiled to implement the flagd-evaluator exports, run in the Java or Go wrapper, and measured against GO Feature Flag's current provider.
If that works with small changes to the interface, the layers hold.
If it needs a hook that flagd doesn't, the cut is wrong, which is the same test the provider toolkit set for itself.

*As with the last post, this is my idea and not OpenFeature's, and I don't know yet where it should be discussed. If you maintain a flag engine and this sounds useful, or like a threat, I'd like to hear which.*
