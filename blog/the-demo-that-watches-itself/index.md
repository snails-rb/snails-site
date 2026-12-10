---
title: "Building a demo that watches itself"
description: "Trail is a small Snails app built to observe itself. What the framework owns, what the app owns, and where the boundary sits — session auth, read-only SQL, trace storage, and a demo driver that keeps the streams alive."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails and of Trail, the demo app this post is about.*

Trail is the public Snails demo at [trail-demo.snails-rb.org](https://trail-demo.snails-rb.org). It is a small chat-plus-SQL app: you ask a question about the app's own logs, a query agent writes SQL for it, the app runs that SQL read-only, and the answer comes back with the trace of the whole exchange attached. This post is about building it — which parts Snails owns, which parts the app owns, and the decisions that landed on the app side of that line.

![Trail's chat screen: live logs on the left, a question and its answer on the right, with the SQL, the result rows, and the analysis trace under the answer. Capture from the local e2e run, where a mock agent stands in for the private query agent.](/demo/logs-answered-desktop.webp)

## What the framework owns, what the app owns

The split is the design. Snails provides the HTTP server and routing, the SQLite adapter, the job queue, the tracer, and the OTLP exporter. Trail owns everything a demo actually needs on top: the chat backend, the log sink, the read-only SQL policy, the trace store, retention, session auth, and the React UI.

That boundary is worth being precise about, because it is also the boundary you'd hit in a real app. The framework will happily store your spans and run your queries; it will not decide who is allowed to ask what, how long traces live, or what generated SQL is allowed to do. Those decisions are yours. Trail makes each of them explicitly, in app code you can read.

## Sessions are the app's problem

Trail has no login page and no accounts. The UI sends a public operator token to `POST /v1/session`, the server compares it against the configured token, and on a match the browser gets a signed JWT cookie. Every visitor shares that one demo session. The token is public on purpose: it only starts the shared session and grants nothing beyond the public demo. It is not the OTLP ingest token, and it is not a credential for anything else.

The check is a constant-time comparison, and a missing, blank, or non-string token fails it like any wrong token:

```ruby
provided = params["operator_token"]
if !provided.present? ||
   !Snails::Security.secure_compare(provided.to_s, expected)
  reject_request("unauthorized", :unauthorized)
  return
end
```

The cookie that comes back is `httponly`, `Secure`, and `SameSite`, and the session has no server-side state — the signed cookie is the whole session. If no operator token is configured, session creation answers 503 instead of falling open. Failing closed on missing configuration is a small decision, but it's the kind that matters when the token is public by design: the demo is open to anyone, and still has exactly one way in.

## Generated SQL runs read-only, in the app

The query agent lives outside this repository — a private service in the live deployment, a mock agent in local development and tests. What crosses that boundary is narrow: the agent gets the question and the log schema, and sends back SQL. Everything after that is the app's problem, and the app treats generated SQL as untrusted input.

Execution is owned by one service, `ReadOnlyQuery`. It owns the whole policy — which statements may run, how many rows come back, how long a query may take, and how big the SQL text may be:

```ruby
DEFAULT_ROWS = 200
MAX_ROWS = 1_000
DEFAULT_TIMEOUT_S = 10
MAX_TIMEOUT_S = 10
MAX_SQL_BYTES = 8_192
ALLOWED_KEYWORDS = [ "SELECT", "WITH", "EXPLAIN" ].freeze
```

Execution always goes through a read-only connection (`Sqlx::Connection.open(read_only: true)`). The write pool would remove the boundary, so the code says so in a comment and never uses it here. The endpoint that fronts it, `POST /internal/queries`, adds its own guards: proxied requests are rejected, a separate internal token authenticates the caller, the JSON body is capped at 64 KiB, and only `sql`, `limit`, and `timeout_s` fields are accepted — an unknown field is a 400. Failures keep the HTTP contract explicit: an invalid request is a 400, a refused statement or an execution error is a 422. The browser never calls this endpoint; it is server-to-server only.

That split — agent proposes, app disposes — is the part I'd steal for a real product. The model can be wrong, creative, or prompt-injected; the blast radius is capped by the policy constants above and a connection that cannot write.

## Traces are rows in a table

Trail stores one row per span in SQLite. A span is identified by `(trace_id, span_id)`, so a retried OTLP delivery upserts the same row instead of duplicating it. The model also owns the retention window — seven days — and both the prune job and the workload count read the same cutoff from the model, so the window can't drift between them:

```ruby
RETENTION_DAYS = 7

def retention_cutoff
  RETENTION_DAYS.days.ago
end
```

The prune job runs daily. That matters more than it sounds like: anyone holding the public demo token can generate work, so without retention a shared demo would grow its SQLite file without bound. This is also a prototype for a telemetry traces backend, which is why the storage model is boring on purpose — one table, one row per span, OTLP field names mapped straight onto columns.

![The trace detail screen for one chat request: the waterfall shows the request span, the agent call, the internal query, and the SELECT spans underneath. Capture from the local e2e run with the mock agent.](/demo/trace-detail-desktop.png)

The waterfall is where the ownership split stops being abstract. Snails emits the HTTP request, SQL, and job process spans; Trail's own spans carry the app's names, like `internal.query`. Select any span and you get its duration, parent, and attributes — and, for the agent call, an honest "No SQL on this span", because the SQL belongs to the spans below it.

## Keeping the demo alive

A demo built on live logs has an obvious failure mode: empty logs. Trail's answer is a driver that runs a cycle of real demo work every 30 seconds through the normal queue — requests, a slow job, and a failing job in rotation. The slow job is not a fake delay injected for effect; it sleeps for real, as queue work, so its trace genuinely lasts long enough to be marked slow:

```ruby
SLEEP_SECONDS = 1.2

def self.perform(_data)
  sleep(SLEEP_SECONDS)
  # ...and log the done event with the sleep in its fields
end
```

`GET /up` reports the newest log and trace timestamps next to the usual status, so a quiet demo and a dead one are distinguishable at a glance. Development and tests swap the driver for a synthetic log seed. On demand, a session-protected endpoint runs one driver cycle immediately.

## What Trail is not

Trail is not an APM and not a production service. The public deployment answers 404 to external OTLP ingest, keeps one shared demo account, and prunes logs and traces after seven days. There are no metrics, probes, or service maps. And the query agent that writes the SQL is not in this repository.

None of that is a disclaimer pasted on afterwards. Each limit is a decision the demo makes in code: ingest closed at the edge, retention owned by the model, the agent kept outside the trust boundary. That is the part of Trail I would point another developer at — not the chat screen, but the lines where the app says no.

Source: [github.com/snails-rb/trail-demo](https://github.com/snails-rb/trail-demo). Framework bugs belong in [snails-rb/snails](https://github.com/snails-rb/snails/issues); demo bugs in the Trail repository.
