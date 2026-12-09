---
title: "Snails 1.6: declare it once"
description: "Filters and forms now inherit from the base class, forms check types before rules run, and model readers come from the schema. Plus the four breaking changes to make on upgrade."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails. This post covers the 1.6.0 release and what breaks when you upgrade.*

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

`LogQueryForm` accepts `account_id` and `limit`, fills `50` for a missing `limit`, and reports a missing `account_id` before its own rules run. Redeclaring a field in the subclass overrides its type and default and keeps the base declaration's position; redeclaring without `default:` removes the base default. Declaring a shared contract once on the base form is the change; keeping error order stable when you override is the detail that makes it safe.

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

A model's own method overrides the generated reader, boolean columns are a declared type override, and NULL stays nil when read back. A `--check` mode fails when the schema and the generated file drift apart. I'll be plain about the cost: generated code you don't edit. That trade gets its own post.

## Also in 1.6

Tracing is built into the core now: request, database, and job spans, trace context propagated to outbound HTTP, log records correlated with the active span, and batched OTLP delivery. Routes take path constraints and explicit `as:` names for helpers, `params` keeps JSON scalar types instead of stringifying them, and `Snails::Application` settings checks run through a `validate_settings!` hook you override without calling `super`. The test gate also got faster — it compiles only the selected case files in `test-runtime`. The [tracing chapter](https://snails-rb.org/manual/tracing/) covers what the tracer records, and the compile-time story behind the test gate is a separate post.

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

Trail, the demo app at [trail-demo.snails-rb.org](https://trail-demo.snails-rb.org), runs on 1.6.0 today — logs streaming, chat answering with SQL, and every answer linked to its trace. If you're upgrading, grep your app for `FIELDS` and `config/dev.env` first; those two are the changes that will stop a build cold.

The full [1.6.0 release notes](https://github.com/snails-rb/snails/releases/tag/v1.6.0) list every change since 1.5.0.
