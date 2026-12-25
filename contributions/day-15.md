# Day 15 — Report discarded FreeApPath computations

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 15 · December 14, 2026 (`2026-12-14T05:54:41Z`) |
| **Repository** | [`higher-kinded-j/higher-kinded-j`](https://github.com/higher-kinded-j/higher-kinded-j) |
| **Issue** | [#1856](https://github.com/higher-kinded-j/higher-kinded-j/issues/1856) |
| **Pull Request** | [#1898](https://github.com/higher-kinded-j/higher-kinded-j/pull/1898) |
| **Primary Language** | Java |
| **Diff Stats** | `+59 / −11` across 6 files (2 commits) |
| **Current Status** | **Merged** on December 14, 2026 (`2026-12-14T10:10:50Z`) |

## Problem Statement

An unused `FreeApPath` chain was not flagged by the `discarded-effect` compile-time checker because `FreeApPath` did not implement the sealed `Deferred` capability interface.

## My Contribution

Made `FreeApPath` implement `Deferred`, added it to the sealed permits list, added regression and no-false-positive tests, and updated the book documentation.

## Technical Implementation

- Updated `hkj-core/src/main/java/org/higherkindedj/hkt/effect/FreeApPath.java` to implement `Deferred`.
- Added `FreeApPath` to the sealed `permits` clause in `hkj-core/src/main/java/org/higherkindedj/hkt/effect/capability/Deferred.java`.
- Added a regression test (unused `FreeApPath` chain flagged) and a no-false-positive test (interpreted `FreeApPath` accepted) in `hkj-checker/src/test/java/org/higherkindedj/checker/DiscardedEffectCheckerTest.java`.
- Updated `hkj-book/src/effect/capabilities.md`, `hkj-book/src/tooling/compile_checks.md`, and `hkj-book/src/release-history/unreleased.md`.

## Testing & Validation Performed

- `./gradlew :hkj-checker:check :hkj-core:check :hkj-examples:test :hkj-examples:bookVerify`: passed.
- `hkj-book/check.sh`, British spelling check, and `git diff --check`: passed.
- Verified the new regression test failed against the original production code and passed with the `Deferred` change restored.

## Current PR Status

**Merged** on December 14, 2026 (`2026-12-14T10:10:50Z`), closing issue [`#1856`](https://github.com/higher-kinded-j/higher-kinded-j/issues/1856).

## What I Learned

Encoding semantic properties like deferred execution in sealed capability interfaces lets static checkers cover new types consistently with minimal special-case code.

---

[← Day 14](day-14.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 16 →](day-16.md)
