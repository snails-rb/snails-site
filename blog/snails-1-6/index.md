---
title: "Snails 1.6: inherited filters, typed forms, built-in tracing"
description: "Filters and forms declared on a base class are now inherited by subclasses. Form fields are type-checked before validations run, and model readers are generated from the schema. Four breaking changes, with the fix for each."
date: 2026-12-10
author: Rinn
---

*Disclosure: I'm the author of Snails. This post covers the 1.6.0 release and what breaks when you upgrade.*

[Snails](https://github.com/snails-rb/snails) is an API framework for Ruby that keeps Rails conventions and compiles the app, the framework, and the server with [Spinel](https://github.com/matz/spinel) into one native binary. Snails 1.6 is out. Two changes matter most: filters on a base controller and fields on a base form are now inherited by subclasses, and form fields are type-checked before validations run. The rest is smaller: generated model readers, route constraints, JSON-typed params, and built-in tracing. Four changes break on upgrade; the table at the end has the fix for each.

I built 1.6 while running a production app and the [Trail demo](https://trail-demo.snails-rb.org) on Snails. Trail runs on 1.6: logs stream in, a chat agent answers questions about them and shows the SQL and the trace behind each answer. The breaking changes are at the end — start by grepping for `FIELDS` and `config/dev.env`.

## Declarations inherit

### Filters on the base controller

Until 1.6, a filter on your base controller didn't run for subclasses. You had to repeat the declaration in every controller:

```ruby
# 1.5 and earlier: write it in every controller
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

Filters are inherited now, ancestors first. Repeating the declaration still works: declaring the same filter in a subclass with the same `only:` and `except:` doesn't run it twice. There's no `skip_before_action` yet. To skip it in one subclass, override the filter method with an empty body. The [routes chapter](https://snails-rb.org/manual/routes-and-controllers/) covers the order filters run in.

### Forms inherit the same way

```ruby
class ApplicationForm < Snails::Form
  attribute :account_id, :integer
  validates :account_id, presence: true
end

class LogQueryForm < ApplicationForm
  attribute :limit, :integer, default: 50
end
```

`LogQueryForm` inherits `account_id` and fills `limit` with 50 when it's missing. The base form's validations run first, so the missing `account_id` error comes before any error from the subclass's validations. If a subclass redeclares a field, the new type and default replace the parent's, but the field keeps its place in the declaration order. Redeclaring it without `default:` removes the parent's default entirely. You declare the shared contract once, on the base form, and overriding a field doesn't move it in the error list.

## Input gets a type

### Form fields get types

Forms changed the most in 1.6. Form fields now have types. Before, a form listed its field names, and each validation had to cope with whatever type the input happened to be:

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

The type check runs first. If a value has the wrong type, you get an error for that field (`"Count must be an Integer"`), and that field's validations are skipped. A wrong type gets one clear error, not a format error from a converted string. Seven types are supported: `:string`, `:integer`, `:float`, `:time`, `:hash`, `:array`, and `:boolean`.

Only a few string forms are cast. An `:integer` field accepts an Integer or a strict decimal string such as `"42"` or `"-7"`. A `:float` accepts an Integer, a Float, or a numeric string. A `:boolean` accepts true/false and `"true"`, `"false"`, `"1"`, `"0"`. A `:string` field doesn't convert anything: send a JSON number and you get a type error. Send form data and it arrives as a String, so it passes. Nil counts as missing, and so does a blank string for a non-string type. `presence` reports either one. A `default:` must already be the declared type; `nil` defaults are rejected when the form class loads.

Two things to change in your forms. The untyped `FIELDS` declaration is gone — switch to `attribute` declarations. And `Form#attributes` is gone: use `to_h` to get every field as a hash (you can now name a field `attributes`). The [forms chapter](https://snails-rb.org/manual/forms/) has the full type table and the validation details.

### Params keep JSON types

`params` is an `ActionController::Parameters` now, with the strong-parameters reads: `require` and `permit` work as in Rails, while `expect` reads one scalar and refuses a nested value. Keys are strings: `params["id"]`, not `params[:id]`. JSON bodies keep their JSON types: a JSON number stays an Integer or Float, while query strings, form fields, and path segments are still Strings. That's why the same form field can pass as a form post and fail as JSON — see the `:string` type above. The [requests chapter](https://snails-rb.org/manual/requests-and-parameters/) covers the details.

## Smaller changes

The rest of 1.6 is smaller. The manual chapters and the follow-up posts own the details.

### Model readers come from the schema

Model readers are generated now. A reader is a plain method that reads a column. Spinel can't define methods at runtime from a name, so the generator does it at build time: `snails gen-model-columns` reads `db/schema.sql` and writes plain Ruby files into `gen/`:

```ruby
# generated from db/schema.sql — do not edit
def email = row["email"]
def created_at = row["created_at"]
```

Your model's own method wins over the generated one. Boolean columns are a type override you declare yourself. A NULL reads back as nil. `--check` fails when the schema and the generated file drift apart. The cost: you don't edit the generated file; the next run overwrites it. That trade-off gets its own post.

### Route constraints

Routes can constrain path parameters. The router checks the captured segment before dispatch. If the segment fails the constraint, the route doesn't match. The action never runs, and you get a 404:

```ruby
get("/conversations/:id", Api::ConversationsController, :show,
  constraints: { id: /c_[0-9a-f]{8,32}/ })
```

A constraint has to match the whole segment, which is why boundary anchors (`\A`, `\z`) are rejected when the route table builds. Adding a constraint doesn't rename the helper or change its arguments. Constraints aren't authorization either: a request that misses one gets a 404 before your authentication filters even run. If two routes would generate the same helper name, set one explicitly with `as:`.

### Tracing

Tracing is built into the framework and off by default. Snails creates spans for requests, database calls, and jobs on its own, and ships them to your collector as OTLP over HTTP. None of that happens until you set a transport, so your request and job paths don't change. Turning it on takes one setting in `config/environment.rb`:

```ruby
Snails.tracer.transport = Snails::Tracer::OTLPTransport.new(
  endpoint: ENV.fetch("OTLP_ENDPOINT"),
  token: ENV.fetch("OTLP_TOKEN")
)
```

The endpoint is your collector's base URL — the transport appends `v1/traces` — and the token becomes the `Authorization: Bearer` header. Keep both in the environment, not in committed code. Once the transport is set, spans appear with no code from you: one per request, one per query or write, one for each job enqueue and run. An inbound `traceparent` header continues the caller's trace, and log lines written inside a span carry the span's `trace_id` and `span_id`. If delivery fails, the span is dropped, and a line is logged locally; your request still succeeds. For work the framework can't see, wrap it in `Snails.tracer.in_span(...)` yourself. Sampler settings and how job runs link to the enqueue are in the [tracing chapter](https://snails-rb.org/manual/tracing/).

### Settings checks

1.6 adds a settings-check hook: override `validate_settings!` on `Snails::Application`. Snails never calls it; call it from your own startup path. Don't call `super`; the base method does nothing.

### The test gate

The test gate — the check that builds the app and runs its test suite — is faster: `test-runtime` compiles only the case files you pass, and the gate builds one binary that serves as both server and test runner. The gate gets its own post, including what a test-only edit still costs.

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
| Test target moved from `harness/` to `<app_root>/test/` | Run `snails sync` to create the new layout, then move the test files |
| Base-controller filters now run for subclasses | An exact duplicate (same `only:` and `except:`) runs once, so leaving it is harmless. To skip it in one subclass, override the method with an empty body. |

Fix `FIELDS` first; a form whose fields are only declared by `FIELDS` fails to load. A leftover `harness/` directory stops the dev server, and `config/dev.env` is no longer read. The full [1.6.0 release notes](https://github.com/snails-rb/snails/releases/tag/v1.6.0) list every change since 1.5.0.

If you're on 1.5, run `snails pins check`, then fix `FIELDS`; the table above covers the rest. If you're evaluating Snails, the Trail demo runs on 1.6 and shows the tracing and query path in one place. The [Snails Design](/blog/the-snails-design/) makes the case. If the upgrade breaks something the table doesn't cover, open an issue with the form or route that failed.
