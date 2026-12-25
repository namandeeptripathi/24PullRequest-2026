# Day 20 — Improve Free.foldMap performance for strict monads

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 20 · December 19, 2026 (`2026-12-19T20:47:34Z`) |
| **Repository** | [`higher-kinded-j/higher-kinded-j`](https://github.com/higher-kinded-j/higher-kinded-j) |
| **Issue** | [#1746](https://github.com/higher-kinded-j/higher-kinded-j/issues/1746) |
| **Pull Request** | [#1978](https://github.com/higher-kinded-j/higher-kinded-j/pull/1978) |
| **Primary Language** | Java |
| **Diff Stats** | `+1,496 / −10` across 7 files (3 commits) |
| **Current Status** | **Merged** on December 20, 2026 (`2026-12-20T12:27:34Z`) |

## Problem Statement

`Free.foldMap` used `probe(...)` to inspect monadic step results even for common strict built-in monads, repeatedly constructing and discarding intermediate mapped values and adding allocation overhead.

## My Contribution

Introduced a package-private `StepInspectors` exact-class dispatch table for 11 built-in strict monads, simplified `WithMore`, retained the fallback path for unsupported/custom types, and added JMH benchmarks and tests with 100% JaCoCo coverage.

## Technical Implementation

- Added `hkj-core/src/main/java/org/higherkindedj/hkt/free/StepInspectors.java` using exact runtime-class matching (avoiding unintended optimization of subclasses) for:
  - `Id`, `Either`, `Maybe`, `Optional`, `Try`, `Validated`, `List`, `NonEmptyList`, `EitherOrBoth`, `Writer`, and `CompletableFuture`.
- Updated `hkj-core/src/main/java/org/higherkindedj/hkt/free/FreeInterpreter.java`:
  - Dispatches supported built-in monads through `StepInspectors` while retaining `probe(...)` fallback for unsupported monads, transformers, lazy monads, and user subclasses.
  - Removed the redundant context field from `WithMore`, reusing context via `withContext(context, looked, monad)`.
- Added `FreeStepInspectionBenchmark.java`, updated `hkj-benchmarks/allocation-baseline.txt`, added `StepInspectorsTest.java`, updated `FreeInterpreterTest.java`, and documented release notes in `hkj-book/src/release-history/unreleased.md`.
- No public API changes.

## Testing & Validation Performed

- **Maintainer MEGA benchmark (`chainDepth=50`):**
  - **Id:** `29.8–31.3 → 17.0–18.0 ns/step`; allocations reduced by **54.3%**.
  - **Either:** `30.1–30.2 → 18.1 ns/step`; allocations reduced by **49.8%**.
  - **List:** `36.2–36.9 → 18.5–19.6 ns/step`; allocations reduced by **57.9%**.
  - **Writer:** `27.8–28.0 → 26.0–26.2 ns/step`; allocations reduced by **37.4%**.
- `hkj-core`: **15,476 tests passed**.
- `hkj-examples`: **2,063 tests passed, 5 skipped**.
- `FreeInterpreterTest`: **44 tests passed**; `StepInspectorsTest`: **4 tests passed**.
- JaCoCo coverage on `FreeInterpreter` and `StepInspectors`: **100%** instructions, branches, and lines.
- `bookVerify`, Javadoc, Spotless checks, and British spelling check: passed.

## Current PR Status

**Merged** on December 20, 2026 (`2026-12-20T12:27:34Z`), closing issue [`#1746`](https://github.com/higher-kinded-j/higher-kinded-j/issues/1746).

## What I Learned

Exact runtime-class dispatch lets a library optimize hot paths safely without breaking subclass semantics, and JMH allocation metrics make performance trade-offs concrete and reviewable.

---

[← Day 19](day-19.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 21 →](day-21.md)
