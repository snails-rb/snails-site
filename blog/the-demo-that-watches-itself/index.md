---
title: "Building a demo that watches itself with Snails"
description: "Route constraints, a base controller that registers auth once, generated SQL run read-only, traces stored as rows, and jobs scheduled in config — building Trail, a Snails app that answers questions about its own logs."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails and of Trail, the demo built in this post.*

Trail is the public Snails demo at [trail-demo.snails-rb.org](https://trail-demo.snails-rb.org). Ask it what the app did in the last ten minutes and you get an answer with the SQL behind it, the rows it returned, and the trace of the whole exchange. This post builds that demo in the order it was built: routes first, then controllers, sessions, the read-only SQL boundary, trace storage, and the jobs that keep it alive. Each step shows the Snails API being used and the decision the app made around it. You can clone the [source](https://github.com/snails-rb/trail-demo) and run the whole thing locally — the query agent has a mock for development and tests.

One boundary up front: in the live deployment the query agent is a private service, not part of this repository. Locally, the mock agent stands in. Everything below is the app side of that boundary.

## Start with the route table

The whole HTTP surface is one table in `config/routes.rb`. Two entries carry the chat:

```ruby
CONVERSATION_ID_FORMAT = /c_[0-9a-f]{8,32}/

*resources("/v1/chat/conversations", Chat::ConversationsController, :json, [ :index, :create, :show ],
  constraints: { id: CONVERSATION_ID_FORMAT }),
post("/v1/chat/conversations/:id/messages", Chat::MessagesController, :create,
  as: :chat_message, constraints: { id: CONVERSATION_ID_FORMAT }),
```

The `constraints:` hash is doing quiet work here. Conversation ids come in one format upstream, so every route that carries an id declares it. A malformed id is a route miss — a 404 before dispatch — and never reaches a controller or the agent. The `as:` name matters for a duller reason: the mock agent's routes derive the same helper names from the same shapes, and the generator refuses ambiguous helper names. Naming the browser-facing one explicitly keeps the two surfaces apart.

Two other entries to notice. `post("/internal/queries", ...)` is the read-only SQL endpoint for the agent, declared right next to the public routes but commented as not a browser route — it is authenticated server-to-server, covered below. And `*resource("/v1/session", ...)` registers the session endpoints the UI calls on first load, which is the next step.

## Register auth once, on the base controller

Chat controllers share a base that registers session auth a single time. Subclasses inherit it — the filter, not just the method:

```ruby
module Chat
  class BaseController < ApplicationController
    include SessionAuth

    before_action :authenticate_session!

    private
    # ...
  end
end
```

Each write action then adds its own guards, in order. The messages controller rejects cross-origin writes, requires a JSON request, and only then spends the caller's rate-limit allowance — malformed or cross-origin attempts don't burn it:

```ruby
before_action :reject_cross_origin_write!
before_action :require_json_request!
before_action :enforce_message_rate_limit!

def create
  proxy_to_agent(
    QueryAgentClient.post(
      "/v1/conversations/" + params["id"] + "/messages",
      request.raw_post
    )
  )
end
```

The body is forwarded unchanged; the agent (or the local mock) owns message validation. And when the agent answers 401 or 403, the base controller maps that to a 502 instead of treating it as an expired browser session — an internal token problem shouldn't sign the visitor out. The full pair is in [base_controller.rb](https://github.com/snails-rb/trail-demo/blob/main/app/controllers/chat/base_controller.rb) and [messages_controller.rb](https://github.com/snails-rb/trail-demo/blob/main/app/controllers/chat/messages_controller.rb).

## Own the session yourself

Snails has no auth to give you here, so Trail owns sessions. There are no accounts: the UI sends a public operator token to `POST /v1/session`, and on a match the browser gets a signed JWT cookie for one shared demo session. The token is public on purpose — it only starts that session, and it is a different credential from the OTLP ingest token.

The comparison is constant-time, and a missing, blank, or non-string token fails it like any wrong one:

```ruby
provided = params["operator_token"]
if !provided.present? ||
   !Snails::Security.secure_compare(provided.to_s, expected)
  reject_request("unauthorized", :unauthorized)
  return
end
```

The cookie is `httponly`, `Secure`, and `SameSite`, and the session has no server-side state — the signed cookie is the whole session. If no operator token is configured, creation fails closed with a 503 instead of falling open. For a demo anyone can open, that is the right default shape: one way in, and it is closed when unconfigured. The controller is short enough to read whole: [sessions_controller.rb](https://github.com/snails-rb/trail-demo/blob/main/app/controllers/sessions_controller.rb).

## Run generated SQL read-only, in the app

The agent proposes SQL; the app decides whether and how it runs. That policy lives in one service, `ReadOnlyQuery`:

```ruby
DEFAULT_ROWS = 200
MAX_ROWS = 1_000
DEFAULT_TIMEOUT_S = 10
MAX_TIMEOUT_S = 10
MAX_SQL_BYTES = 8_192
ALLOWED_KEYWORDS = [ "SELECT", "WITH", "EXPLAIN" ].freeze
```

Execution always goes through `Sqlx::Connection.open(read_only: true)`. The write pool would dissolve the boundary, so the code says so and never uses it here. The endpoint in front of it adds the request-side guards: proxied requests are rejected, a separate internal token authenticates the caller, the JSON body is capped at 64 KiB, and only `sql`, `limit`, and `timeout_s` fields are accepted — an unknown field is a 400. Refused statements and execution errors answer 422. Policy in [read_only_query.rb](https://github.com/snails-rb/trail-demo/blob/main/app/services/read_only_query.rb), endpoint in [queries_controller.rb](https://github.com/snails-rb/trail-demo/blob/main/app/controllers/internal/queries_controller.rb).

![Trail's chat screen: live logs on the left, a question and its answer on the right, with the SQL and result rows under the answer. Capture from the local e2e run, where a mock agent stands in for the private query agent.](/demo/logs-answered-desktop.webp)

That screen is the finished loop: question in, SQL proposed offstage, SQL executed read-only in the app, answer back with its rows. The agent can be wrong or creative; what it cannot do is write, or return more than the row and time caps allow.

## Store traces as rows, schedule the jobs

Snails emits spans. Storing them is another app-owned decision, and Trail keeps one row per span in a `TraceSpan` model. A span is identified by `(trace_id, span_id)`, so a retried OTLP delivery upserts the same row instead of duplicating it. The model also owns the retention window:

```ruby
RETENTION_DAYS = 7

def retention_cutoff
  RETENTION_DAYS.days.ago
end
```

Both the prune job and the workload counts read the cutoff from the model, so the window can't drift between them. Two details in the model are worth copying: the JSON columns (`attributes`, `events`, `resource`, `links`) are declared by the app because SQLite has no JSON column type and the generated column module only sees TEXT, and the prune job runs daily because a shared public token must not be able to grow the database file without bound.

![The trace detail screen for one chat request: the waterfall shows the request span, the agent call, the internal query, and the SELECT spans underneath. Capture from the local e2e run with the mock agent.](/demo/trace-detail-desktop.png)

The schedule and the tracer setup live in `config/environment.rb`, next to the rest of the app's wiring:

```ruby
ActiveJob.recurring(PruneTraceSpansJob, schedule: "0 12 * * *")
ActiveJob.recurring(PruneLogRecordsJob, schedule: "0 13 * * *")

if !Snails.env.test? && Snails.app.demo_driver?
  ActiveJob.recurring(DemoTrafficJob, 30)
end
```

That last block is the demo driver: every 30 seconds it enqueues normal, slow, and failing work through the real queue, so the log and trace streams never sit empty. The slow job sleeps a real 1.2 seconds as queue work, which is why its trace honestly earns the "slow" mark. `GET /up` reports the newest log and trace timestamps, so a quiet demo and a dead one are distinguishable at a glance.

Tracing turns on in the same file. Trail chooses the transport by environment — a file capture in tests so the harness can inspect spans, OTLP in production — and opts into parameterized SQL text on spans (bound values stay placeholders; the core never puts a bound value on a span):

```ruby
Snails.tracer.db_query_text = true
Snails.tracer.trace_policy = TrailTracePolicy.new

if Snails.env.test?
  Snails.tracer.transport = TraceFileCapture.new(
    File.expand_path("../tmp/test-traces.jsonl", __dir__)
  )
  Snails.tracer.sample_rate = 1.0
elsif Snails.app.trail_otlp_configured?
  Snails.tracer.transport = Snails::Tracer::OTLPTransport.new(
    endpoint: Snails.app.trail_otlp_endpoint,
    token: Snails.app.ingest_token!
  )
  Snails.tracer.sample_rate = Snails.app.trail_sample_rate
end
```

With a transport configured, the framework's spans appear with no app code: one per request, one per query or write, one for each job enqueue and run. Trail's policy keeps its own collector routes and internal jobs out of that stream. The [tracing chapter](https://snails-rb.org/manual/tracing/) covers the sampler and linking rules; this block is just the switch.

## What Trail is not

Trail is not an APM. The public deployment closes external OTLP ingest (proxied requests answer 404), keeps one shared demo account, and prunes logs and traces after seven days. There are no metrics, probes, or service maps. And the query agent that writes the SQL is not in this repository.

None of those limits is pasted on afterwards. Each one is a decision in app code: ingest closed at the edge, retention owned by the model, the agent kept outside the trust boundary. That is the part of Trail I'd point another developer at. Snails carries the server, the queue, the database, and the tracer; the app owns sessions, the SQL policy, storage, and the screen. Build yours in that order — routes, a base controller, a policy you can point at — and the demo explains itself.

Source: [github.com/snails-rb/trail-demo](https://github.com/snails-rb/trail-demo).
