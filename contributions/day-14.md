# Day 14 — Skip value probes for lazy Free.foldMap targets

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 14 · December 13, 2026 (`2026-12-13T19:25:36Z`) |
| **Repository** | [`higher-kinded-j/higher-kinded-j`](https://github.com/higher-kinded-j/higher-kinded-j) |
| **Issue** | [#1745](https://github.com/higher-kinded-j/higher-kinded-j/issues/1745) |
| **Pull Request** | [#1896](https://github.com/higher-kinded-j/higher-kinded-j/pull/1896) |
| **Primary Language** | Java |
| **Diff Stats** | `+58 / −4` across 3 files (1 commit) |
| **Current Status** | **Merged** on December 13, 2026 (`2026-12-13T23:24:43Z`) |

## Problem Statement

When `Free.foldMap` interpreted a program into a lazy (non-strict) monad such as `IO`, the interpreter still called `map` on each instruction to probe its value. Because execution is deferred, the probe could not inspect the value and its result was discarded.

## My Contribution

Computed target monad strictness once per `foldMap` call and skipped value probes for non-strict monads, preserving existing probing behavior for strict monads.

## Technical Implementation

- Updated `hkj-core/src/main/java/org/higherkindedj/hkt/free/FreeInterpreter.java` to compute strictness once in `foldMap`, store it in the private `Target` record, and skip probes for lazy targets.
- Added a `CountingMaps` helper and a 1,000-step `Free`-into-`IO` regression test in `hkj-core/src/test/java/org/higherkindedj/hkt/free/FreeInterpreterTest.java`.
- Documented the behavior and runtime impact in `hkj-book/src/release-history/unreleased.md`.
- No public API or dependency changes.

## Testing & Validation Performed

- `./gradlew :hkj-core:test --tests '*hkt.free.*'`: **179 tests passed**.
- `./gradlew :hkj-core:check :hkj-examples:test`: passed.
- `./gradlew :hkj-examples:test :hkj-examples:bookVerify`: passed.
- `hkj-book/check.sh`, British spelling check, and `git diff --check`: passed.
- JaCoCo coverage on `FreeInterpreter.java`: **100%** across instructions, branches, lines, complexity, methods, and classes.
- Verified regression test failed (map-call count `2` instead of `1`) with the fix stashed, and passed (`32/32` in `FreeInterpreterTest`) when restored.
- **Unrelated baseline failures noted:** Two pre-existing `:hkj-benchmarks:allocationCheck` mismatches and two `:hkj-processor:test` failures were reproduced on the untouched base commit.

## Current PR Status

**Merged** on December 13, 2026 (`2026-12-13T23:24:43Z`), closing issue [`#1745`](https://github.com/higher-kinded-j/higher-kinded-j/issues/1745).

## What I Learned

Checking strictness once at the interpreter entry point avoids wasted per-step `map` allocations on lazy monads, and proving a regression test fails before the fix provides strong confidence.

---

[← Day 13](day-13.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 15 →](day-15.md)
