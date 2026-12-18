---
title: "The JVM Didn’t Record What You Need"
date: "2027-01-12"
description: "BTrace 3.0 asks what live instrumentation can do when the diagnostic question arrives after startup—and after the incident begins."
authors:
  - "jaroslav-bachorik"
image: ""
categories:
  - "Java Core"
  - "Observability"
related_posts: []
---

<!-- EDITORIAL TODO — No image has been created. Concept: a running JVM as a night-time city map, with one important route unlit until an observer switches on a small, temporary signal. Image-generation brief: editorial illustration, 16:9 landscape, restrained technical palette, layered JVM process map with one newly illuminated method path and a few observation points; no readable labels, logos, dashboards, or faux code. Keep the visual quiet and legible when cropped to a social card. -->

## Nobody measured that method

A service starts responding slowly. The logs show the request arriving and finishing. They do not show which internal call took the time. Yesterday’s recording shows a different workload.

The JVM cannot reconstruct a method duration it was never asked to measure.

The log format is not at fault. Logs, metrics, and recordings preserve what their producers were configured to collect. When the question turns on a method or library nobody instrumented, the evidence may not exist.

BTrace is built for that gap. It can attach to a running Java process, compile a probe, and transform matching classes through the JVM instrumentation API. The probe’s handler runs at the selected bytecode locations. An ordinary verified probe observes those locations; it does not directly replace the target method’s return value or arguments. If the target JVM permits attachment and retransformation, BTrace can instrument the live process without a restart.

“Dynamic tracing” still does not mean “no impact”. Handler work and extension calls matter.

Dynamic instrumentation can start collecting new evidence now. It cannot recover an earlier call.

## One question, one probe

The BTrace 3.0.0 command line lets you write a simple probe without creating a Java file. The release checklist runs this example against the repository’s small order-service demo:

```bash
btrace -n 'OrderService::processOrder @return { print method, time }' <PID>
```

The query asks for timing at the method’s return, for calls that happen after the probe is installed. The demo application, [`OrderServiceApp`](https://github.com/btraceio/btrace/blob/v3.0.0/demos/01-oneliner/OrderServiceApp.java), gives you a repeatable target with a deliberately slow branch. This is a live observation of a synthetic program, not a production story or benchmark.

Exit the client normally and the probe is removed. Detach the client and the probe keeps running. Article 5 follows the investigation through the oneliner workflow, including what happens when the client connection is lost.

## The idea has not changed

BTrace’s 2.2.6 README describes it as a “safe, dynamic tracing tool” and compares its role to DTrace: instrument classes in a running Java program to inject tracing code. The model carries over to 3.0. You specify where to observe and what to report. The agent transforms bytecode in the target JVM.

“Safe” describes a constrained probe language. The verifier checks ordinary probes before they run and restricts operations such as loops, object creation, synchronization, and calls outside BTrace’s utilities and permitted extension services. Those restrictions limit how a probe can alter application behavior. They do not stop a frequently triggered handler from consuming CPU, producing too much output, or exposing data. Article 3 examines the difference between limiting what code can do and limiting what it costs to observe a hot path.

BTrace does not infer from a symptom which method matters. You supply a class and method pattern; the agent installs handlers at the selected locations. A broad match may help explore an unknown path, but it changes how many application events reach the probe. A narrow match produces less data and usually a result that is easier to interpret. It also needs a better first hypothesis.

Instrumentation lets you add an observation after the application is already running. You still choose what to observe, read the output, and decide when you have enough evidence. The engineering problem is making that practical without hiding its cost or suggesting the tool can choose what to observe on its own.

## What changed around the probe

The 3.0.0 release notes mark 3.0 as the first major release since 2.2.6. The basic task is the same: observe a running process. The migration guide and implementation show what changed around it. BTrace moved to a single masked distribution JAR, added an extension model, and gained a second instrumentation path for newer class files.

Each change sits at a different boundary. The agent has to load without crowding the application’s class namespace. Probe code has to be constrained, and a verifier is not a resource governor. The tool has to recognize class-file versions newer than its existing library supports. And the oneliner still has to compile to code that satisfies the same probe rules.

The rest of the series follows those boundaries. Article 2 starts with packaging: one JAR does not mean one class loader. Article 3 asks why a valid probe can still be expensive to run. Article 4 turns to class-file compatibility: a standard JDK class-file API does not guarantee support for every future bytecode feature. Article 5 follows the one-line probe from the command to the target JVM. Article 6 looks beyond the CLI: a conversational request can lead to agent attachment, so it is not necessarily read-only.

The client has to reach the target JVM, where class identity and visibility rules determine whether a handler can run. The agent checks probe code. It also has to recognize the target’s class-file format before it can weave a call site.

The command can be short. The constraints behind it are not.

## What live tracing cannot give you

BTrace’s model is useful when you know the code path well enough to ask a narrow question, and when the target JVM permits attachment or was started in a supported agent mode. A log or recording can answer a question if it captured the information you need. A BTrace probe changes the observation plan for calls that happen next.

It cannot recover data from before the probe existed.

You still have to choose a scope, assess the output, and stop the probe. Not every class-loading arrangement or JDK version is a supported target.

The one-liner depends on a parser, compiler, client, protocol, agent, class-file transformer, and runtime dispatch path. The next question is how to package those pieces without making them part of the application’s class-loading world.

## References

- [BTrace 2.2.6 README](https://github.com/btraceio/btrace/blob/v2.2.6/README.md)
- [BTrace 3.0.0 release notes](https://github.com/btraceio/btrace/blob/v3.0.0/.github/release-notes/v3.0.0.md)
- [BTrace 3.0 oneliner guide](https://github.com/btraceio/btrace/blob/v3.0.0/docs/OnelinerGuide.md)
- [The `OrderServiceApp` demo source](https://github.com/btraceio/btrace/blob/v3.0.0/demos/01-oneliner/OrderServiceApp.java)
