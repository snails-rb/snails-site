---
title: "Snails 1.6: declare it once, inherit it everywhere"
description: "Filters and forms declared on a base class now inherit to subclasses, forms type-check input before validation rules run, and model readers are generated from the schema. Four breaking changes included — here's what to fix on upgrade."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails. This post covers the 1.6.0 release and what breaks when you upgrade.*

Snails 1.6.0 is out. Most of it is the framework behaving the way Rails code already expects: a filter on `ApplicationController` runs in subclasses, a form inherits its parent's fields and rules, and you declare the shared parts once. Forms now have types, model readers are generated from the schema, and tracing is part of the core — off until you configure it, more on that below.

That work came from running production apps and the [Trail demo](https://trail-demo.snails-rb.org) on this stack. Trail is live and runs 1.6.0: logs stream in, a chat answers questions about them in SQL, and every answer links to the trace behind it. The breaking changes are at the end — start by grepping for `FIELDS` and `config/dev.env`.

## Declare the guard once

In 1.0, a filter on your base controller didn't run in subclasses. You had to restate your parent's guards in every controller:

```ruby
# 1.0: write it in every controller
class ApplicationController < ActionController::API
  before_action :authenticate
end

class PostsController < ApplicationController
  before_action :authenticate # and again in every sibling controller
end
```

In 1.6, declare it on the base class and you're done:

```ruby
class PostsController < ApplicationController
  # :authenticate runs before this controller's own filters
end
```

Registration is inherited now, ancestors first. Old restatements still work: declaring the same filter in a subclass with the same `only:` and `except:` doesn't run it twice. There's no `skip_before_action` yet. To opt one subclass out, override the filter method with an empty body. The [routes chapter](https://snails-rb.org/manual/routes-and-controllers/) covers the ordering rules.

## Forms inherit the same way

```ruby
class ApplicationForm < Snails::Form
  attribute :account_id, :integer
  validates :account_id, presence: true
end

class LogQueryForm < ApplicationForm
  attribute :limit, :integer, default: 50
end
```

`LogQueryForm` inherits `account_id`, fills `limit` with 50 when it's missing, and reports a missing `account_id` before its own rules run. If a subclass redeclares a field, the new type and default replace the parent's, but the field keeps its original position — and redeclaring without `default:` removes the parent's default entirely. You declare the shared contract once, on the base form, and overriding a field doesn't move it in the error list.

## Forms check types before rules run

Forms changed the most in 1.6. Before, a form listed its field names and every rule coped with whatever type the input happened to be:

```ruby
# 1.5 and earlier
class PostForm < Snails::Form
  FIELDS = %w[title body].each { |n| define_method(n) { read_attribute(n) } }

  validates :title, presence: true
  validates :body, presence: true
end
```

In 1.6, you declare a type for each attribute. The readers are generated from the declaration:

```ruby
class PostForm < Snails::Form
  attribute :title, :string
  attribute :body, :string

  validates :title, presence: true
  validates :body, presence: true
end
```

The type check runs first. If a value has the wrong type, you get one error for that field (`"Count must be an Integer"`) and its rules don't run. No format error from a string somebody already converted. Seven types are supported: `:string`, `:integer`, `:float`, `:time`, `:hash`, `:array`, and `:boolean`.

Only a few string spellings are cast. An `:integer` field accepts an Integer or a strict decimal string such as `"42"` or `"-7"`. A `:float` accepts an Integer, a Float, or a numeric string. A `:boolean` accepts true/false and `"true"`, `"false"`, `"1"`, `"0"`. A `:string` field doesn't convert anything: send a JSON number and you get a type error; send form data and it arrives as a String, so it passes. Nil — or a blank string for a non-string type — counts as missing, so `presence` reports it. A `default:` has to already be the declared type; `nil` defaults are rejected when the form class loads.

Two things to change in your forms. The untyped `FIELDS` declaration is gone — switch to `attribute` declarations. And `Form#attributes` is gone: use `to_h` to get every field as a hash. (`attributes` is now free to use as a field name.) The [forms chapter](https://snails-rb.org/manual/forms/) has the full type table and the rule-by-rule details.

## Readers come from the schema

Model readers are generated now. Spinel won't define methods from a runtime name, so the generator does it at build time: `snails gen-model-columns` reads `db/schema.sql` and writes plain Ruby files into your app:

```ruby
# generated from db/schema.sql — do not edit
def email = row["email"]
def created_at = row["created_at"]
```

Your model's own method wins over the generated one. Boolean columns are a type override you declare yourself, and NULL reads back as nil. Run the generator with `--check` and it fails when the schema and the generated file drift apart. One cost is worth naming upfront: you don't edit the generated file. That trade-off gets its own post.

## Routes and params

Routes can constrain path parameters. The router checks the captured segment before dispatch; if it doesn't match, the route doesn't match, the action never runs, and you get a 404:

```ruby
get("/conversations/:id", Api::ConversationsController, :show,
  constraints: { id: /c_[0-9a-f]{8,32}/ })
```

A constraint has to match the whole segment, which is why boundary anchors (`\A`, `\z`) are rejected when the route table builds. Constraints don't rename helpers or change their arguments. They aren't authorization either: a request that misses the constraint gets a 404 before your authentication filters even run. If two routes would generate the same helper name, set one explicitly with `as:`. And `Snails::Main.routes_for(controller:, action:)` lists the route rows for a controller and action, in table order.

`params` is an `ActionController::Parameters` now, and JSON bodies keep their native types: a JSON number stays an Integer or Float, while query strings, form fields, and path segments are still Strings. That's why the same form field can pass from a form post and fail from JSON — see the `:string` rule above. The [routes chapter](https://snails-rb.org/manual/routes-and-controllers/) and the [requests chapter](https://snails-rb.org/manual/requests-and-parameters/) cover both.

## Tracing: built in, off by default

Snails creates spans for requests, database calls, and jobs by itself, and ships them to your collector as OTLP over HTTP. None of that runs until you set a transport — tracing is off by default, so your request and job paths don't change. Turning it on is one setting in `config/environment.rb`:

```ruby
Snails.tracer.transport = Snails::Tracer::OTLPTransport.new(
  endpoint: ENV.fetch("OTLP_ENDPOINT"),
  token: ENV.fetch("OTLP_TOKEN")
)
```

The endpoint is your collector's base URL — the transport appends `v1/traces` — and the token becomes the `Authorization: Bearer` header. Keep both in the environment, not in committed code. Once the transport is set, spans appear with no code from you: one per request, one per query or write, one for each job enqueue and run. An inbound `traceparent` header continues the caller's trace, and log lines written inside a span carry the span's `trace_id` and `span_id`. If delivery fails, the span is dropped with a local log line; your request still succeeds. For work the framework can't see, wrap it in `Snails.tracer.in_span(...)` yourself. Sampler settings and job-linking modes are in the [tracing chapter](https://snails-rb.org/manual/tracing/).

## Settings checks and the test gate

Settings checks moved to a hook: override `validate_settings!` on `Snails::Application` and you don't call `super` — your method replaces the default. The test gate is faster too: `test-runtime` compiles only the case files you selected, and the gate builds a single binary that serves as both server and test runner. How that gate works, and what a test-only edit still costs, is a separate post.

## Upgrading

Upgrade in two steps:

```toml
SNALS_REV="v1.6.0"
```

```sh
snails sync
```

`snails pins check` tells you if your `SPINEL_REV` needs to move and names the rev to use. Four things break:

| Change | What to do |
|---|---|
| Forms: the untyped `FIELDS` declaration is removed | Switch to `attribute :name, :type` declarations; use `to_h`, not `attributes` |
| `config/dev.env` is no longer read | Move it to `<app_root>/.env.development` |
| Test target moved from `harness/` to `<app_root>/test/` | Sync the scaffold to seed the new layout |
| Base-controller filters now run on subclasses | Restatements are harmless (they run once); override with an empty method body to opt one subclass out |

Fix `FIELDS` and `config/dev.env` first — they're the two that stop the build outright. The full [1.6.0 release notes](https://github.com/snails-rb/snails/releases/tag/v1.6.0) list every change since 1.5.0.
