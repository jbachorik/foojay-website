---
title: "A Safe Probe Can Still Be Too Expensive"
date: "2026-11-23"
description: "BTrace 3.0 verifies probe code and adds operator-set budgets, but neither mechanism is a sandbox or a CPU-time quota."
authors:
  - "jaroslav-bachorik"
image: ""
categories:
  - "Java Core"
  - "Security"
  - "Performance"
related_posts: []
---

<!-- EDITORIAL TODO — No image has been created. Concept: a small probe enters a running JVM through two independent gates—one checks what operations the code can perform, the other watches how often it fires. Image-generation brief: 16:9 editorial technical illustration, a JVM process boundary with a verifier gate and a separate rate/lifetime meter, one over-hot probe being disconnected; no padlock cliché, text, logos, or suggestion of complete sandboxing. -->

## Legal probe, bad production day

A probe can pass every verifier rule and still print on every call to a hot method.

“Allowed to run” does not mean “cheap to run.” Formatting output, collecting a stack, calling an extension: each is permitted, and each can get expensive when the instrumented method runs often enough.

Dynamic instrumentation lets you ask new questions of a live JVM, but the probe runs whenever application code reaches an instrumented location. A safe probe language limits what the code can do. It does not bound what each invocation costs.

BTrace 3.0.0 puts its controls at different boundaries. Calling probes “safe” hides where each one stops.

## The verifier narrows the language

The compiler’s [`VerifierVisitor`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-compiler/src/main/java/io/btrace/compiler/VerifierVisitor.java) checks BTrace source. It rejects loops, `try`/`catch`, `throw`, user-written object creation, synchronization, and method calls outside a permitted set. That set includes BTrace utilities, methods in the probe itself, and extension service types that the probe accesses through the extension mechanism. The bytecode verifier has narrow allowances for compiler-generated forms such as `StringBuilder` string concatenation.

The agent’s [`PersistedProbeVerifier`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java/io/btrace/instr/PersistedProbeVerifier.java) checks probe bytecode loaded from a pack. Its comment explains why: a pack carries no proof that it was verified when compiled, so the agent checks the bytes again unless trusted mode is active. The lower-level [`MethodVerifier`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java/io/btrace/instr/MethodVerifier.java) catches bytecode operations such as backward branches, array writes, monitor operations, and calls that are not allowed for an ordinary probe.

`btracec` can persist compiled probes, and a remote client can submit class bytes to an agent. The receiving agent does not take “it compiled once” as proof that the bytes satisfy the current policy. A verifier rejection fails the deployment. There is no fallback to a less-checked probe.

That guarantee covers the probe language, not the target classes. Instrumenting a target class can still fail; the transformer reports class-file parse or transform errors separately.

The restrictions still leave room for cost. A probe may call BTrace’s output and inspection utilities, or an allowed extension service, every time the instrumented method runs. The verifier restricts operations. It does not measure the CPU time a legal handler spends.

Trusted mode turns off ordinary probe verification. The client can ask for it with `-u`; the agent has to permit it. Start the agent with `trusted=true` and you have chosen to run unverified probe code. BTrace’s own [quick reference](https://github.com/btraceio/btrace/blob/v3.0.0/docs/QuickReference.md#restrictions) warns that trusted code can do more than observe.

## A budget is a fuse, not a timer

The 3.0 agent adds two operator-set limits for client-deployed probes: `probeTtl`, the maximum lifetime, and `probeMaxRate`, the maximum executions per second of one probe’s handlers attached to application code. Operator-supplied startup probes that the agent loads at JVM launch from `script=`, `scriptdir=`, or the bundle are exempt. If the agent is first loaded later by dynamic attach, the same kind of startup probe is budgeted. For example:

```bash
java \
  -Dio.btrace.probeTtl=300 \
  -Dio.btrace.probeMaxRate=1000 \
  -javaagent:/opt/btrace/libs/btrace.jar=port=0,probeMaxRate=500 \
  -jar service.jar
```

Here the JVM properties set the ceilings and the launch-time agent argument asks for a tighter rate limit. BTrace uses the smaller value. If the agent is loaded later by dynamic attach, the attaching client cannot set or raise those launch-time limits.

An unset limit means no limit. There is no hidden default ceiling.

The [`BudgetGovernor`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/main/java/io/btrace/agent/BudgetGovernor.java) checks probes on a roughly one-second tick. It compares the accumulated hits for application-attached handlers with the configured rate and checks probe age against the TTL. The rate excludes callbacks the BTrace runtime invokes, such as `@OnTimer` and `@OnEvent`. A probe that runs only in those handlers is bounded by the TTL alone. The governor records a baseline on its first tick, then measures the counter delta between checks. So it catches a short burst after the fact. It does not stop the first expensive call. The threshold counts executions per second, not the work each one does.

When a limit trips, the agent marks the probe tripped, invalidates its dispatch sites, and starts the probe’s exit on a separate thread. A handler that is already running is not preempted. The exit handler can take time too; the governor follows up and may force removal if the probe stays installed too long.

So the budget is a fuse for a probe that fires too often or stays too long. It is not a per-invocation CPU timer, a heap quota, or a hard real-time cutoff.

The unit [`BudgetGovernorTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/test/java/io/btrace/agent/BudgetGovernorTest.java) and integration [`ProbeBudgetIntegrationTest`](https://github.com/btraceio/btrace/blob/v3.0.0/integration-tests/src/test/java/tests/ProbeBudgetIntegrationTest.java) cover hot-versus-quiet probes, TTL removal, operator ceilings, and the launch-time startup-script exemption versus a script loaded by dynamic attach. They are behavioral tests, not an overhead benchmark.

A budget does not decide what an allowed extension can do or who may submit a probe.

## Extension permissions are a linkage decision

The verifier makes an exception for probe calls to extension services. BTrace’s [`ExtensionBridgeImpl`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-core/src/main/java/io/btrace/extension/impl/ExtensionBridgeImpl.java) finds the extension for the service and decides whether its implementation may be linked. If the extension declares a privileged permission, the policy blocks it unless that extension ID is allowed, or privileged extensions are.

The policy guide describes a per-extension allow or deny decision. The permission enum labels risks. The policy does not intercept arbitrary JVM operations to check permissions on each call, and there is no operating-system sandbox around file, socket, thread, or reflective operations. When an implementation is blocked, an optional `@Injected` field can fall back to a stub or shim; a required one fails the deployment.

To allow the StatsD extension, name its ID in `permissions.properties`:

```properties
allowExtensions=btrace-statsd
allowPrivileged=false
```

[`Statsd`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-extensions/btrace-statsd/src/main/java/io/btrace/statsd/Statsd.java) declares `Permission.NETWORK`. Naming the extension lets its implementation link. It does not route each socket operation through a separate BTrace permission check.

Permission to link does not make the extension’s behavior harmless.

## Prepared mode adds a connection boundary

A JVM can start with BTrace and wait for a later client. In this prepared mode, the agent binds to loopback, creates or accepts an owner-protected token file, and authenticates a new connection before protocol negotiation. The client discovers the address, port, and token-file path through the Attach API. The token itself is not put in an agent argument or system property. BTrace does not support exposing this prepared endpoint remotely in 3.0.0.

[`ControlServerTest.dynamicModeUsesLoopbackWithoutAuthentication`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-agent/src/test/java/io/btrace/agent/ControlServerTest.java) checks a server opened for a directly loaded `agentmain` agent: it uses loopback but has no prepared-mode token. If the JVM started with a `premain` agent and `noServer=true`, a later Attach API request can ask that already-loaded agent to start its server. That server keeps the launch-time settings and credentials. [`ProbeBudgetIntegrationTest.serverStartedOnAttachRequiresTheLaunchTimeToken`](https://github.com/btraceio/btrace/blob/v3.0.0/integration-tests/src/test/java/tests/ProbeBudgetIntegrationTest.java) covers that case.

So a dynamic attach does not tell you whether the endpoint requires a token. That depends on how the agent was loaded and what state it was in. Dynamic attachment itself also depends on the target JVM’s Attach API and the local process-access policy.

The agent authenticates the socket before it enters the protocol’s command-reading loop: the client proves it can read the prepared endpoint’s token before it sends any operational command. That is one check per connection. It does not authorize each BTrace instruction or probe callback separately.

## What these controls leave open

A hot path can still pay for each allowed handler until the next rate check disables later dispatch. A low-rate handler can be costly per call. A timer-only probe is bounded by its lifetime, not by the application-handler rate. An extension can do work once it is allowed to link. Trusted mode bypasses verification if you enable it.

When you describe a deployment, name the controls in use and where they stop. Verification restricts operations. Budgets limit lifetime or event rate for eligible probes. Extension policy gates implementation linkage. Prepared-mode authentication protects one connection path.

None of them is a general sandbox, and none guarantees negligible overhead.

## References

- [BTrace probe budgets](https://github.com/btraceio/btrace/blob/v3.0.0/docs/GettingStarted.md#probe-budgets)
- [BTrace startup modes and security boundary](https://github.com/btraceio/btrace/blob/v3.0.0/docs/GettingStarted.md#startup-modes-and-the-30-security-boundary)
- [BTrace permission policy](https://github.com/btraceio/btrace/blob/v3.0.0/docs/PermissionPolicy.md)
- [Prepared-mode authentication tests](https://github.com/btraceio/btrace/blob/v3.0.0/integration-tests/src/test/java/tests/PreparedModeAuthenticationFunctionalTest.java)
