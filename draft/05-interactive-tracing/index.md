---
title: "A One-Line Trace Has a Compiler Behind It"
date: "2026-11-23"
description: "Follow a BTrace 3.0 investigation from a short latency question through parsing, probe compilation, bytecode injection, and cleanup."
authors:
  - "jaroslav-bachorik"
image: ""
categories:
  - "Java Core"
  - "Debugging"
  - "Developer Tools"
related_posts: []
---

<!-- EDITORIAL TODO — No image has been created. Concept: a single terminal line unfolding into a compiler pipeline and then collapsing back to a handful of measured events. Image-generation brief: 16:9 editorial illustration, left-to-right flow from a short shell query to an AST-like branching, generated Java source, a probe call site in a method, then a small stream of output; elegant and technical, no readable code, logos, or fabricated terminal screenshot. -->

## The command looks too small to be real

A request handler is slow, but only some of the time. You know the process ID and you have a suspect class. You do not know which method is responsible. Before you set up a profiler, ask which methods cross a latency threshold:

```bash
btrace -n 'OrderService::* @return if duration>200ms { print method, duration }' <PID>
```

Read it left to right: instrument methods on `OrderService`, observe normal returns, keep invocations that take longer than 200 milliseconds, print the method name and duration. The `@Duration` value is in nanoseconds. The filter’s threshold is in milliseconds, which is easier to read than the raw number the `duration` action prints.

Run it against the small [`OrderServiceApp`](https://github.com/btraceio/btrace/blob/v3.0.0/demos/01-oneliner/OrderServiceApp.java) demo. Its `chargeCard` method takes a deliberately slower branch on about one call in ten. `validateOrder` throws on another branch, and the application catches the exception. The one-in-ten comes from the demo’s code, not from a deployed service.

## The one-liner is a little language

The text after `-n` does not go to Java or to a shell-like evaluator. The client hands it to a dedicated lexer, parser, and validator in `btrace-compiler`. The syntax tree holds one class pattern, one method pattern, one location, an optional filter, and an action block.

The [parser](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-compiler/src/main/java/io/btrace/compiler/oneliner/OnelinerParser.java) accepts `@entry`, `@return`, and `@error`. The validator rejects combinations such as a duration filter at entry or a return-value identifier at an error location. The action block supports `print` for selected values, `count`, `time`, and `stack`.

It cannot contain arbitrary Java statements.

The [code generator](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-compiler/src/main/java/io/btrace/compiler/oneliner/OnelinerCodeGenerator.java) turns that syntax tree into ordinary BTrace Java source. It emits an `@BTrace` class, an `@OnMethod` annotation, the required handler parameters, and the body for the selected actions. For a duration filter, it converts the threshold from milliseconds to nanoseconds. For `count`, it generates a counter and an `@OnEvent` handler to report it.

The client’s `-n` path passes the generated source to the normal BTrace compiler through `compileSource`. Only then does the client attach and submit the class bytes. The command is short because the compiler translates it into the existing probe model.

The probe still goes through bytecode verification.

## One question at a time

Start the demo and identify its PID:

```bash
java demos/01-oneliner/OrderServiceApp.java
jps -l
```

With the 3.0 `btrace` command available, deploy the broad latency filter:

```bash
btrace -n 'OrderService::* @return if duration>200ms { print method, duration }' <PID>
```

When the slow branch runs, both `chargeCard` and its caller `processOrder` can cross the threshold, because the caller’s time includes the callee’s. In one local run against the demo, the output included:

```
chargeCard 334453042
processOrder 375747875
```

Those are nanoseconds from one run of the fixture. They change with the random branch and the machine. This is what the probe prints, not a benchmark.

The result points at `chargeCard` as a candidate for the latency. It says nothing about why some requests fail. The demo has a separate failure path: `validateOrder` throws an `IllegalStateException` that its caller catches. Exit the latency probe, then ask a second question at that error boundary:

```bash
btrace -n 'OrderService::validateOrder @error { print method, stack(8) }' <PID>
```

This asks where `validateOrder` throws and prints a bounded stack. The `stack` action starts at the caller. The probed method is not in the printed frames, so the expression prints `method` next to them. In a real investigation, check the stack for sensitive class or method names before you keep or share it. What you can keep or share depends on your environment, not on the probe syntax.

The [integration test](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-compiler/src/test/java/io/btrace/compiler/oneliner/OnelinerIntegrationTest.java) exercises parse → validate → generate → compile with the real compiler, including return filters, argument filters, error locations, and multiple actions. It compiles the generated Java instead of only checking the text. A source generator can emit plausible Java that still fails BTrace’s verifier.

In a class pattern, `*` stays within one package segment, `**` crosses package separators, and slash-delimited patterns are regular expressions. The generator converts these to the patterns the agent already understands.

## When one line is not enough

The language has one probe point. It cannot combine several probes, keep arbitrary state, build histograms, attach to a `CALL` or field location, or express compound filter logic. The [oneliner guide](https://github.com/btraceio/btrace/blob/v3.0.0/docs/OnelinerGuide.md) lists these limits.

A tiny grammar is easier to inspect and validate than unrestricted Java in a command string.

Exit the error probe and try an entry filter. This one compares an argument without writing a class:

```bash
btrace -n 'OrderService::validateOrder @entry if args[0]=="priority" { print method, args }' <PID>
```

The filter supports a small set of comparators and one predicate. Check what an argument holds before you print it. In this demo it is an order identifier. In a real service it could be a token or a customer value.

The syntax does not tell you whether the value is safe to print.

Switch to a full BTrace script when you need state across callbacks (correlated entry and exit state, for example), several event locations, custom aggregation, extension services, or a reusable artifact. A one-liner generates a script for the same instrumentation engine, under the same safety rules. In a full script you write the handler class yourself. If you leave out the BTrace DSL and annotation imports, the compiler injects the flat DSL import and the annotation package. `AutoImportTest` checks that a script with no explicit imports still compiles.

## When the probe ends

While the probe is active, the transformed method reaches the BTrace dispatch call site and, on a match, the handler. On a normal client exit, BTrace unregisters the probe and invalidates its `invokedynamic` dispatch sites. Later calls no longer enter the handler.

Invalidation cannot preempt a handler that was already running when the probe stopped.

The `startupRetransform` setting defaults to `true`. It controls whether matching already-loaded classes are retransformed when a probe is installed and when it is removed. After exit, with retransformation enabled, BTrace transforms those classes again without the probe.

With retransformation disabled, the agent still invalidates the dispatch sites and the handler target becomes a no-op. That exit path does not restore the transformed bytecode. The dispatch instruction can stay in the method. Its residual cost is not measured here.

BTrace’s `IndyDispatcher` explains why the call site is mutable: a constant call site could keep a handler reachable after runtime teardown.

Use a narrow probe, watch the output while it is useful, then leave through the normal exit path. If you detach on purpose, BTrace keeps the probe running so you can reconnect to it or stop it later.

“The client disconnected” and “the probe was removed” are different events.

## Short syntax, real runtime change

A one-line command still crosses several boundaries. User text becomes a syntax tree, generated Java becomes verified probe bytecode, and the client sends the probe to the agent, which transforms matching classes in the target JVM. The syntax expresses one diagnostic question. To answer it, BTrace deploys a probe that adds work to live calls. It cannot recover calls that already happened.

The final article looks at how an AI host can install instrumentation through BTrace’s separate MCP integration rather than just read telemetry.

## References

- [BTrace oneliner guide](https://github.com/btraceio/btrace/blob/v3.0.0/docs/OnelinerGuide.md)
- [Oneliner code generator](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-compiler/src/main/java/io/btrace/compiler/oneliner/OnelinerCodeGenerator.java)
- [Compiler auto-import tests](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-compiler/src/test/java/io/btrace/compiler/AutoImportTest.java)
- [Client `-n` implementation](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-client/src/main/java/io/btrace/client/Main.java)
- [Probe dispatch and invalidation](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-runtime/src/main/java/io/btrace/runtime/IndyDispatcher.java)
- [Order-service demo source](https://github.com/btraceio/btrace/blob/v3.0.0/demos/01-oneliner/OrderServiceApp.java)
