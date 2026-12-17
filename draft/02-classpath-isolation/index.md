---
title: "One JAR, Not One Class Loader"
date: "2026-11-23"
description: "BTrace 3.0 packages the agent, client, and compiler together while keeping most implementation classes out of the target application's loader."
authors:
  - "jaroslav-bachorik"
image: ""
categories:
  - "Java Core"
  - "Developer Tools"
  - "Observability"
related_posts: []
---

<!-- EDITORIAL TODO — No image has been created. Concept: one compact archive opening into a small public API layer and two separated internal loading paths. Image-generation brief: 16:9 editorial technical illustration, a single JAR silhouette with a few visible API class cards above two isolated masked-class sections labelled only by color, no text, logo, JVM mascot, or fake code; clear separation without implying that one class loader owns everything. -->

## The easy way to make one JAR is the wrong way

A Java agent needs helper classes inside the target JVM. The easy way to package one is to bundle the agent and all its dependencies in a JAR and add it to the bootstrap class-loader search path. That also hands the agent’s client, compiler, bytecode library, logging stack, and implementation classes to the bootstrap loader.

Now the application can see those dependencies too. Say the application needs a different version of ASM. The agent’s copy and the application’s copy can collide. Class identity is a pair: the binary name and the defining class loader. Two copies with the same name in the same loader are not isolated just because they came from different dependencies.

BTrace 3.0 ships one distribution JAR. It defines its classes through several class loaders.

## One file, several loaders

The [masked-JAR design](https://github.com/btraceio/btrace/blob/v3.0.0/docs/architecture/MaskedJarArchitecture.md) splits the archive in two: ordinary `.class` entries at the root and `.classdata` entries under `META-INF/btrace/`. The `.classdata` entries are still class-file bytes. The JVM’s ordinary class lookup simply does not treat those resource names as classes. BTrace’s own `MaskedClassLoader` opens the JAR, reads a matching `.classdata` entry, and passes the bytes to `defineClass`.

A sketch of the archive layout:

```text
btrace.jar
├── io/btrace/boot/Loader.class                ordinary root entry
├── io/btrace/core/annotations/BTrace.class    bootstrap-visible API
├── META-INF/btrace/agent/...classdata         agent implementation
├── META-INF/btrace/client/...classdata        client and compiler
└── META-INF/btrace/shared/...classdata        implementation used by both
```

The distribution’s [`Loader`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-boot/src/main/java/io/btrace/boot/Loader.java) is the entry point in three cases: `premain` for `-javaagent`, `agentmain` for dynamic attachment, and `main` for `java -jar`. It makes the JAR available to the bootstrap loader for BTrace API classes, then creates the loader for the requested section. The agent section loader has the bootstrap loader as its parent. The client section loader delegates through the loader that loaded `Loader`.

[`MaskedClassLoader`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-boot/src/main/java/io/btrace/boot/MaskedClassLoader.java) does not override `loadClass`, so normal parent-first delegation stays in place. When the parent cannot provide a class, `findClass` tries the requested section, then the `shared` section.

“Shared” describes where the bytes are stored. It is not one class-loader instance shared by agent and client: if both loaders define the class, each gets its own `Class` identity.

Probe bytecode and the transformed application need to resolve the same bootstrap-visible BTrace API types the agent uses. The compiler and command-line client do not need to become bootstrap classes. So BTrace keeps the small set of classes used by instrumented application code at the root and hides the rest behind section-specific lookup.

Suppose the bootstrap loader defines `io.btrace.core.BTraceRuntimeAccess` and a child loader defines a class with the same binary name. The JVM treats them as different types. The child’s copy is no substitute for the one that bootstrap-defined probe helpers reference. That is why the build places the API at the root and excludes masked duplicates. The agent loader’s `null` parent is deliberate: it asks bootstrap for those root classes first, instead of accidentally picking up a copy from the system or application class path.

The command-line client has the ordinary system loader available. It loads the hidden compiler and client implementation through the `client` section.

Code that crosses a loader boundary must use types intentionally visible to both sides.

## What the packaging tests protect

Run `jar tf` and you see the API class at the root and the implementation entries under the masked sections:

```bash
jar tf /path/to/btrace/libs/btrace.jar \
  | grep -E '(^io/btrace/core/annotations/BTrace.class$|^META-INF/btrace/(agent|client|shared)/)'
```

[`BootstrapClosureTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-dist/src/test/java/io/btrace/dist/BootstrapClosureTest.java) compares root classes against an explicit allowlist and checks that the types they reference are available to the bootstrap loader. It also accounts for JDK packages that are not bootstrap-defined on modular JDKs. A root class that links to a hidden agent class would fail the moment the JVM resolves that reference.

[`MaskedSectionOverlapTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-dist/src/test/java/io/btrace/dist/MaskedSectionOverlapTest.java) checks the other side of the layout. A root class must not also ship as masked data, and a shared class must not be duplicated in a section. `MaskedClassLoader.findClass` checks the section-specific entry first and falls back to `shared`. A same-name section entry therefore shadows the shared copy, and the shared entry just sits there unused. The agent and client sections may both contain a class. Those are separate loaders, and sometimes they need independent copies.

[`MaskedClassLoaderTest`](https://github.com/btraceio/btrace/blob/v3.0.0/btrace-boot/src/test/java/io/btrace/boot/MaskedClassLoaderTest.java) verifies that BTrace’s loader can load a `.classdata`-only class that its parent cannot.

Together, the tests check what the archive contains and which classes its loaders can resolve.

## Keep the application loader out

The older BTrace distribution had separate `btrace-agent.jar`, `btrace-boot.jar`, and `btrace-client.jar` artifacts. The 3.0 migration guide says that layout is gone. One `btrace.jar` is the published tool entry point. The architecture document notes a practical drawback of the old split: it relied on those JARs being colocated, and not every distribution route kept them together.

A single archive simplifies how you get the tool. BTrace still has to decide which code the bootstrap loader may see, which belongs only to the agent, and which belongs to the client. The `io.btrace` package namespace and the masked sections work together. Package naming reduces accidental name collisions. Loader boundaries keep the agent’s implementation dependencies from becoming application dependencies.

For any agent or instrumentation library, packaging and class loading are separate design choices. Shading can relocate a dependency. It does not, by itself, say which loader should define it. Separate JARs do not guarantee isolation either, if every one of them is appended to the same loader.

## The compromise: a carefully audited root

The BTrace API, the entry point, and selected runtime helpers are visible from the bootstrap search path on purpose. Transformed code needs that to resolve the helper types it calls.

The bootstrap surface is smaller, not empty.

A bootstrap-visible class cannot safely depend on an implementation class that exists only in a masked section. The root closure test catches that dependency. Tool-only classes, such as the extension annotation processor, need special treatment: a build tool can load them from the root, but the target JVM must not link them. The architecture document and the allowlist record that exception.

A new class has to be assigned to the right section. Duplicates can waste space or be hidden by parent-first resolution. Class and resource lookup follow different rules. For resources, `MaskedClassLoader` checks the section, then the JAR root, and skips the shared section. Any feature that crosses from probe bytecode into BTrace runtime code must keep the bootstrap-visible API boundary intact.

The Java Instrumentation documentation warns that classes added to the bootstrap search path should be limited to classes meant for that loader. Accidental linkage to types outside its visibility can produce linkage errors that are hard to debug. BTrace’s root-closure test turns that warning into a failing test whenever a new bootstrap class references an implementation class the runtime cannot see.

Class-loading isolation is not a security sandbox between trusted and untrusted code. The boundary here is class identity. The agent’s implementation libraries stay apart from application libraries, and the JVM can still resolve the small runtime API that transformed code needs.

BTrace ships one JAR. The layout makes the API visible to the bootstrap loader and leaves masked implementation classes to the agent and client loaders.

## References

- [BTrace 3.0.0 migration guide](https://github.com/btraceio/btrace/blob/v3.0.0/docs/Migration-2.x-to-3.0.md)
- [Masked JAR architecture](https://github.com/btraceio/btrace/blob/v3.0.0/docs/architecture/MaskedJarArchitecture.md)
- [Java Instrumentation API: `appendToBootstrapClassLoaderSearch`](https://docs.oracle.com/en/java/javase/24/docs/api/java.instrument/java/lang/instrument/Instrumentation.html#appendToBootstrapClassLoaderSearch(java.util.jar.JarFile))
