# Day 23 — Fix PathSource generation for inaccessible source types (#956)

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 23 · December 23, 2026 (`2026-12-23T15:32:56Z`) |
| **Repository** | [`higher-kinded-j/higher-kinded-j`](https://github.com/higher-kinded-j/higher-kinded-j) |
| **Issue** | [#956](https://github.com/higher-kinded-j/higher-kinded-j/issues/956) |
| **Pull Request** | [#2049](https://github.com/higher-kinded-j/higher-kinded-j/pull/2049) |
| **Primary Language** | Java |
| **Diff Stats** | `+46 / −3` across 3 files (1 commit) |
| **Current Status** | **Merged** on December 23, 2026 (`2026-12-23T20:58:54Z`) |

## Problem Statement

When a package-private type was annotated with `@PathSource` and its generated Path class was placed in a different package using `targetPackage`, the generated Javadoc used `{@link Box}`, causing JavaPoet to emit an import for an inaccessible type and failing compilation.

## My Contribution

Checked type reachability from the generated Path's package before emitting Javadoc references, using `{@link ...}` when reachable and `{@code ...}` otherwise, and added an integration regression test.

## Technical Implementation

- Updated `hkj-processor/src/main/java/org/higherkindedj/optics/processing/effect/PathSourceProcessor.java` to call `ProcessorUtils.reachableFrom(...)`:
  - Emits `{@link ...}` when the source type is accessible from the target package.
  - Emits `{@code ...}` otherwise, preventing an invalid import.
- Added a regression test covering a package-private source type with a different `targetPackage` in `hkj-processor/src/test/java/org/higherkindedj/optics/processing/effect/PathSourceProcessorIntegrationTest.java`.
- Added an entry to `hkj-book/src/release-history/unreleased.md`.

## Testing & Validation Performed

- Regression test reproduced the original compilation failure before the fix.
- `./gradlew spotlessApply`: passed.
- `./gradlew :hkj-processor:test --tests '*PathSource*'`: passed.
- `./gradlew :hkj-processor:check`: passed.
- `git diff --check`: passed.
- **Limitation noted:** `node .github/scripts/book-readability-check.cjs --strict` and `node .github/scripts/british-spelling-check.cjs` could not run locally due to a missing Homebrew `libsimdjson.33.dylib` library.

## Current PR Status

**Merged** on December 23, 2026 (`2026-12-23T20:58:54Z`), fixing issue [`#956`](https://github.com/higher-kinded-j/higher-kinded-j/issues/956).

## What I Learned

In Java annotation processors built with JavaPoet, Javadoc `{@link}` references have real compile-time import side effects; checking package visibility prevents broken generated code.

---

[← Day 22](day-22.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 24 →](day-24.md)
