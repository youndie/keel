---
id: B-23
title: "Pin what the first kaputt run left alive on the lines of the busy-port fixes"
status: open
priority: P3
size: S
stage: m1-ships-twice
---

# B-23 — What the first kaputt run left alive on the lines of the busy-port fixes

`server` now applies sborka's mutation convention: kaputt, with its version pinned by sborka
(youndie/kaputt#5). Nothing is instrumented until `mutationTest` is named. A clone of keel inherits
the wiring.

The first run replayed `fcace0b`, `e6a12eb` and `909866d` on the JVM target:

```bash
./gradlew --no-configuration-cache :server:mutationTest -Pmutation.since=fcace0b~1 -Pmutation.targets=jvm
```

Result: 13 mutants, 4 killed, 9 survived, 9 never executed, 12 s.

`installShutdownRefusal` and the `ItemStore` SQL were killed. All three mutants on `e6a12eb`'s lines
survived.

## The hole: the assembled server is never started by a test

Every survivor is a line that only runs when `keelMain` builds the real server:
- `reuseAddress = REUSE_ADDRESS` in the engine, and the same flag passed to the port check in
  `KeelMain.kt`. The fix of keel#49 can be dropped on either side, and so can the agreement between
  the two sides that the comment asks for.
- `module = { keelModule(...) }`: the server can lose its routes.
- The schema bootstrap `runBlocking { itemsSchema().forEach { ... } }`.
- The drain grace, `deadlines.drain + 5.seconds`, and the `drain(...)` call itself.

The tests mount `keelModule` on a test application and talk to it. Nothing starts the server
`keelMain` builds.

- AC: one test starts the wired server on a free port, answers a request, drains, and the nine
  mutants die. Alternatively, the item records why the oracle run in CI is the gate for this path
  and the mutants are equivalent from the unit suite's point of view.
- Anchors: `server/src/commonMain/kotlin/io/github/youndie/keel/Wiring.kt`,
  `server/src/commonMain/kotlin/io/github/youndie/keel/KeelMain.kt`.
