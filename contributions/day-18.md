# Day 18 — fix(checker): detect discarded effects in void callbacks (#1687)

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 18 · December 16, 2026 (`2026-12-16T15:34:45Z`) |
| **Repository** | [`higher-kinded-j/higher-kinded-j`](https://github.com/higher-kinded-j/higher-kinded-j) |
| **Issue** | [#1687](https://github.com/higher-kinded-j/higher-kinded-j/issues/1687) |
| **Pull Request** | [#1931](https://github.com/higher-kinded-j/higher-kinded-j/pull/1931) |
| **Primary Language** | Java |
| **Diff Stats** | `+1,034 / −52` across 9 files (5 commits) |
| **Current Status** | **Merged** on December 16, 2026 (`2026-12-16T21:47:17Z`) |

## Problem Statement

The `discarded-effect` static checker previously caught discarded deferred effects mainly in standalone statements, missing deferred `VTask` effects constructed inside void-returning lambda expressions or method references.

## My Contribution

Extended the checker to detect discarded `VTask` effects in void callbacks, prevented generic-invocation false positives, improved callback and anonymous-class diagnostics, and documented known limitations.

## Technical Implementation

- Extended `CheckVisitor.java`, `HkjCheckScanner.java`, `DiscardedEffectChecker.java`, and `DiagnosticMessages.java` in `hkj-checker`:
  - Detected expression-bodied lambdas and method references passed to eligible void-returning functional interfaces (including inherited SAM methods such as interfaces extending `Consumer`).
  - Checked that the target SAM method declares no thrown types before reporting.
  - Preserved `@SuppressWarnings` and generated-code exclusions.
  - Avoided reporting generic function invocations whose return type is a type parameter declared by the enclosing class/interface (covering `Function.apply`, `BiFunction.apply`, and `UnaryOperator`).
  - Added a callback-specific diagnostic and improved anonymous `VTask` naming.
- Added extensive tests in `DiagnosticMessagesTest.java` and `DiscardedEffectCheckerTest.java`.
- Updated `hkj-book/src/effect/capabilities.md`, `hkj-book/src/tooling/compile_checks.md`, and `hkj-book/src/release-history/unreleased.md`.

## Testing & Validation Performed

- `:hkj-checker:test`: **458 tests passed**.
- `:hkj-checker:javadoc`, `:hkj-checker:spotlessCheck`, `:hkj-examples:bookVerify`: passed.
- Full repository compilation: passed (**94 tasks**).
- British spelling check and `git diff --check`: passed.

## Current PR Status

**Merged** on December 16, 2026 (`2026-12-16T21:47:17Z`), resolving issue [`#1687`](https://github.com/higher-kinded-j/higher-kinded-j/issues/1687).

## What I Learned

Static-analysis rules need careful attention to Java type-system edge cases — especially inherited SAM methods, `throws` clauses, generic return types, and `Runnable` assertion helpers — to stay useful without noisy false positives.

---

[← Day 17](day-17.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 19 →](day-19.md)
