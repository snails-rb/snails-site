---
title: Spinel compiled our app. Then it had to compile our tests.
description: "Changing one test file cost 206 seconds: about 106 to rebuild a server that hadn't changed, and 100 to compile the same app again for the tests. We fixed our half. The other half is an upstream cache."
date: 2026-12-09
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails, the framework this post is about. The timings are from my machine, not a lab.*

Changing one test file used to cost me 206 seconds.

Not to run the suite — to get to a run at all. I'd edit a test, run `bin/test`, and watch the server rebuild even though no app source had changed. The test bundle then compiled the same app graph a second time. Trail, the demo I built on the latest Spinel and Snails combination to retest the assumptions from 1.0, measured 206.7 seconds for that edit: about 106 for the server rebuild and 100 for the test bundle.

The 206 had three causes, and they don't have the same owner:

| Cause | Fix | Owner |
|---|---|---|
| The server build's freshness scan counted `harness/test` as an input, so a test edit invalidated the server binary | Move tests to `test/`, which `spin build` already excludes | Ours — done |
| The server and test targets each compiled the whole app graph | Compile one binary that boots as the server and runs the cases against itself | Ours (test gate) — done |
| Frontend analysis and code generation run per target, with no shared cache | Cache the frontend analysis across targets | Upstream — considering |

## What a test-only edit rebuilds

Spinel compiles a whole Ruby program ahead of time and types what it can resolve at build time. There's no library boundary: nothing links a compiled app into a test target with the app's classes intact.

```text
spin build   bin/app.rb       + shared app sources
spin test    test/test_app.rb + the same shared app sources
```

Two targets, two full analyses of the same sources. If your test command compiles your app sources again, your loop pays that analysis per target. Mine did.

## The refusals we designed around

Two more 1.0 laws shaped the framework, and both are refusals to invent methods at runtime. A base class that looks at each subclass and generates its readers after the fact — the standard Active Record shape — defines methods inside an `inherited` hook, often with a name computed at runtime. Spinel refuses both:

```ruby
def self.inherited(subclass)
  subclass.class_eval do
    define_method(column_name) { read_attribute(column_name) } # refused
  end
end
```

So the readers moved to build time. `snails gen-model-columns` reads `db/schema.sql` and writes plain Ruby into the app tree:

```ruby
# generated from db/schema.sql — do not edit
def email = row["email"]
def created_at = row["created_at"]
```

The boilerplate moved into a file the generator owns instead of disappearing, and a `--check` mode fails when schema and generated file drift apart. I also documented inheritance support stronger than the pinned compiler actually gives; measuring it showed the hook limits above, and 1.6 corrected those claims. If your app has a `define_method` with a computed name, or generates methods in an `inherited` hook, that's the first thing a whole-program compiler will refuse.

## Where half the time went

Two of the three causes above were mine to fix. Tests moved from `harness/test` to `test/`, so a test edit no longer invalidates the server binary. And the gate now compiles one binary that boots as the server and then runs the cases against itself, instead of building the server and the test bundle separately. On Trail, at the pinned Spinel `6885b3227`:

| Change | Before | After |
|---|---|---:|
| App code edited, then `bin/test` | 3m 36s (server 1m 57s + test bundle 1m 40s) | one compile, 1m 47s–2m 27s across runs |
| Test file only | 1m 40s test bundle | same, about 1m 40s |
| Nothing changed (warm cache) | about 13s | same |

The middle row is the one I couldn't fix from my side. Changing only a test still costs about 100 seconds, and roughly 80 of those are frontend analysis and code generation over the whole program. `--incremental` only reduces the C compile, and that was never the bottleneck. My machine and my app sizes — yours will differ — but a whole-program compiler with no shared analysis cache pays the analysis per target. That's arithmetic, not a configuration mistake.

If you compile Ruby ahead of time, measure your own loop before you blame your suite: change one test file, run it, time it. Then check what your build counts as an input. Mine counted the tests as part of the server.

## What Matz answered on December 7

I filed the double-compile problem upstream with these measurements ([matz/spinel#12787](https://github.com/matz/spinel/issues/12787)), and Matz answered on December 7:

- **Scoped inputs: done.** `spin build` already left `test/` out of the executable's inputs, and `spin test` will now rebuild only the test binaries whose own inputs changed. It lands with the next batch, so I haven't measured a shipped version yet.
- **Link the compiled app as a library: no.** Spinel types the whole program at once, so an app compiled without the calls a test makes would be typed differently, or not at all. I proposed that shortcut; the typing argument against it is sound.
- **Cache the frontend analysis across targets: considering, not scheduled.** It's the right direction, it needs saved and reloadable analysis state, and the issue stays open for it. The planned Fluxpinel interpreter might also let a test run the compiled app with the test itself interpreted.

So my loop today is about 100 seconds for a test-only change — half the 206 seconds I opened with — and the remaining half isn't mine to fix. When the analysis cache lands, I'll measure again and write the sequel. Until then, Trail keeps running on this stack — [live demo](https://trail-demo.snails-rb.org), [1.6.0 notes](https://github.com/snails-rb/snails/releases/tag/v1.6.0) — including the test loop that cost me 206 seconds to learn from.
