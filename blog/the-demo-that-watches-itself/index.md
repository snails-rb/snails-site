---
title: "Building a demo that watches itself with Snails"
description: "A small Snails app that answers questions about its own logs — session auth the app owns, generated SQL run read-only, traces stored as rows, and a driver that keeps the demo alive. Built step by step."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails and of Trail, the demo built in this post.*

Trail is the public Snails demo at [trail-demo.snails-rb.org](https://trail-demo.snails-rb.org). Ask it what the app did in the last ten minutes and the answer comes back with the SQL behind it, the rows it returned, and a trace card for the whole exchange. This post builds that demo step by step: sessions first, then the chat endpoint and its read-only SQL boundary, then trace storage, then the driver that keeps the logs and traces coming.

One boundary up front. The query agent that writes the SQL is a private service in the live deployment and a mock agent in this repository — locally, the demo runs end to end on the mock. Everything this post covers is the app side of that boundary: what Snails provides, and what the app had to own itself.

## Start with sessions

There is no login page and there are no accounts. The UI sends a public operator token to `POST /v1/session`, and every visitor lands in the same shared demo session. The token is public on purpose — it only starts that shared session and grants nothing beyond the public demo. It's also a different token from the OTLP ingest token; conflating them would be a mistake Trail's code calls out explicitly.

The check is a constant-time comparison, and anything missing, blank, or non-string fails it the same way a wrong token does:

```ruby
provided = params["operator_token"]
if !provided.present? ||
   !Snails::Security.secure_compare(provided.to_s, expected)
  reject_request("unauthorized", :unauthorized)
  return
end
```

On a match, the server sets a signed JWT cookie — `httponly`, `Secure`, `SameSite` — and that's the whole session. No server-side state to expire, revoke, or clean up later. If no operator token is configured at all, session creation fails closed with a 503 rather than falling open. The full controller is small enough to read in one sitting: [sessions_controller.rb](https://github.com/snails-rb/trail-demo/blob/main/app/controllers/sessions_controller.rb).

## Let the agent propose SQL. Run it read-only.

The chat endpoint forwards your question to the query agent. The agent returns SQL, and the app runs it — through an internal endpoint the browser never calls, on a read-only connection. That boundary is the whole security model, so the app states it as policy constants in one service, `ReadOnlyQuery`:

```ruby
DEFAULT_ROWS = 200
MAX_ROWS = 1_000
DEFAULT_TIMEOUT_S = 10
MAX_TIMEOUT_S = 10
MAX_SQL_BYTES = 8_192
ALLOWED_KEYWORDS = [ "SELECT", "WITH", "EXPLAIN" ].freeze
```

Execution always uses `Sqlx::Connection.open(read_only: true)`. The write pool would dissolve the boundary, so the service says that in a comment and never touches it. The internal endpoint adds its own guards on top: proxied requests are rejected, a separate internal token authenticates the caller, the JSON body is capped at 64 KiB, and only `sql`, `limit`, and `timeout_s` fields are accepted. A refusal and an execution failure both answer 422; a malformed request answers 400. The policy and execution live in [read_only_query.rb](https://github.com/snails-rb/trail-demo/blob/main/app/services/read_only_query.rb); the endpoint itself is in [queries_controller.rb](https://github.com/snails-rb/trail-demo/blob/main/app/controllers/internal/queries_controller.rb).

![Trail's chat screen: live logs on the left, a question and its answer on the right, with the SQL and result rows under the answer. Capture from the local e2e run, where a mock agent stands in for the private query agent.](/demo/logs-answered-desktop.webp)

That's the finished loop: question in, SQL proposed offstage, SQL executed read-only in the app, answer back with its rows. Treat generated SQL as untrusted input and cap what it can do — the constants above are the entire enforcement.

## Store traces as rows

The framework emits spans; storing them is the app's job. Trail keeps one row per span in SQLite, in a `TraceSpan` model you can read top to bottom. A span is identified by `(trace_id, span_id)`, so a retried OTLP delivery upserts the same row instead of piling up duplicates. The model also owns the retention window — seven days — and both the prune job and the workload queries read the cutoff from the model, so they can't drift apart:

```ruby
RETENTION_DAYS = 7

def retention_cutoff
  RETENTION_DAYS.days.ago
end
```

The prune job runs daily, and it isn't optional housekeeping: anyone holding the public demo token can generate work, so without retention a shared demo grows its database file without bound. The model is in [trace_span.rb](https://github.com/snails-rb/trail-demo/blob/main/app/models/trace_span.rb) if you want the whole picture — JSON columns and datetime columns are declared there because SQLite has no JSON column type and the generated column module only sees TEXT.

![The trace detail screen for one chat request: the waterfall shows the request span, the agent call, the internal query, and the SELECT spans underneath. Capture from the local e2e run with the mock agent.](/demo/trace-detail-desktop.png)

Read the waterfall left to right and the ownership split shows up in the names. Snails emits the HTTP request, SQL, and job process spans. Trail's own spans carry the app's names — `internal.query`, `trail.workload`. Select the agent call and the side panel says "No SQL on this span", which is exactly right: the SQL belongs to the spans below it, where the app actually ran it.

## Keep the demo alive

Live logs need something generating them. A driver job runs a cycle every 30 seconds through the normal queue: ordinary requests, a slow job, and a failing job in rotation. The slow job is real queue work, not a staged delay:

```ruby
SLEEP_SECONDS = 1.2

def self.perform(_data)
  sleep(SLEEP_SECONDS)
  # ...then log the done event, sleep included in its fields
end
```

Because the sleep happens inside the job, its trace honestly lasts long enough to be marked slow, and the log row gives the agent a slow job it can find by name. The failing job does the same for errors. `GET /up` reports the newest log and trace timestamps next to the status, so a quiet demo and a dead one look different at a glance. In development and tests the driver is off and a synthetic seed takes its place.

## What Trail is not

Trail is not an APM. The public deployment closes external OTLP ingest (proxied requests get a 404), keeps one shared demo account, and prunes logs and traces after seven days. There are no metrics, probes, or service maps. And the query agent that writes the SQL is not in this repository — the mock you get locally is a stand-in, not the engine.

That boundary is the honest summary of the demo: Snails carries the server, the queue, the database, and the tracer; the app owns sessions, the SQL policy, storage, retention, and the screen you're looking at. If you're building on Snails, that split is the part worth stealing.

Source: [github.com/snails-rb/trail-demo](https://github.com/snails-rb/trail-demo).
