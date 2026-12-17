---
title: "When an AI Assistant Can Instrument Your JVM"
date: "2026-11-23"
description: "BTrace’s external MCP plugin lets an AI host deploy live probes; that makes probe scope, output handling, and cleanup part of the trust boundary."
authors:
  - "jaroslav-bachorik"
image: ""
categories:
  - "AI"
  - "Observability"
  - "Developer Tools"
related_posts: []
---

<!-- EDITORIAL TODO — No image has been created. Concept: an AI host and engineer looking at a narrow, temporary probe path into a running JVM, with a visible exit route and a small stream of returned evidence. Image-generation brief: 16:9 editorial illustration, thoughtful and restrained rather than futuristic, human/operator beside a local terminal, target JVM represented as a process boundary, one highlighted method path and a clear stop control; no robot face, readable text, logo, fabricated screenshot, or implication of autonomous production access. -->

## “Find the slow method” is not read-only

An AI assistant can summarize a thread dump or explain a JFR recording without touching the target process. Ask it to “find the slow method” through BTrace and it may ask a local tool to attach to a JVM, compile a probe, and instrument matching methods.

That is an action on a running application, not a query against existing telemetry.

BTrace 3.0.0 does not ship an MCP server. The [release notes](https://github.com/btraceio/btrace/blob/v3.0.0/.github/release-notes/v3.0.0.md) point to the separate `btrace-observability` plugin in [`btraceio/agent-plugins`](https://github.com/btraceio/agent-plugins). This article examines the companion MCP source at commit [`50772cb`](https://github.com/btraceio/agent-plugins/commit/50772cbe279caa1f0379e9f09155e3018df915c9), which pins its JBang dependency to `io.btrace:btrace:3.0.0`. BTrace and the host plugin are separate codebases with separate versions.

## The assistant is a client, not a new engine

The plugin uses JBang to launch a local Java process that serves MCP over stdio using JSON-RPC.

It opens no network listener.

The server offers tools to list local JVMs, deploy an oneliner or Java script, read probe output, send events, list detached probes, detach or exit a probe, and stop a detached probe.

The plugin’s [`BTraceClient`](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/main/java/io/btrace/mcp/BTraceClient.java) loads the client side of BTrace’s masked JAR and calls the ordinary client and compiler APIs. The oneliner handler parses the expression, generates and compiles Java source, attaches to the PID, and submits the probe. The probe still runs through BTrace’s agent and verifier. MCP adds a control path. BTrace’s bytecode transformer and probe runtime stay as they are.

Even `list_jvms` crosses the local Attach API boundary. Its handler enumerates attachable JVMs, briefly attaches to each candidate to read the `btrace.port` property, then detaches. It does not load a BTrace agent during the lookup. If the current OS user cannot attach to a candidate or JDK policy blocks attachment, the tool reports that JVM’s agent status as unknown.

“Read-only” here means no instrumentation is deployed. The tool still attaches to the target process.

The BTrace repository demonstrates the workflow with a sample order service. It has a payment method built to run slowly on some calls, and a validation exception that its caller catches. You can ask the assistant to identify the slow method, inspect output from a narrow probe, ask where the exception originates, then request cleanup. The [tutorial](https://github.com/btraceio/btrace/blob/v3.0.0/docs/tutorials/05-mcp-server.md) walks through the scenario, and [`demos/06-ai-assistant`](https://github.com/btraceio/btrace/tree/v3.0.0/demos/06-ai-assistant) records it. The transcript comes from a synthetic app. It does not show autonomous diagnosis in production.

The workflow uses this tool sequence:

```text
list_jvms
  → deploy_oneliner(pid, oneliner)
  → read_probe_output(pid, wait_seconds)
  → exit_probe(pid)
```

`deploy_oneliner` does not suggest an expression. It compiles and submits a probe, then records its running client session. `read_probe_output` drains what that session has printed since the previous read. `exit_probe` sends the exit command and waits briefly for confirmation.

The host and its model decide when to call each tool.

## Instructions are not enforcement

The companion plugin’s skills tell the assistant to prefer exact methods, avoid printing request bodies or credentials, set an observation window, remove probes afterward, and attach only to a JVM the user names rather than one the assistant picks from a list.

These are instructions for the assistant, not server-enforced scope limits.

The MCP tool schemas accept a PID and, for deployment, an oneliner expression or Java source. The server dispatches a `tools/call` to the selected handler. The handler does not consult a separate BTrace authorization service about the proposed class pattern. The tool interface has no `trusted` or `unsafe` input, and the adapter uses BTrace’s ordinary client with its default untrusted setting. BTrace’s verifier remains in force for an ordinarily configured target. If the target agent was started in trusted mode, the probe runs under that configuration. The tool schema cannot override it.

The companion plugin’s README describes the model-facing skills as instructions: prefer a narrow method, avoid sensitive values, set a stop condition, and do not assume trusted mode. The server does not implement the recommendations as an allowlist or a mandatory confirmation step. A broader pattern is still a valid tool input and goes to BTrace for compilation and verification. The verifier constrains what the probe can do. It does not judge whether the target scope is appropriate.

Who controls what:

- The AI host decides whether and how its model may call local MCP tools. The BTrace MCP process has no human approval screen for each deployment.
- The MCP process runs with the operating-system identity and local Attach API access of the host that launched it. The server is meant to run beside the target JVM. It does not attach across a network boundary by itself.
- The BTrace agent applies its probe verifier, extension policy, and any operator-set budgets. Those are target-JVM controls, not MCP privacy filters.
- The model receives whatever output the probe prints through `read_probe_output`. The plugin’s data-safety skill says to avoid sensitive values, but the output buffer does not redact them.

This matters when you install the server somewhere that can attach to several local processes.

## Output is bounded, not sanitized

The plugin keeps unread probe output in a per-session buffer capped at 64 × 1024 Java characters. When output exceeds the cap, [`ProbeOutput`](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/main/java/io/btrace/mcp/ProbeOutput.java) drops the oldest whole lines and reports how many it dropped. `read_probe_output` drains text since the previous read. Its optional wait is capped at 30 seconds, so the call does not wait indefinitely.

The server returns the probe’s printable output as text. It does not check for API keys, cookies, SQL parameters, or customer data before returning it to the MCP host. The plugin’s safety guidance treats arguments, return values, SQL text, and stack traces as potentially sensitive. Start with metadata such as method names, durations, and exception types. Capture values only when you decide it is appropriate.

A read drains the in-memory buffer, which the MCP server keeps only while it tracks the client session.

The buffer is not a durable incident record. If an observation must outlive the conversation, send it to an explicit output destination or an application metric. Do not rely on the model’s transcript.

## Cleanup has edge cases

`exit_probe` sends the exit command and waits up to three seconds for the agent to confirm that the probe exited. If confirmation does not arrive, the tool says the probe may still be running. It does not claim success. You can then use `list_probes` and `stop_detached_probe` to recover a probe that detached or lost its client connection.

If the MCP connection drops or the server crashes, the probe may keep running. The live output stream is gone. The E2E test [`McpLostConnectionE2ETest`](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/e2eTest/java/io/btrace/mcp/McpLostConnectionE2ETest.java) exercises recovery by starting a new server, listing the detached probe, and stopping it.

That recovery path is not a global inventory. `list_probes` combines the session tracked by this MCP server with probes detached from their clients. It omits probes still connected through a BTrace CLI or another MCP server. `list_jvms` reports whether the agent is loaded, but the agent stays loaded for the JVM’s lifetime even after probes stop. The assistant can confirm that it stopped its own probe. An empty list does not tell you whether the JVM still has other instrumentation.

The plugin blocks a second deployment for the same PID while its own `ClientManager` still tracks a probe there. This keeps an MCP session from silently losing control of its first probe. It cannot coordinate ownership with other clients of the same target agent.

## What changes and what does not

The model can help turn a symptom into a probe, call a typed local tool, inspect the evidence, refine the question, and request removal. The evidence still comes from BTrace’s ordinary instrumentation path. A probe still has a target PID, a scope, an execution rate, output, and a lifecycle.

Several questions stay open: Should the host require confirmation for deployments by default? Can policy restrict which PIDs or class patterns a tool may target? Should output be filtered before it reaches the model, rather than merely limited in size? How should ownership and inventory work when several clients share one BTrace agent?

The AI host reasons about the question, the MCP server exposes local operations, and the BTrace agent instruments the JVM.

You have to evaluate trust at all three layers.

## References

- [BTrace MCP integration guide](https://github.com/btraceio/btrace/blob/v3.0.0/docs/MCPServer.md)
- [BTrace tutorial: let an AI assistant debug your JVM](https://github.com/btraceio/btrace/blob/v3.0.0/docs/tutorials/05-mcp-server.md)
- [Companion plugin README](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/README.md)
- [MCP server tool dispatch at the 3.0.0 companion revision](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/main/java/io/btrace/mcp/BTraceMcpServer.java)
- [Oneliner deployment handler](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/main/java/io/btrace/mcp/tools/DeployOnelinerHandler.java)
- [Script deployment handler](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/main/java/io/btrace/mcp/tools/DeployScriptHandler.java)
- [Local JVM discovery handler](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/main/java/io/btrace/mcp/tools/ListJvmsHandler.java)
- [Tool handler tests](https://github.com/btraceio/agent-plugins/blob/50772cbe279caa1f0379e9f09155e3018df915c9/plugins/btrace-observability/mcp/src/test/java/io/btrace/mcp/ToolHandlersTest.java)
