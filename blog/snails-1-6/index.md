---
title: "Snails 1.6: declare it once, inherit it everywhere"
description: "Base-class filters and forms now inherit to subclasses, forms type-check input before validation rules run, and model readers are generated from the schema — plus the four breaking changes to make when you upgrade."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails. This post covers the 1.6.0 release and what breaks when you upgrade.*

Snails 1.6.0 is out. The headline change is boring in the best way: things you declare on a base class now work the way Rails taught you to expect. Filters declared on `ApplicationController` run for every subclass, forms inherit their parent's fields and rules, and you declare a shared contract once instead of copying it into every child. Forms also gained real types — input is checked against the declared type before your validation rules run — and model readers are generated from the schema instead of hand-written.

These changes came out of running production apps and the [Trail demo](https://trail-demo.snails-rb.org) on this stack. Trail runs 1.6.0 today: logs streaming in, a chat answering questions about them with SQL, and every answer linked to the trace behind it. The breaking changes are at the end; grep your app for `FIELDS` and `config/dev.env` before you sync.

## Declare the guard once

In 1.0, a filter declared on your base controller did nothing for its subclasses. Every controller restated its parent's guards by hand:

```ruby
# 1.0: write it in every controller
class ApplicationController < ActionController::API
  before_action :authenticate
end

class PostsController < ApplicationController
  before_action :authenticate # and again in every sibling controller
end
```

In 1.6 the base declaration is enough:

```ruby
class PostsController < ApplicationController
  # :authenticate runs before this controller's own filters
end
```

`before_action` registration is inherited now, ancestors first. If you have the old restatements, you don't have to remove them in a hurry: declaring the same filter again in a subclass with the same `only:` and `except:` doesn't run it twice. There's no `skip_before_action` yet — to turn an inherited filter off in one subclass, override its method with an empty body. The [routes chapter](https://snails-rb.org/manual/routes-and-controllers/) documents both details.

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

`LogQueryForm` accepts `account_id` and `limit`, fills `50` for a missing `limit`, and reports a missing `account_id` before its own rules run. Redeclaring a field in the subclass overrides its type and default and keeps the base declaration's position; redeclaring without `default:` removes the base default. You declare the shared contract once, on the base form. Overriding a field keeps its original position, so error order doesn't shift.

## Forms check types before rules run

This is the part of 1.6 that changes how a form is written. The old declaration listed field names and let each rule cope with whatever arrived:

```ruby
# 1.5 and earlier
class PostForm < Snails::Form
  FIELDS = %w[title body].each { |n| define_method(n) { read_attribute(n) } }

  validates :title, presence: true
  validates :body, presence: true
end
```

In 1.6 you declare each attribute's type, and the readers are generated from the declaration:

```ruby
class PostForm < Snails::Form
  attribute :title, :string
  attribute :body, :string

  validates :title, presence: true
  validates :body, presence: true
end
```

The type check runs before your rules, and a value of the wrong type gets its own error — `"Count must be an Integer"` — with that field's rules skipped. So a wrong type produces one clear message instead of a format error from a converted string. Seven types are accepted: `:string`, `:integer`, `:float`, `:time`, `:hash`, `:array`, and `:boolean`.

The casting is deliberately narrow. An `:integer` field accepts an Integer or a strict decimal String (`"42"`, `"-7"`) and casts it; a `:float` field accepts an Integer, a Float, or a numeric String; a `:boolean` field accepts true/false or `"true"`, `"false"`, `"1"`, `"0"`. A `:string` field does not coerce: a JSON number sent to a string field is a type error, while the same field sent as form data arrives as a String and passes. A nil value, or a blank String for a non-String type, counts as missing input, so `presence` reports it. A `default:` must already have the declared type — `nil` is rejected when the form loads.

Two migration notes. The untyped `FIELDS` path is removed, so any form still declaring `FIELDS` needs the `attribute` form above. And `Form#attributes` is gone: `to_h` is the only whole-form hash, and `attributes` is now usable as a field name. The [forms chapter](https://snails-rb.org/manual/forms/) has the full type table and the rule-by-rule details.

## Readers come from the schema

Spinel refuses to invent methods from a runtime name, so model readers moved to build time. `snails gen-model-columns` reads `db/schema.sql` and writes plain Ruby into your app tree:

```ruby
# generated from db/schema.sql — do not edit
def email = row["email"]
def created_at = row["created_at"]
```

A model's own method overrides the generated reader, boolean columns are a declared type override, and NULL stays nil when read back. A `--check` mode fails when the schema and the generated file drift apart. One cost is worth naming upfront: generated code you don't edit. That trade gets its own post.

## Routes and params

A `constraints:` hash declares the format of a path parameter. The router checks the captured segment before the controller runs, and a segment that doesn't match doesn't match the route — you get the JSON 404 and the action never runs:

```ruby
get("/conversations/:id", Api::ConversationsController, :show,
  constraints: { id: /c_[0-9a-f]{8,32}/ })
```

A constraint matches the whole segment, so boundary anchors (`\A`, `\z`) are refused at the route table. Constraints don't change path helper names or arguments, and they aren't an authorization check — a non-matching request returns 404 before your authentication filters run. When two entries would derive the same helper name, give one an explicit `as:` name, and `Snails::Main.routes_for(controller:, action:)` returns the route rows for a controller and action in table order.

`params` is now an `ActionController::Parameters` object, and JSON bodies keep their scalar types: a JSON number stays an Integer or Float in `params`, while query string, form data, and path segments arrive as Strings. That's what makes the form type check above behave differently for JSON and form submissions. The [routes chapter](https://snails-rb.org/manual/routes-and-controllers/) and the [requests chapter](https://snails-rb.org/manual/requests-and-parameters/) cover both.

## Tracing is built in, off by default

The framework creates request, database, and job spans automatically and exports them as OTLP over HTTP JSON — but only once your app configures a transport. Until then tracing is off and the request and job paths are unchanged. Turning it on is one setting in `config/environment.rb`:

```ruby
Snails.tracer.transport = Snails::Tracer::OTLPTransport.new(
  endpoint: ENV.fetch("OTLP_ENDPOINT"),
  token: ENV.fetch("OTLP_TOKEN")
)
```

The endpoint is your collector's base URL (the transport appends `v1/traces`), and the token goes in the `Authorization: Bearer` header. Both values belong in the environment, never in committed configuration. With a transport set, every request, database query, and job enqueue and run produces a span with no app code, inbound `traceparent` headers continue the caller's trace, and a log line written inside a span carries the same trace and span ids. If span delivery fails, you get a local log line and the request still succeeds. Wrap your own work in `Snails.tracer.in_span` when you want a span the framework can't see. The [tracing chapter](https://snails-rb.org/manual/tracing/) has the sampler rules and the job-linking modes.

## Settings checks and the test gate

`Snails::Application` settings checks run through an optional `validate_settings!` hook that apps override without calling `super`. The test gate also got faster — it compiles only the selected case files in `test-runtime`, and builds one server-and-test binary. The compile-time story behind that gate is a separate post.

## Upgrading

Set the pin and sync:

```toml
SNALS_REV="v1.6.0"
```

```sh
snails sync
```

`snails pins check` reports a compiler pin mismatch and names the `SPINEL_REV` to set. Four breaking changes to make:

| Change | What to do |
|---|---|
| Forms: untyped `FIELDS` path removed | Migrate to `attribute :name, :type` declarations; use `to_h` instead of `attributes` |
| `config/dev.env` no longer read | Move it to `<app_root>/.env.development` |
| Test target moved from `harness/` to `<app_root>/test/` | Sync the scaffold to seed the new layout |
| Base-controller filters now run on subclasses | Restatements are harmless (they run once); override with an empty method body to opt one subclass out |

Start with `FIELDS` and `config/dev.env` — those are the two that will fail your build first. The full [1.6.0 release notes](https://github.com/snails-rb/snails/releases/tag/v1.6.0) list every change since 1.5.0.
