---
layout: post
title: "heapdigger: AI-driven Java heap dump analysis for OutOfMemoryError"
date: 2026-12-03 12:00:00 +0200
categories: java memory
description: Let an AI agent such as Claude Code or Codex find the cause of a Java OutOfMemoryError. heapdigger analyzes heap dumps with the Eclipse MAT engine.
---

### The problem

A Java service dies with `java.lang.OutOfMemoryError: Java heap space` and, thanks to `-XX:+HeapDumpOnOutOfMemoryError`, leaves a heap dump behind: a binary `.hprof` file that is often
several gigabytes. More and more of my debugging happens together with an AI agent such as Claude Code or Codex, so the
natural next step is to ask it: *find out why the service ran out of memory*. But an agent can't read a heap dump
directly. It needs a tool it can ask questions.

### Why can't an agent just use Eclipse MAT?

[Eclipse Memory Analyzer (MAT)](https://eclipse.dev/mat/){:target="_blank"} is the reference tool for heap dumps: the
dominator tree, retained sizes, paths to GC roots, a leak suspects report. But it's a desktop application, and an agent
can't click through a GUI.

MAT also has a batch mode (`ParseHeapDump.sh`), and it gets surprisingly close. An agent can generate the HTML leak
suspects report and read it, and it can even run single queries, including OQL, through the
`org.eclipse.mat.api:query` report. The problem is that every question is a cold start: a new JVM, the Eclipse
runtime booting, the snapshot reopened, and the answer written into a zipped report that has to be unpacked and parsed.
MAT reuses its index files, so it doesn't parse the dump from scratch, but nothing else carries over between calls.

That matters because a real investigation is not one report. It's a loop of 10 to 30 small questions, where each one
builds on the previous answer: *what retains this? what is inside it? why is it still alive? how many of them are
like this?* That loop has to be cheap.

### What does an agent need?

1. A session that stays loaded between questions.
2. Small, structured answers with handles, such as object addresses, that the next question can use.
3. Hints about what to ask next.
4. Calls that never block longer than the agent's tool timeout.
5. Instructions for the workflow.

[heapdigger](https://github.com/romangr/heapdigger){:target="_blank"} is a command-line tool built around exactly that.
It uses MAT's engine for the heavy lifting, keeps the snapshot loaded in a background daemon, answers in JSON, and comes
with an [Agent Skill](https://agentskills.io){:target="_blank"} that teaches the agent how to use it.

### How does an agent find the leak?

To show it, I wrote a small demo shop service with a typical bug, ran it with `-Xmx256m` until it died with
`OutOfMemoryError`, and gave the dump to Claude Code (Opus 5.5, non-interactive mode) with this prompt:

> The service crashed with OutOfMemoryError; the dump is ./dumps/java_pid66372.hprof. Find the cause and point me to
> the code.

The prompt doesn't mention heapdigger. The agent found the installed skill by itself. Everything below is from the
recorded transcript; I only shortened the output[^edits].

**Opening the dump.** The first call starts indexing in the daemon and returns immediately with a session id:

{% highlight bash %}
heapdigger open ./dumps/java_pid66372.hprof
{% endhighlight %}

{% highlight json %}
{
  "ok" : true,
  "engine" : "mat",
  "data" : { "session" : "s:08b1d3", "state" : "indexing", "phase" : "starting", "progress" : 0.0 },
  "hints" : [ "heapdigger wait s:08b1d3" ]
}
{% endhighlight %}

The daemon keeps the indexed snapshot in memory, so from now on every question is just a query: no JVM startup, no
reopening.

**Waiting without hitting the tool timeout.** Agents usually can't run one command for more than a few minutes, and
indexing a big dump can take longer. `wait` blocks only up to `--timeout`, and returns the current state if indexing
isn't finished yet. Following the skill, the agent kept it below its own limit and then asked for an overview:

{% highlight bash %}
heapdigger wait s:08b1d3 --timeout 110s && heapdigger info s:08b1d3
{% endhighlight %}

{% highlight json %}
"topRetainers" : [ {
  "addr" : "0x1246c4128",
  "cls" : "java.lang.Class",
  "retained" : { "bytes" : 254130488, "human" : "242.4 MiB", "pct" : 99.24 },
  "label" : "class com.example.shop.SessionRegistry"
}, ... ]
{% endhighlight %}

> Dump is indexed: 99% of the 244 MiB heap is held by the static `com.example.shop.SessionRegistry` class. Next I'll
> check what it holds.

**Following addresses.** Every object in every answer has an address, and the agent passes them straight into the next
call. Asking what the class retains (`dominators --root 0x1246c4128`) leads to a `ConcurrentHashMap` with
`size=1264`. Inspecting the class object shows the static field holding it:

{% highlight json %}
"fields" : [ { "name" : "SESSIONS", "type" : "object",
  "value" : { "addr" : "0x123ff7c58", "cls" : "java.util.concurrent.ConcurrentHashMap",
              "retained" : { "human" : "242.4 MiB", "pct" : 99.24 }, "label" : "size=1264 capacity=2048" } } ]
{% endhighlight %}

Not every call worked. The agent tried `heapdigger detect s:08b1d3 --limit 5`, but `detect` has no `--limit` option.
The error is JSON too, with the usage text included, so the agent simply continued with what it had.

**Looking inside one entry.** The agent listed the largest sessions and inspected one of them:

{% highlight bash %}
heapdigger instances s:08b1d3 com.example.shop.UserSession --sort retained --limit 3
heapdigger object s:08b1d3 0x1244618a8
{% endhighlight %}

{% highlight json %}
"fields" : [
  { "name" : "id", "value" : { "cls" : "java.lang.String", "label" : "len=36 (value redacted)" } },
  { "name" : "user", "value" : { "cls" : "java.lang.String", "label" : "len=10 (value redacted)" } },
  { "name" : "cart", "value" : { "cls" : "com.example.shop.Cart", "retained" : { "human" : "10.0 KiB" } } },
  { "name" : "recommendations", "value" : { "cls" : "byte[]", "retained" : { "human" : "192.0 KiB" }, "label" : "length=196608" } },
  { "name" : "history", "value" : { "cls" : "java.util.ArrayList", "label" : "size=93 capacity=109" } },
  { "name" : "active", "type" : "boolean", "value" : false }
]
{% endhighlight %}

Note the redacted strings: heap dumps contain user data, tokens and passwords, so heapdigger doesn't show string or
array contents unless you pass `--show-values`. That's a sensible default when the dump is being read by an LLM.

> Each session holds a 192 KiB `recommendations` buffer, and this one has `active=false` but is still registered. Next
> I'll count inactive sessions and read the code.

**Ad-hoc questions with OQL.** To check whether this session is typical, the agent used MAT's query language. Its first
attempt with `COUNT(s)` failed, because MAT's OQL has no `COUNT` function. It used the `total` from the paged result
instead:

{% highlight bash %}
heapdigger oql s:08b1d3 "SELECT s FROM com.example.shop.UserSession s WHERE s.active = true"
# "total":51
{% endhighlight %}

So 51 sessions are active, and the remaining ~1,214 of the 1,265 belong to users who have already logged out.

**Closing the loop with the code.** Finally, the agent searched the sources and read `SessionRegistry.java`:

{% highlight java %}
public void logout(String id) {
    UserSession session = SESSIONS.get(id);
    if (session != null) {
        session.invalidate();
    }
}
{% endhighlight %}

This is the step a GUI tool can't do in the same conversation. The final answer (shortened):

> The memory is being held by a session leak. `SessionRegistry.logout()` marks a session as inactive but never takes
> it out of the static `SESSIONS` map, so every session ever created stays in memory.
>
> - **Where it's held:** the static field `SessionRegistry.SESSIONS` retains **242.4 MiB, 99.2% of the heap**.
> - **What fills it:** 1,265 `UserSession` objects at about 200 KiB each, almost all of it the 192 KiB
>   `recommendations` buffer.
> - **Most of them are dead:** only **51 sessions have `active=true`**.
>
> **Fix:** `UserSession session = SESSIONS.remove(id);` in `logout()`. Also consider an idle timeout for sessions
> that never log out, and creating `recommendations` lazily.

The whole session took 35 seconds, including indexing the 260 MB dump.

### What else does it detect?

In this session the agent never ran the detectors, but `heapdigger detect` is usually the fastest start: it returns
findings with an explanation, evidence addresses and suggested `next` commands. On this dump, its first finding is the
`SessionRegistry` class retaining 242.4 MiB, with the map's internal array as the point where the memory accumulates.
Besides big retainers, it looks for:

- ThreadLocal values kept alive by long-lived pool threads;
- class loader leaks (several loaders defining the same classes, typical after redeploys);
- very large or mostly empty (over-allocated) collections;
- off-heap memory pinned by direct `ByteBuffer`s, which doesn't show up in the heap size;
- duplicate strings (opt-in, because it reads every string).

For people, `--format table` gives readable output instead of JSON.

### What about large heap dumps?

Running out of memory while analyzing an out-of-memory dump is a classic. heapdigger estimates the memory and disk
space it needs before indexing, and fails early with an error code and a suggestion, so the agent gets something it can
act on rather than a crashed process. Measured on a 3.6 GB dump with 90 million objects:

- indexing needed a heap of about 0.7× the dump size and took 87 seconds;
- reopening an already indexed dump worked with 0.14×;
- index files took about 1.4× the dump size on disk.

For dumps too big to index on the machine at hand, `heapdigger triage` streams through the file without an index and
returns a class histogram, the biggest arrays and thread stacks in constant memory. The same 3.6 GB dump is scanned in
about a second.

### How does it work under the hood?

MAT's engine is built as Eclipse (OSGi) plugins and isn't published to Maven Central. heapdigger downloads a pinned MAT
release, verifies its checksum, and runs the MAT core on a plain classpath without an OSGi container.

All MAT-specific code sits behind a small engine interface (objects, references, dominators, GC roots), with a contract
test suite that runs against generated heap dumps with known object graphs. The daemon, the views and the detectors
only see that interface, so the engine can be replaced later without touching them.

### How to try it

heapdigger needs Java 21+ and runs on macOS and Linux. The test suite also passes on Windows, but it hasn't been used
there in practice yet. The latest build is published as a continuous release:

{% highlight bash %}
base=https://github.com/romangr/heapdigger/releases/download/continuous
curl -fsSLO "$base/heapdigger.tar.gz"
curl -fsSL "$base/SHA256SUMS" | grep heapdigger.tar.gz | shasum -a 256 -c - \
  && tar -xzf heapdigger.tar.gz
export PATH="$PWD/heapdigger/bin:$PATH"
heapdigger skill install    # for Claude Code, Codex and GitHub Copilot
{% endhighlight %}

Then ask your agent about your next heap dump. The project is open source under the Apache License 2.0, and the bundled
MAT components are under EPL-2.0. It's at an early stage, so feedback and issues on
[GitHub](https://github.com/romangr/heapdigger){:target="_blank"} are very welcome.

[^edits]: The transcript is shortened. I removed one permission retry at the start, split some shell commands the
    agent had chained together, removed JSON fields (marked `...`), and shortened the final answer. Commands, numbers
    and conclusions are unchanged.
