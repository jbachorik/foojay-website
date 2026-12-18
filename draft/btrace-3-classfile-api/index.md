---
title: "Two Bytecode Backends, One Probe Contract"
date: "2027-03-23"
description: "BTrace 3.0 keeps its ASM pipeline and adds the JDK Class-File API for class files beyond the version it has validated."
authors:
  - "jaroslav-bachorik"
image: ""
categories:
  - "Java Core"
  - "OpenJDK"
  - "JEPs"
related_posts: []
---

<!-- EDITORIAL TODO — No image has been created. Concept: one class-file stream splitting into two transformation paths and reconverging at the same BTrace probe-dispatch call sites. Image-generation brief: 16:9 editorial diagram-like artwork, one path rendered in precise layered blocks and one in a clean JDK API motif, both converging on a shared runtime call-site symbol; no labels, logos, literal bytecode, or implication that ASM has been removed. -->

## The parser is older than the class

A bytecode tool can have a valid transformation for a method and still fail before it reaches that method. If the class-file parser does not recognize the class version, the tool cannot safely inspect the structure it is meant to transform.

BTrace’s original instrumentation pipeline uses ASM. Each ASM release knows the class-file structures that existed when it was built. A newer ASM may parse newer versions, but BTrace still has to validate its matching, frame handling, and probe insertion on them. So BTrace sets an explicit ceiling: the ASM backend handles class-file major versions through **71**, which the 3.0.0 documentation maps to Java 27.

The ceiling reflects what BTrace has validated, not what a particular ASM binary can parse.

[`AsmInstrumentationBackend`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java/io/btrace/instr/AsmInstrumentationBackend.java) says to raise it only after the pipeline has been validated on the newer version.

## Keep the old path; add a second one

BTrace 3.0.0 has a small internal [`InstrumentationBackend`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java/io/btrace/instr/InstrumentationBackend.java) interface. The transformer reads the class-file major version and the `btrace.instr.backend` property, and asks [`BackendSelector`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java/io/btrace/instr/BackendSelector.java) which implementation to use:

| Selection | Class-file major version | Backend selected | Requirement |
|---|---|---|---|
| `auto` (default) | 71 or lower | Existing ASM pipeline | The ordinary backend |
| `auto` (default) | Above 71 | JDK Class-File API backend | The agent must run on JDK 24 or newer |
| `classfile` | 51 or higher | JDK Class-File API backend | The agent must run on JDK 24 or newer |
| `classfile` | Below 51 | Existing ASM pipeline | Probes dispatch through `invokedynamic`, which requires version 51 |

The selector does not try ASM first and fall back on a parse error. In the default `auto` mode, it routes by the documented ceiling.

If the API backend cannot load, the selector reports the loading failure. The transformer names the class it could not instrument and leaves that class uninstrumented.

In 3.0.0, `-Dbtrace.instr.backend=classfile` opts into the API backend for classes from major version 51 (Java 7) onward, on JDK 24 or newer. If the backend cannot load, the selector logs one warning and keeps using ASM. Class files below version 51 stay on ASM in every mode. Probes dispatch through `invokedynamic`, and only ASM raises an older class file to version 51 and recomputes its frames. BTrace reads the property for each class, so the agent argument `$btrace.instr.backend=classfile` also works on dynamic attach.

With the default setting, the selector keeps using the ASM backend it already created and does not load the Java 24 implementation. The Java 24 classes load only when the transformer sees a version above 71 or, with the opt-in, the first eligible class. Startup does not depend on classes the running JVM might not understand, and a loading failure still shows up when the API backend is needed.

The new implementation lives in a Java 24 source set. The main agent is still compiled against the Java 8 API and loads `ClassFileApiBackend` reflectively and lazily. The backend uses `java.lang.classfile.ClassFile` to parse and transform the class. It injects the same BTrace `invokedynamic` handler dispatch as the rest of the agent.

The agent is not a multi-release JAR.

The Java 24-compiled backend class is merged into the agent artifact. The Java 8-compiled selector has no direct symbolic reference to `java.lang.classfile`; it names the backend reflectively. On an older JVM, the ASM route handles the class versions it supports and the newer class never loads. When a class above the ceiling reaches a JVM that can run it, the selector can load the Class-File API backend. The main source stays on its older API baseline.

A Java 8 runtime still cannot transform a class file it cannot load.

[JEP 484](https://openjdk.org/jeps/484) finalized the JDK Class-File API in Java 24. It parses, generates, and transforms class files. It knows nothing about BTrace’s matching rules, handler argument mapping, or instrumentation policy. Those are still BTrace’s job.

## The interface is easy; parity is the work

The two backends must agree on what a probe means. Does a `RETURN` handler run at every return? Does a `LINE` probe honor the selected method set? Which values can a handler receive for a call, field access, or synchronized block? A shared interface cannot answer any of that.

The [`ClassFileApiBackend`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java24/io/btrace/instr/ClassFileApiBackend.java) builds metadata for matching without constructing an ASM `ClassReader`, gathers matching handlers, then transforms the method bodies. The implementation has explicit branches for BTrace probe kinds and handler parameters.

The repository’s design-principles document requires sibling implementations to stay in step, and it cites fixes where the ASM and Class-File API paths had disagreed. One fix made the ASM backend apply a `LINE` probe only to methods selected by the user. Another corrected `@Duration` so it was measured at every return, not only the first. In the final release, constructor `ENTRY` probes run after the delegating `this(...)`/`super(...)` call, and the Class-File API backend follows ASM in dropping handlers whose `@Self`, arguments, or `@Return` do not fit the probed site.

None of those were parser failures. They were drift in probe behavior.

The backends share matching logic, but each has to place callbacks around instructions, manage local slots for return values and durations, and preserve valid stack maps after transforming a method. The Class-File API implementation requests full stack-map generation because reusing frames that predate added locals could leave invalid metadata.

A fix that lands in one backend must be mirrored in the other, unless the change explains why it does not apply there.

[`BackendSelectorTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/test/java/io/btrace/instr/BackendSelectorTest.java) checks routing. [`ClassFileApiBackendTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/test/java/io/btrace/instr/ClassFileApiBackendTest.java) builds class-file fixtures and checks injected call sites and handler shapes. The integration test exercises higher-risk probe families against a newer target JDK. [`BackendParityTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/test/java/io/btrace/instr/BackendParityTest.java), added for the final release, runs every test trace through both backends and records the differences it finds in a build report. A repository guard checks that both backends dispatch every declared `Kind`.

The `java24` source set compiles with a JDK 24 toolchain. The focused backend tests are enabled on JDK 24+, while fixtures with class-file major version 72 are exercised in the configured JDK 28 lane. The release checklist calls for an early-access JDK lane alongside the supported JDK matrix. The evidence that the backend handles newer class files is integration tests passing on those files. A test skipped locally is not evidence.

## What the second backend does not promise

By default, the new path is for classes beyond major version 71. It requires the target JVM (the one hosting the agent) to provide the Java 24 Class-File API. The 3.0.0 release notes describe Java 28 class files as the forward case at the time of release. That is a statement about one version, not a guarantee of support for every future Java version.

The main agent source still targets the Java 8 API, and the Class-File API does not exist before JDK 24. Keeping ASM as the default keeps that older runtime path working. The Java 24 source set adds a second backend for the class files that need it.

The price is two implementations to maintain.

The Class-File API parser knows the class-file format of the JDK that supplies it. BTrace still has to match and transform the bytecode structures it encounters, preserve valid stack maps, and keep handler dispatch consistent with the ASM path. The backend requests full stack-map generation for transformed classes. That setting is about frame validity; it is not a performance measurement.

The 3.0.0 repository publishes a benchmark comparing the two backends’ transformation time and allocation per instrumented class; the results are in the architecture document. They measure the transformation, not the cost of running the probe it inserted.

The ASM backend has years of accumulated behavior around BTrace handler parameters and edge locations. The Class-File API path has to reproduce the cases BTrace supports without depending on ASM to parse the newer target class: entry and return, method calls, field and array access, allocation, exceptions, and synchronization. The `ClassMeta` abstraction is part of that separation. Matching needs class names, annotations, and loader identity to decide whether a probe applies. None of that requires every backend to create an ASM `ClassReader`.

A new class-file construct may parse cleanly and still expose a bug in a transformer’s assumptions. BTrace answers with three things: it states where validation of the ASM route stops, selects the other backend above that ceiling by default, and makes backend parity part of testing and review for both implementations.

If parsing fails, BTrace warns and skips the transformation. If the backend is unavailable for a class version that requires it, the agent reports the issue and leaves the class uninstrumented.

Either way, the bytecode stays as it was.

A standard API can remove one dependency on a third-party parser’s release cadence. It does not remove the work of validating BTrace’s transformation logic against new class-file features. The backend tests check whether transformed classes remain valid and whether probes behave the same on both backends.

## References

- [BTrace instrumentation backend design](https://github.com/btraceio/btrace/blob/v3.0.0/docs/architecture/InstrumentationBackends.md)
- [BTrace backend parity principle](https://github.com/btraceio/btrace/blob/v3.0.0/docs/architecture/DesignPrinciples.md#p4-sibling-implementations-stay-in-step)
- [JEP 484: Class-File API](https://openjdk.org/jeps/484)
- [Class-File API tests for newer class files](https://github.com/btraceio/btrace/blob/v3.0.0/integration-tests/src/test/java/tests/ClassFileApiTests.java)
