---
layout: post
title: "How flagd-evaluator Got Fast, and Then Small"
tags:
- OpenFeature
- flagd
- WebAssembly
- Rust
- Performance
author:
- Simon Schrottner
series: "Where OpenFeature Should Go"
image:
  path: /assets/posts/how-flagd-evaluator-got-fast.jpg
  width: 1600
  height: 900
  credit: Simon Schrottner
  alt: "A climber in a yellow helmet sits on a via ferrata ledge, reading a route guide, above a forested valley."
excerpt_separator: <!--more-->
date: 2026-12-16 08:00:00 +0100
---

> I wrote this post with the help of AI, from the pull requests, issues and benchmark runs in the repository.
> Read it as an easy-to-use summary of my work on flagd-evaluator, and the linked sources have the full detail.

Every flagd provider carries its own JSON Logic evaluator, one per language, and they don't always agree.
[flagd-evaluator](https://github.com/open-feature/flagd-evaluator) replaces them with one Rust core and thin wrappers for Go, Java, .NET, JavaScript and Python.
The first WebAssembly version was about 200 times slower than the native Java evaluator on the simplest flag.

This is the slow version of what happened between that number and today, small tweaks included, mostly because I find the path more interesting than the result.

<!--more-->

Every number below comes from a pull request description, an issue, or a benchmark run, and I name which, with its commit where the source gives one.
Many of the pull request comparisons ran on a busy laptop, and their authors said to trust the ratios and not the absolute times, so I quote them as ratios.
PR numbers before March 2026 point at the old fork, [open-feature-forking/flagd-evaluator](https://github.com/open-feature-forking/flagd-evaluator), and later ones at the repository under open-feature, because the numbering restarted when it moved.

The unified benchmark suite on [issue #61](https://github.com/open-feature/flagd-evaluator/issues/61) uses short names, and they come back often:

| Id | Scenario |
| -- | -------- |
| U1 | a static flag |
| U2 | a targeting rule, small context |
| U3 | a targeting rule, large context (106 attributes) |
| U4 / U5 | a fractional rule, a semver rule |
| U6 / U7 | U2 on 4 threads, U3 on 16 threads |
| M1 | memory after loading 10,000 flags |
| L1 | time to load 1,000 flags |

## The problem: one evaluator per language

flagd flags are JSON documents with targeting rules written in JSON Logic, plus a few flagd operators like `fractional` for percentage rollouts and `sem_ver` for version checks.
Every provider that evaluates in-process needs an implementation of all of it: json-logic-java in Java, a Go JSON Logic library, a .NET one, a JavaScript one, a Python one.

Five implementations of the same semantics drift.
An analysis linked from [fork issue #108](https://github.com/open-feature-forking/flagd-evaluator/issues/108) lists the differences it found: the JavaScript `fractional` divided the hash by `2^31` where the others used `2^31 - 1`, semver parsing differed, and custom operators returned `false` on an error in one language and `null` in another.
None of these is dramatic on its own, but each one can bucket the same user differently depending on which language served the request.

## The idea: one core, thin wrappers

One Rust core does the evaluation, built on [datalogic-rs](https://github.com/cozylogic/datalogic-rs) with the flagd operators on top.
It compiles to a WebAssembly module that every runtime can load, and each language gets a thin wrapper that hands it flags and contexts.
The README says it in one line: "one implementation, one test suite, the same results everywhere."

The test suite is the part that makes the promise checkable.
The core writes its results for a set of fixtures to a golden file, `tests/fixtures/evaluation-golden.jsonl`, and every wrapper compares its own results against that file field by field.
On top of that, the core runs the Gherkin scenarios of the [flagd testbed](https://github.com/open-feature/flagd-testbed), and the Java and Go wrappers run flagd's own API test kit.

## Others got there first

Two other projects compile their flag evaluation once and embed it in their providers.
Spotify's [Confidence](https://confidence.spotify.com/) open-sourced [confidence-resolver](https://github.com/spotify/confidence-resolver), Apache-2.0 licensed and marked beta, described in its README as "the Confidence flag resolver implemented in Rust, local-resolve OpenFeature Providers and edge-compatible resolver runnables".
Its [local resolver docs](https://confidence.spotify.com/docs/flags/local-resolver) explain the model: "The provider fetches all flag and segment state from Confidence and stores it locally. Flag evaluations happen in-process."
The Go provider runs the WASM resolver on wazero, the Java provider on Chicory and the Python provider on wasmtime, while the Rust provider uses the resolver natively.

[GO Feature Flag](https://gofeatureflag.org/) compiles its evaluation logic with TinyGo, and its [`cmd/wasm` README](https://github.com/thomaspoignant/go-feature-flag/tree/main/cmd/wasm) says the binaries are "embedded by the OpenFeature in-process providers (Python, Java, .NET, JavaScript) to evaluate flags without calling the relay proxy".
It arrived with [PR #3413](https://github.com/thomaspoignant/go-feature-flag/pull/3413) in May 2025, to "ensure we are doing the evaluation the same way in all the providers".

Same idea, same motivation.
What differs for flagd-evaluator is what it evaluates and how it checks itself: flagd's own semantics and custom operators, one golden file that every wrapper has to match plus the flagd testbed, and an integration picked per language by benchmark, which is how Python ended up with a native binding instead of WASM.

## One repository, real artifacts

The core, all five wrappers, the golden results and the Gherkin tests live in one repository, so a change to the core and its effect on every wrapper land in the same pull request.
The WASM module is committed, and [CONTRIBUTING.md](https://github.com/open-feature/flagd-evaluator/blob/main/CONTRIBUTING.md) is strict about it: after changing Rust code, a dependency, the build flags or the toolchain, "copy it to the committed `flagd_evaluator.wasm` and `go/flagd_evaluator.wasm` in the same PR. The `wasm-staleness` job of the CI workflow fails when either differs from its own build."
That only works because the build is reproducible.
The toolchain is pinned, and [#123](https://github.com/open-feature/flagd-evaluator/pull/123) remaps local paths out of the binary, "so the same commit builds a byte-identical WASM on every machine".

The wrappers get released as packages of their own language.
Go was the first, and it needed a detail I didn't know before: as [#127](https://github.com/open-feature/flagd-evaluator/pull/127) puts it, "Go resolves a module in a subdirectory only from tags prefixed with that directory", so the module is tagged `go/v0.3.0` and not `flagd-evaluator-go-v0.3.0`, which `go get` would ignore.
[#129](https://github.com/open-feature/flagd-evaluator/pull/129) gave every package the same pattern, and [#130](https://github.com/open-feature/flagd-evaluator/pull/130) released only Go for now, keeping the others unreleased "until we decide to publish them".
The relay I measure further down pins `github.com/open-feature/flagd-evaluator/go v0.3.0` in its `go.mod` like any other Go dependency.

Copying the `.wasm` file into each SDK repository was the obvious alternative, and the reason I didn't is versions.
WASM has no artifact storage that every language can consume, so a copied module is a file without a version, and after a few updates nobody can say which evaluator a given SDK is running.
With one repository, the evaluator ships inside a package of the language, the Go module today and the other languages' packages once they're published, so the version of that dependency tells you which evaluator you have, anywhere in your stack.
Updating it is an ordinary dependency bump, which Renovate opens on its own.

GO Feature Flag went the other way and publishes its WASM files to a separate [wasm-releases](https://github.com/go-feature-flag/wasm-releases) repository, which its providers load as a Git submodule.

## December 2025: the first WASM and what it cost

The first version came together on December 1, 2025.
On December 2 it already needed a fix, because Chicory, the pure-Java WASM runtime, refused to load it.
The module imported seven wasm-bindgen functions it expected a JavaScript host to provide, and the cause, according to [fork #10](https://github.com/open-feature-forking/flagd-evaluator/pull/10), was "`chrono` (via `datalogic-rs`) enabling `wasmbind` by default, not serde as originally suspected".
The fix got the module down to zero imports, for a while.

A week later, a one-line commit switched on SIMD in the `wasm-opt` release step.
It didn't survive.
A year later, [#106](https://github.com/open-feature/flagd-evaluator/pull/106) removed `wasm-opt` from the release, because "with `-O3` it inserted v128 instructions that Endive Redline can't compile", and today the build turns SIMD off explicitly.

The first real numbers came with the Java library in [fork #57](https://github.com/open-feature-forking/flagd-evaluator/pull/57) on January 1, measured with JMH (the PR doesn't say on which machine):

| Scenario | json-logic-java | WASM |
| -------- | --------------- | ---- |
| Simple flag, no targeting | 0.019 µs | 3.88 µs |
| Targeting, small context | 3.66 µs | 14.2 µs |
| Targeting, 1000+ attributes | 345 µs | 1592 µs |

About 200 times slower on a static flag, about four to five times slower on targeting.
The PR's own conclusion was that "~4µs per evaluation is acceptable. The consistency benefits outweigh the performance difference."
It also called the 3–4 µs per call "unavoidable", the word in this story that aged worst.

## February 2026: answering on the host

A static flag has one answer, whatever the context.
[Fork #68](https://github.com/open-feature-forking/flagd-evaluator/pull/68) pre-evaluates static and disabled flags when the configuration loads and lets the Java wrapper keep the answers in a map, so asking for one never enters WASM at all.
The PR only gives expected numbers, so I'll leave its table out.
The follow-up docs PR, [fork #69](https://github.com/open-feature-forking/flagd-evaluator/pull/69), measured the cached simple flag at 0.020 µs against json-logic-java's 0.023 µs.

The second trick is to stop sending context the rule never reads.
[Fork #70](https://github.com/open-feature-forking/flagd-evaluator/pull/70) extracts the keys each rule needs from the compiled rule, `requiredContextKeys`, and the wrapper serializes only those.
For a 1,000-attribute context and a rule that checks two fields, the context JSON "shrinks from ~50KB to ~200 bytes", and the large-context targeting benchmark went from 2,935 µs to 17.9 µs.
Before that change, the WASM evaluator had been five times slower than json-logic-java on large contexts, because it serialized every attribute, copied it into WASM memory and parsed it in Rust, and only then looked at two of them.

The same idea came back in December 2026, when [#98](https://github.com/open-feature/flagd-evaluator/pull/98) filtered the context in the Python binding before converting it, and a targeting rule with 106 attributes went from 27.0 µs to 0.64 µs.
[#101](https://github.com/open-feature/flagd-evaluator/pull/101) did it in the native Rust API and fixed the key extraction on the way, which had dropped keys that a rule reads through a dynamic `var`, `missing` or dotted paths.

The wrappers for Go, .NET and JavaScript arrived in February too, and with them the cross-language benchmark comparison, fork #101, which later moved to #61 and is what every later change got measured against.

## Picking the integration per language

Python was where "one WASM module everywhere" stopped holding.
The first Python binding, in December 2025, was native, through PyO3, and its README claimed it was "5-10x" faster than WASM, without data behind it.
[Fork #73](https://github.com/open-feature-forking/flagd-evaluator/pull/73) built the WASM wrapper anyway to compare the three options:

| Scenario | PyO3 | WASM (wasmtime-py) | pure Python |
| -------- | ---- | ------------------ | ----------- |
| Static flag, empty context | 140 ns | 350 ns | 250 ns |
| Targeting, 110 attributes | 1.5 µs | 103 µs | 3.4 µs |

In its words, "wasmtime-py's per-call overhead (~100 µs) dominates, making it slower than both PyO3 and pure Python for all scenarios."
So Python got the native binding, the WASM wrapper stayed as a comparison column, and the README now says "the runtime is chosen per language by benchmark".
Everywhere else it is WASM: wazero in Go, Wasmtime in .NET, the built-in engine in Node, and Chicory in Java, later replaced by Endive with its Redline native-code backend.

## December 2026: the boundary diet

The repository moved to open-feature in March, and then not much happened until December, when most of the work in this post landed within about a week.

The first question was where a call's time actually goes.
[Issue #135](https://github.com/open-feature/flagd-evaluator/issues/135) measured it in Node: "of a ~300 ns WASM call, datalogic itself takes only ~40 ns. Context JSON parse is ~100 ns, and building and serializing the result ~115 ns."
Its rule of thumb became the theme of the month: "the engine is rarely the bottleneck."
The other finding was that a crossing between host and WASM costs very different amounts per runtime, "nearly free in V8 (3–4 ns), but … ~110–130 ns on Endive Redline".

**Per-call allocations.**
Each wrapper got its own pass over the host side of the call.
In Go, [#142](https://github.com/open-feature/flagd-evaluator/pull/142) took a targeted evaluation from 11 allocations to one and from 664–736 B to 48–112 B, with a geomean of −23% on a machine whose load average sat between 3.3 and 14.2.
In .NET, [#139](https://github.com/open-feature/flagd-evaluator/pull/139) cut U2 from 592 B to 120 B per call and its time to 0.71× of before.
In JavaScript, [#133](https://github.com/open-feature/flagd-evaluator/pull/133) found that `TextEncoder` and `TextDecoder` cost more than the WASM call itself and encoded and decoded directly in WASM memory, which brought U2 to 0.53× on a quiet pair of runs.
The Java one, [#141](https://github.com/open-feature/flagd-evaluator/pull/141), had the most surprising finding: the same evaluation took 1,586 ns with a pool of one instance and 3,462 ns with a pool of 16.
With Redline, each instance gets its own 26 MB copy of the compiled native code, and the FIFO pool handed every call the instance that had been idle longest, so "the i-cache, iTLB, branch predictors and data caches all start cold on every call".
Keeping a thread on the instance it used last, plus fewer copies, took U2 to 0.69× on JDK 21.

**One number instead of a JSON result.**
Every evaluation used to return a JSON object with value, variant, reason and error code, which the host then parsed.
[#138](https://github.com/open-feature/flagd-evaluator/pull/138) replaced it with a single `i32`: a few bits for the reason, a few for the error code, and 24 bits for the index of the variant.
The host builds a variant table once when the configuration loads and turns the index back into a value with it.
The index gets 24 bits and not 16 because "2^24 distinct variant names take more than the 100 MB `MAX_CONFIG_BYTES`", so no loadable configuration can overflow it, and there is no overflow path to test.

Every wrapper adopted it in its own PR, each measured on a busy machine, so these are ratios against the PR before:

| Wrapper | PR | U2 after / before |
| ------- | -- | ----------------- |
| JavaScript | [#138](https://github.com/open-feature/flagd-evaluator/pull/138) | 0.35× |
| Python (WASM) | [#145](https://github.com/open-feature/flagd-evaluator/pull/145) | 0.60× |
| Java | [#146](https://github.com/open-feature/flagd-evaluator/pull/146) | 0.70× |
| .NET | [#140](https://github.com/open-feature/flagd-evaluator/pull/140) | 0.71× |
| Go | [#144](https://github.com/open-feature/flagd-evaluator/pull/144) | 0.52–0.87× on U2–U5, not significant with three samples |

The Python number has a neat explanation: the binary path drops one call into wasmtime-py, a `dealloc`, and that call alone cost about 12 µs.

**Cleaning up behind it.**
[#150](https://github.com/open-feature/flagd-evaluator/pull/150) removed the old JSON evaluation exports and replaced the parity tests between them with the golden file.
[#151](https://github.com/open-feature/flagd-evaluator/pull/151) stopped the core from building a full result struct just to encode it, and native U2 went from 216 ns to 166 ns.
[#153](https://github.com/open-feature/flagd-evaluator/pull/153) moved the `$flagd` properties, the flag key and the evaluation timestamp, into the core and passes the timestamp as an argument.
Until then the module still imported one host function to read the clock, so after #153 it "imports nothing", the promise fork #10 had made a year earlier.
[#208](https://github.com/open-feature/flagd-evaluator/pull/208) then removed the shims that the Java, JavaScript and .NET wrappers still registered for imports that no longer existed.

**One idea that didn't ship.**
The next cost after the result was the context, still JSON on the way in.
A prototype sent it in a binary encoding instead, and in JavaScript U2 went from 723 ns to 470 ns ([#135](https://github.com/open-feature/flagd-evaluator/issues/135), discussed in [issue #159](https://github.com/open-feature/flagd-evaluator/issues/159)).
The recommendation in #135 was "don't roll the binary context out to all wrappers": it found at least one real semantic difference, lone surrogates in strings, and the gain disappeared in JavaScript on a realistic mixed context.
A second context path that behaves slightly differently is the kind of drift the project exists to remove.

The quiet runs on #61 show what the diet added up to.
Java on JDK 21 went from 2.86 µs on U2 at `8e91b98` to 767 ns at `09d3a26` and 652 ns at `11a8d57`.
Go went from 1.51 µs to 949 ns to 538 ns over the same three runs, against 14.2 µs for flagd/core in the last one.
The "unavoidable" 3–4 µs was mostly the host's own work around the call.

## Pools and the compile cache

A WASM instance runs one call at a time, so the multithreaded wrappers keep a pool of them.
The Java pool came first, in February, with [fork #104](https://github.com/open-feature-forking/flagd-evaluator/pull/104) replacing a single synchronized instance with one instance per CPU.

In December, [#162 to #169](https://github.com/open-feature/flagd-evaluator/pull/164) made the pools elastic, spawning new instances from a snapshot and replacing them when the flags change, with a default of 2 to 4 instances.
The memory came down a lot, and on the next #61 run at `d398ed5` Go went from 819 MB to 177 MB in M1.
Throughput under contention came down too: Java U7 fell from 1.10 to 0.57 M/s on JDK 21.

The default maximum of 4 was the trap.
[Issue #178](https://github.com/open-feature/flagd-evaluator/issues/178) measured Go's U7 at 916 ns per operation with the default pool and 86 ns with 16 instances, and found the waiting path under contention slower than no pool at all.
The fix was the boring one: default the maximum to the CPU count, in Go ([#179](https://github.com/open-feature/flagd-evaluator/pull/179)), in .NET ([#180](https://github.com/open-feature/flagd-evaluator/pull/180), U7 1.84 → 3.18 M/s) and in Java ([#206](https://github.com/open-feature/flagd-evaluator/pull/206), measured later at 0.57 → 1.04 M/s).

Go had already found a different pool cost.
[#152](https://github.com/open-feature/flagd-evaluator/pull/152) profiled about 42% of the samples in locks and channel operations and put a `sync.Pool` in front of the channel, so a goroutine usually gets back an instance that is still warm in its CPU cache.
In the quiet #61 run, U7 went from 1.51 to 16.5 M/s, 10.9×.

**The compile cache.**
In the original stateful mode, every pool instance holds a full copy of the flag state, which is what made memory grow with the pool.
Compile-cache mode keeps the flags on the host and has each instance compile a rule the first time it sees it.
[Issue #173](https://github.com/open-feature/flagd-evaluator/issues/173) measured the trade on `11a8d57`: M1 in Go 819 MB stateful against 138 MB with the cache, in .NET 770 MB against 110 MB, at a cost of "up to ~15 % U2 on JDK 21 (≈ 0 on JDK 25, 2–3 % in Go and .NET)".
[#177](https://github.com/open-feature/flagd-evaluator/pull/177) made it the default in Go, Java and .NET.

A few smaller Go changes came after:

- [#283](https://github.com/open-feature/flagd-evaluator/pull/283) shares the compiled module between evaluators in a process, and the second evaluator starts in 25–28 ms instead of about a second.
- [#284](https://github.com/open-feature/flagd-evaluator/pull/284) adds prepared flags for hosts that keep their own flag store, and preparing one flag went from 10.2 ms and 15.4 MB to 57 µs and 5.5 KB.
- [#293](https://github.com/open-feature/flagd-evaluator/pull/293) evaluates many flags with one pool checkout and one context parse, 34× faster for 1,006 flags under oversubscription, on a machine the PR itself calls busy.

Not every change made things faster.
[#204](https://github.com/open-feature/flagd-evaluator/pull/204) found that Go and .NET handed out the cached result object for static flags, and a caller that modified it changed every later evaluation.
Returning a fresh copy took Go's U1, the static flag, from about 8 ns to 54 ns, and I'd make that trade again.

## Memory: from 762 to 132 pages

WASM linear memory grows in pages of 64 KiB and never shrinks.
An instance keeps whatever its highest point was, and for a stateful instance that point is loading the configuration.
With 10,000 flags, before any of this work, a stateful instance sat at 762 pages, almost 48 MiB, and every instance in the pool held its own.

The measurements below come from a Go harness, `FLAGD_FOOTPRINT=1`, with a stateful instance, 10,000 flags and rules that repeat, as the PRs measured them.

| Step | Pages after the first load |
| ---- | -------------------------- |
| before [#296](https://github.com/open-feature/flagd-evaluator/pull/296) | 762 |
| #296, smaller state | 472 |
| [#311](https://github.com/open-feature/flagd-evaluator/pull/311), smaller peak, shared rules | 258 (260 after a rebase) |
| [#317](https://github.com/open-feature/flagd-evaluator/pull/317), lean load, fresh loader | 140 |
| [#319](https://github.com/open-feature/flagd-evaluator/pull/319), smaller stack | 132 |

**#296** looked at what an instance keeps.
Each flag kept its targeting twice, as a compiled rule and as a `serde_json::Value` tree that cost 3–4 KiB per rule, twice the compiled rule.
Now it keeps the canonical JSON text instead of the tree, validates the schema flag by flag instead of the whole document at once, and starts the context buffer at 16 KiB instead of 1 MiB.
A fresh instance went from 44 to 28 pages, and evaluation speed stayed within noise.
Two ideas didn't make it: the talc allocator used slightly more pages than the default, and not caching the compiled schema cost 17–26 ms per load.

**#311** measured live bytes against pages and found that about 13 of the remaining 29.5 MiB were freed but held.
The high point was the response to the load, built as a struct, then as a JSON string grown by doubling, then copied for the host, while all the parsed state was still alive.
Building the response from the stored state, writing the variant table entry by entry and freeing the previous state earlier each took a few dozen pages.
The largest step was sharing one compiled rule between flags with the same rule text, which took the repeating configuration from 403 to 258 pages.

**#317** made the load lean.
A new `load_flags` export goes over the flags once, writes each flag's response entry and drops the parsed flag, so the instance keeps only what evaluation needs.
Every update now loads in a fresh instance spawned from a validator image, an instance with the schema already compiled and no flags in it.
Reloads used to ratchet up from 260 to 378 pages after five of them, and now stay at 140.
Small updates got faster as a side effect, because the loader no longer compiles the schema, and updating 5 flags went from 9.82 ms to 1.08 ms.

**#319** shrank the WASM shadow stack from 1 MiB to 512 KiB, which saves 8 pages in every instance.
That needed a lower `MAX_RULE_DEPTH`, 20 instead of 40, because schema validation was the only path that used more than half of the stack.
The real configurations it checked, about 270 rules from flagd, the testbed and the schema examples, nest at most 6 levels deep.

Across languages, from the #61 run at `d398ed5` to the one at `0fac558`, M1 for the stateful evaluator moved like this, median of three fresh processes, in MB:

| Language | `d398ed5` | `0fac558` | native core at `0fac558` |
| -------- | --------- | --------- | ------------------------ |
| Go | 177 | 78 | 61 |
| Java 21 | 348 | 250 | 144 |
| .NET | 196 | 107 | 85 |
| JavaScript | 119 | 48 | 50 |
| Python (PyO3) | 62 | 23 | 38 |

Compile-cache mode, the default in Go, Java and .NET, lands at 50 MB in Go and 62 MB in .NET.

## The Java pool lock

At `0fac558`, Java's U7 was 1.01 M/s with 16 threads and 1.28 M/s with one, so more threads made it slower ([issue #321](https://github.com/open-feature/flagd-evaluator/issues/321)).
That points at something shared serializing the calls, and async-profiler found it: 87% of the benchmark threads' wall time was parked on the pool's single `ReentrantLock`, which every evaluation took twice.
The critical section was short, but 16 threads convoyed on it.

[#323](https://github.com/open-feature/flagd-evaluator/pull/323) replaced it with lock-free slots, each on its own cache line, claimed with a compare-and-set, and each thread tries the slot it used last first.
The lock only comes back when no instance is free.
In the PR's JMH runs on JDK 21, U7 went from 1.01 and 1.03 M/s in two runs before to 5.51 M/s on the final head, and 6.92 M/s on an earlier head with a wide error.
Single-thread U2 and U3 didn't move.
PERFORMANCE.md was written from the `0fac558` run, so its Java throughput row still shows the numbers from before this fix.

## The relay's idle memory

[OpenFeature Relay](https://github.com/open-feature-forking/openfeature-relay) is an experimental way to build flagd from components, inspired by the [OpenTelemetry Collector Builder](https://opentelemetry.io/docs/collector/custom-collector/): a manifest lists the components, and the builder compiles a distribution with exactly those in it.
Its `flagd-wasm` evaluator component runs on the Go wrapper, and its perfcheck measured go/v0.2.0 against go/v0.3.0, which included the memory work.
Under load, the peak fell 5–15%.
Idle, with 10 flags, it barely moved: 158 MB and 154 MB, against 24 MB for the native Go build ([issue #324](https://github.com/open-feature/flagd-evaluator/issues/324)).

Most of that turned out not to be state.
Compiling the 3.9 MB module allocates about 120 MiB on the Go heap, of which about 5 MiB stays live, and an idle process runs no garbage collection until the forced one two minutes later, so the garbage sits there.
A test harness showed 141 MiB right after `NewFlagEvaluator` returned and 48.5 MiB after a `debug.FreeOSMemory()`.

[#325](https://github.com/open-feature/flagd-evaluator/pull/325) calls `debug.FreeOSMemory()` once after a cold compile, only when the compilation actually allocated more than 32 MiB, with an option to turn it off.
In the relay's perfcheck, built against a first version of that branch, idle memory with 100 flags went from 154 MB to 65 MB, median of three rounds, level with the released flagd at 65 MB.
With 10,000 flags it gains nothing at idle, and the PR says it can't rule out a small regression in the 10,000-flag streams scenario either.
Pull request #325 is still open, so this is measured and not shipped.

## What's still open

[Issue #326](https://github.com/open-feature/flagd-evaluator/issues/326) is the next Go step: every evaluator decodes the module again even when the compiled code is shared, about 4.5 MB per evaluator.

Java is still slower than its native evaluator on small contexts.
At `0fac558`, U2 took 778 ns in the evaluator and 330 ns in flagd-core, whose small-context case is a few allocations on a JIT-compiled tree, while every WASM call has a fixed cost.
With large contexts, U3, the evaluator wins, 742 ns against 2.77 µs.

Some of Java's remaining concurrency cost sits in the runtime.
After #323, about 24% of the benchmark threads' CPU in U6 went to Endive's `InterruptWatchdog`, which runs on every outermost call into WASM and writes shared state from every calling thread.
A reproducer without flagd code at all, one instance per thread calling an empty export, stays between 6.6 and 8.7 M calls/s from 1 to 16 threads on the Redline backend, where the bytecode backend scales to 1,025 M.

And the Python numbers at `0fac558` are 12–26% slower than at `d398ed5`, with the native flagd-core baseline slower by about the same amount in the same run.
That points at the machine or the Python 3.14 runtime, not at the binding, but it hasn't been re-checked on a quiet machine yet.

The current numbers for every language are in [PERFORMANCE.md](https://github.com/open-feature/flagd-evaluator/blob/main/PERFORMANCE.md), with their method, and there is a [benchmark dashboard](https://claude.ai/artifact/KiS9prRR9HDr1GQsHVystG) that shows them side by side.
Looking back over the year, very little of it was about the Rust code that evaluates a rule.
Most of it was the work around that call: what crosses the boundary, how often, in which shape, and how much memory stays behind once it's done.
