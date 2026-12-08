---
title: What a Real App Forced Spinel to Fix
description: "I built 1.0 around what Spinel refused to compile. Building Trail, a real app on the same stack, dissolved most of those limits. One stayed: compile time."
date: 2026-12-09
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails, the framework this post is about. The measurements are from my machine, not a lab.*

Changing one test file used to cost me 206 seconds.

Not 206 seconds to run the suite. To get to a test run at all. I'd edit a test, run `bin/test`, and watch Spinel recompile the whole app because the server build's freshness scan counted the test directory as an input. The server binary hadn't changed. The check didn't know that.

That number is why this post exists. When I built Snails 1.0, I treated Spinel's refusals as the design constraints and built around them. Then I built Trail, a real observability app on the same stack — [live demo](https://trail-demo.snails-rb.org), [source](https://github.com/snails-rb/trail-demo) — and most of those constraints dissolved. One didn't. This is the story of both.

## What 1.0 ruled out

Spinel compiles a whole Ruby program ahead of time. It types what it can resolve at build time, and it refuses the rest. In 1.0, I took three refusals as laws:

- **Methods from strings at runtime.** `define_method` with a name computed at runtime is refused. A literal array unrolled in a class body works in one narrow form, and the same code inside a method depends on load order. I didn't build on either.
- **Definitions inside `inherited`.** The hook runs, but defining methods inside it is refused, and it runs before the subclass body — so it can't read the subclass's constants either. A base class that looks at a subclass and generates its readers after the fact is out.
- **A compiled app rebuilt per target.** There's no library boundary in Spinel today. The test target compiles the app graph again; the server target compiles it again. Two builds, two full analyses.

Those three shaped the framework. Models are plain classes with generated column readers because the base class can't invent them at runtime. Queries are written-out SQL because relation chains build method calls at runtime. And `bin/test` compiled the app twice, which is how a one-line test change ended up costing 206 seconds.

Some of that was me, not Spinel. I measured first and designed second, and a few things I documented about inheritance were stronger than what Spinel actually does. I corrected those claims in 1.6 (#228) after measuring. The hook limitations above are the measured version.

## What building Trail demanded

Trail is an observability app: logs stream in, a chat answers questions about them with SQL, and every answer links to the trace behind it. Building it kept asking for things 1.0 didn't have.

Tracing stopped being a manual chapter and became a subsystem in 1.6 — request, database, and job spans, an OTLP encoder, batched delivery, and log records correlated with the active span. The column readers stopped being hand-written and started coming from a generator that reads `db/schema.sql` at build time and writes plain Ruby into the app tree. Path constraints, inherited form declarations, and inherited `before_action` filters landed because a real app's routes and controllers needed them in the form Rails developers expect.

The 1.6.0 release notes list 86 changes since 1.5.0, nine days earlier. That count includes manual rewrites and test splits, so treat it as a pace indicator, not a feature count. The point is the direction: most of what's in there exists because a running app asked for it, not because I drew it on a roadmap.

I won't pretend the limits all vanished. The generated readers are still generated — with runtime method creation refused, unfolding them into a file at build time is the only honest option, and generated code I can't hand-edit is a real cost. That trade is its own post.

## 3 minutes 36 seconds

The compile-time problem had three separate causes, and only one was mine.

First, my server build's freshness scan treated `harness/test` as an input, so a test edit invalidated the server binary. I moved the test target to `test/`, which `spin build` already excludes from the executable's inputs, and dropped the workaround. That part was ours to fix.

Second, the gate compiled the app twice: once for the server, once for the test bundle. In December I changed the gate to compile one binary that serves as both — it boots as the server under an environment flag and runs the cases against itself. Same local measurements, Trail on the pinned Spinel (`6885b3227`):

| Change | Before | After |
|---|---|---:|
| App code edited, then `bin/test` | 3m 36s (server 1m 57s + test bundle 1m 40s) | one compile, 1m 47s–2m 27s |
| Test file only | 1m 40s test bundle | same, about 1m 40s |
| Nothing changed (warm cache) | about 13s | same |

The middle row is the one I couldn't fix from my side. Changing only a test still costs about 100 seconds, and roughly 80 of those are Spinel's frontend analysis and code generation over the whole program. The C compile was never the bottleneck; `--incremental` only helps there. My machine, my app sizes — your numbers will move. The shape won't: a whole-program compiler with no shared analysis cache pays the analysis per target.

## What Matz answered on December 7

I filed the double-compile problem upstream with measurements and three proposals ([matz/spinel#12787](https://github.com/matz/spinel/issues/12787)). On December 7, Matz replied. Where it stands:

- **Scoped inputs: done.** `spin build` already left `test/` out of the executable's inputs, and `spin test` will now rebuild only the test binaries whose own inputs changed. It lands with the next batch, so I haven't measured the shipped version yet.
- **Link the app as a library: no.** Spinel types the whole program at once. An app compiled without the calls the test makes would be typed differently, or not at all. I don't love losing this one, but the typing argument is sound.
- **Cache the frontend analysis across targets: considering.** It's the right direction, needs saved and reloadable analysis state, and isn't scheduled yet. The planned Fluxpinel interpreter might also let a test run the compiled app with the test itself interpreted. The issue stays open for this proposal.

That leaves my loop at roughly 100 seconds for a test-only change until the analysis cache exists. I can live with that for now — it's a third of what it was — but it's the one limit from 1.0 that a real app didn't dissolve, and it's the gate on anything wider I do with Snails next.

If you compile Ruby ahead of time, measure your edit-to-test loop before you blame your suite. Change one test file, run it, time it. If the number surprises you, check what your build considers an input first. Mine counted the tests as part of the server.

When the analysis cache lands, I'll measure again and write the sequel. The 1.6.0 notes are at [snails-rb/snails](https://github.com/snails-rb/snails/releases/tag/v1.6.0), and [Trail](https://trail-demo.snails-rb.org) is still running on the same stack the measurements came from — same app that cost me 206 seconds to change one test.
