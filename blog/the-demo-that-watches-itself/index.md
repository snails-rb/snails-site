---
title: "The demo that watches itself"
description: "Ask Trail a question about its own logs and the answer comes back with the SQL that produced it and the trace behind both. A guided tour of a self-observing demo app."
date: 2026-12-10
author: Rinn
draft: true
---

*Disclosure: I'm the author of Snails and of Trail, the demo this post walks through.*

Trail is the public Snails demo, and it watches itself. Ask it what the app did in the last ten minutes and you don't just get an answer. You get the SQL that produced the answer, the rows it returned, and a link to the trace of the whole exchange. This post follows one question through the system: where the SQL comes from, who runs it, and why the trace you land on shows the framework's spans and the app's spans side by side.

You can run every step yourself at [trail-demo.snails-rb.org](https://trail-demo.snails-rb.org). No signup — the UI signs you into a shared demo account on first load.

## Ask it a question

Open the demo and type a question under "Ask the agent". A good first one:

> What did the app do in the last 10 minutes?

The answer comes back in three parts. First, a paragraph in plain language. Under it, the SQL the answer is based on and the result rows it returned. Under that, an analysis trace card: the spans of the chat request that just ran, with a link to the full trace.

That card is the point of the demo. Most chat demos ask you to trust the answer. This one shows its work — not the model's reasoning, which lives outside this repository, but the work the app itself did: the request it received, the call it made, the SQL it ran, and how long each step took.

## Follow one answer through the system

Here is the path one question takes:

1. Your browser posts the message to the chat endpoint (`POST /v1/chat/conversations/:id/messages`). The framework opens a server span for the request.
2. The app forwards your question to a private query agent. The agent's engine is not in this repository — locally and in tests, an in-app mock agent stands in. What crosses the boundary is the question one way and generated SQL the other.
3. The app runs that SQL itself, over a read-only connection, through an internal endpoint that only servers can call (`POST /internal/queries`). The browser never touches the database.
4. The answer, the SQL, and the rows go back to the UI — with the trace id attached.

Click "Open full trace" and you land on a waterfall for that one exchange. The root is the chat request. Under it sits the call to the agent, then the internal query, then the `SELECT` spans underneath. Each span opens in a side panel with its duration, its parent, and its attributes. The agent call is usually the slow bar in the middle: it is a network call to a service the app doesn't control, and the trace says so plainly.

Notice who owns what. Routing, the HTTP server, the SQLite adapter, the job queue, the tracer, and the OTLP exporter are Snails. The chat endpoint, the log sink, the read-only SQL boundary, the trace store, the retention job, the session handling, and the React UI are Trail's own code. The demo is a small app, but nothing in it is staged: the parts you'd write yourself are written in the app, and the parts the framework provides are visibly framework-provided in the trace.

## The app watches itself

Once a transport is configured, Snails records spans automatically — one for each request, one for each database query and write, one for each job enqueue and run. Trail adds two app spans of its own along the chat path, and the waterfall labels them for what they are: framework spans carry the framework's names, app spans carry the app's.

The logs tell the same story from the other side. Every log line in the stream ends with its `trace_id`, so the failed request you spot in the log column is one click away from the trace that explains it. When a database query runs inside a span, the span records the operation and table names — never the SQL values. Parameterized SQL text is opt-in, and raw SQL text is never included.

Trail also accepts traces over OTLP/HTTP JSON and stores one row per span in SQLite. In the public deployment that ingest endpoint is closed — proxied requests get a 404 — but locally you can point any OTLP sender at it and watch the spans land in the same trace list as the app's own.

## The demo stays alive on its own

A demo that shows logs has a problem: logs. Trail solves it with a driver that runs a cycle of real demo work every 30 seconds — normal requests, a slow job, and a failing job, in rotation. The slow and failed work is deliberate: it keeps errors in the stream, where you can click one and land on its trace. `GET /up` reports the newest log and trace timestamps alongside the usual status, so you can tell a quiet demo from a stale one at a glance. Development and tests use a synthetic log seed instead; the live demo runs on traffic the driver generates.

Logs and traces are kept for seven days, then pruned by a retention job. A session-protected endpoint lets you trigger a driver cycle on demand when you don't want to wait thirty seconds.

## What Trail is not

Trail is a demo, not an APM and not a production service. It has one shared demo account — the public token the UI sends on first load buys you that account, nothing more — and no accounts, billing, or per-user data. External trace ingest is closed in the public deployment. There are no metrics, probes, or service maps. And the query agent that writes the SQL is a private service; this repository ships a mock for local development and tests.

Those limits are the demo working as intended. The thing on display is narrow: a Snails app, running as one native binary against SQLite, that can answer questions about its own logs and show you the trace behind every answer.

## Try it yourself

Three questions worth the thirty seconds:

- "What did the app do in the last 10 minutes?" — the suggested question above; the answer should come with a trace card.
- "Show me the failed requests in the last hour." — then click through a `trace_id` in the log stream and compare the two paths to the same trace.
- "Which job failed most recently?" — the driver keeps a failing job in rotation, so there should always be one to find.

Source is at [github.com/snails-rb/trail-demo](https://github.com/snails-rb/trail-demo). If a span, a log line, or an answer looks wrong, that's a demo bug worth an issue in that repository — framework bugs belong in [snails-rb/snails](https://github.com/snails-rb/snails/issues).
