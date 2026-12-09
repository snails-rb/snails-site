---
title: What a Demo App on the Latest Spinel Forced to Change
description: "Apps I run in production were already on Snails. Then I pointed the latest Spinel at a demo app and retested the assumptions from 1.0. Most had expired. Compile time hadn't."
date: 2026-12-09
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails, the framework this post is about. The timings are from my machine, not a lab.*

Changing one test file used to cost me 206 seconds.

Not 206 seconds to run the suite — to get to a run at all. I'd edit a test, run `bin/test`, and watch Spinel recompile the whole app because the server build's freshness scan counted the test directory as an input. The server binary hadn't changed. The check didn't know that.

That number is where my 1.0 assumptions finally sent me a bill. When I designed Snails around Spinel, I treated its refusals as permanent constraints and built the framework in the space they left. Those judgments were correct for the compiler I had pinned at the time.

Apps I run in production were already on Snails by then. [Trail](https://trail-demo.snails-rb.org) is a different thing: a demo I built on the latest Spinel and Snails combination to show the combination works — [logs streaming, chat answering with SQL, traces behind every answer](https://github.com/snails-rb/trail-demo). Running it tested the assumptions I'd frozen in 1.0. Some had expired because Spinel itself kept moving. Some Snails changed when the demo demanded it. One claim turned out to have been wrong from the start. And one — the compile-time assumption inside that 206 seconds — is still true today.

## What 1.0 ruled out

Spinel compiles a whole Ruby program ahead of time and refuses what it can't resolve at build time. In 1.0, I took four refusals as laws and designed around each. Two were Spinel's. The other two — filters and forms that didn't inherit — were Snails' own dispatch and declaration limits, and from inside the framework they looked identical. The distinction matters in what happened next.

**Filters didn't inherit.** A `before_action` on your base controller simply didn't run for subclasses — 1.0 matched the class that registered the filter by exact name. So every controller carried its parent's guards in its own class body, and a new controller meant remembering to copy them:

```ruby
# 1.0: restate the guard in every controller, or it doesn't run
class PostsController < ApplicationController
  before_action :authenticate
end
```

**Forms didn't inherit either.** A subclass form got none of its parent's fields or rules. The shared input contract was copied into each child form and kept in sync by hand:

```ruby
# 1.0: the base contract, copied into the child
class LogSearchForm < SearchForm
  attribute :tenant_id, :integer
  validates :tenant_id, presence: true
  attribute :limit, :integer, default: 50
end
```

**Methods couldn't be invented at runtime.** `define_method` with a name computed at runtime is refused. A literal array unrolled in a class body works in one narrow form; the same code inside a method depends on load order. Definitions inside an `inherited` hook are refused too, and the hook runs before the subclass body, so it can't read the subclass's constants. A base class that looks at each subclass and generates its readers after the fact — the standard Active Record shape — is not a program Spinel will compile.

**The app compiled twice per test run.** There's no library boundary to link a compiled app into a test target. Server target, test target, two full analyses. Keep the causes apart: the 206 seconds above is the freshness scan's fault, a test-only edit invalidating the server. The double compile underneath is a different cost, and it lands when the app code changes — both targets rebuild the same graph.

Those four shaped the framework. Plain-class models with hand-maintained readers. Written-out SQL instead of relation chains that build method calls at runtime. Restated filters. And a test loop slow enough to change how I worked.

## What the demo needed anyway

Trail is an observability demo by design: logs stream in, a chat answers questions about them with SQL, and every answer links to the trace behind it. It needed filters that behaved like Rails filters, forms that shared a contract, and — because observability is its whole point — a tracing subsystem that 1.0 simply didn't have.

The filters gave way first. In 1.6, `run_before_filters` walks the ancestor chain, ancestors first, in registration order within each class. The `PostsController` above now deletes its restated line; the declaration on `ApplicationController` runs. If you have the old workaround in your codebase, you don't have to remove it in a hurry: restating the same filter with the same `only:` and `except:` runs it once, at its first position. There's no `skip_before_action` yet — to turn an inherited filter off in one subclass, override its method with an empty body. It's documented in the [routes chapter](https://snails-rb.org/manual/routes-and-controllers/), along with the order guarantees.

Forms followed the same path. Fields and validation rules are inherited now, ancestors first, so the shared contract is declared once on the base form. Redeclaring a field in a subclass overrides its type and default wholesale and keeps the base declaration's position, so error order doesn't move when you override. Declaring the same field twice in one form still raises, which is the behavior you want. `ActiveModel` and Django forms work this way; in 1.6, so does a compiled one. The [forms chapter](https://snails-rb.org/manual/forms/) has the details.

The readers took the other exit. Since the base class can't invent them at runtime, `snails gen-model-columns` reads `db/schema.sql` at build time and writes plain Ruby into the app tree — one endless method per column, no metaprogramming to debug through, and a `--check` mode that fails when schema and generated file drift apart. I'll be plain about the cost: generated code you don't edit. The boilerplate moved into a file the generator owns instead of disappearing. That trade deserves its own post.

Tracing is the largest single piece: request, database, and job spans, an OTLP encoder, batched delivery, log records correlated with the active span. None of it existed in 1.0 because nothing in 1.0 needed it yet. The 1.6.0 release notes list 86 changes since 1.5.0 nine days earlier — that count includes manual rewrites and test splits, so read it as pace, not features. The changes have different owners, and I'll keep them straight: the filter and form inheritance above is Snails code I wrote when the demo demanded Rails behavior; fixes that arrived with newer Spinel pins are upstream's. A running app and a demo watched both happen, one release at a time.

I also got things wrong along the way and corrected them in public. I documented inheritance support stronger than Spinel actually gives; measuring the pinned compiler showed the hook limits above, and 1.6 (#228) corrected the claims. I'd rather ship a correction than a confident paragraph.

## The wall that stayed

Compile time — specifically, what a test-only change costs.

Two of my three causes were mine to fix, and I did. Tests moved to `test/`, which `spin build` already excludes from the executable's inputs, so a test edit no longer invalidates the server binary. And the gate now compiles one binary that boots as the server and then runs the cases against itself, instead of building server and test bundle separately. On Trail, at the pinned Spinel `6885b3227`:

| Change | Before | After |
|---|---|---:|
| App code edited, then `bin/test` | 3m 36s (server 1m 57s + test bundle 1m 40s) | one compile, 1m 47s–2m 27s across runs |
| Test file only | 1m 40s test bundle | same, about 1m 40s |
| Nothing changed (warm cache) | about 13s | same |

The middle row is the wall. Changing only a test still costs about 100 seconds, roughly 80 of them frontend analysis and code generation over the whole program. `--incremental` only reduces the C compile, and that was never the bottleneck. My machine and my app sizes — yours will differ — but a whole-program compiler with no shared analysis cache pays the analysis per target. That's arithmetic, not a configuration mistake.

I filed the rest upstream with these measurements ([matz/spinel#12787](https://github.com/matz/spinel/issues/12787)), and Matz answered on December 7:

- **Scoped inputs: done.** `spin test` will rebuild only the test binaries whose own inputs changed. It lands with the next batch, so I haven't measured a shipped version yet.
- **Link the compiled app as a library: no.** Spinel types the whole program at once, so an app compiled without the calls a test makes would be typed differently, or not at all. I proposed that shortcut; the typing argument against it is sound.
- **Cache the frontend analysis across targets: considering, not scheduled.** It's the right direction, it needs saved and reloadable analysis state, and the issue stays open for it. The planned Fluxpinel interpreter might also let a test run the compiled app with the test itself interpreted.

So my loop today is about 100 seconds for a test-only change — half the 206 seconds I opened with — and the one 1.0 assumption still standing, because this one isn't mine to fix.

If you compile Ruby ahead of time, measure your own loop before you blame your suite: change one test file, run it, time it. Then check what your build counts as an input. Mine counted the tests as part of the server.

When the analysis cache lands, I'll measure again and write the sequel. Until then, Trail keeps running on this stack — [live demo](https://trail-demo.snails-rb.org), [1.6.0 notes](https://github.com/snails-rb/snails/releases/tag/v1.6.0) — including the test loop that cost me 206 seconds to learn from.
