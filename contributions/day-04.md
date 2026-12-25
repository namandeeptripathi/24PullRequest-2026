# Day 04 — fix: align native string pattern matching with CEL

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 04 · December 4, 2026 (`2026-12-04T08:46:01Z`) |
| **Repository** | [`bufbuild/protovalidate-java`](https://github.com/bufbuild/protovalidate-java) |
| **Issue** | [#564](https://github.com/bufbuild/protovalidate-java/issues/564) |
| **Pull Request** | [#566](https://github.com/bufbuild/protovalidate-java/pull/566) |
| **Primary Language** | Java |
| **Diff Stats** | `+24 / −1` across 3 files (1 commit) |
| **Current Status** | **Closed (Not Merged)** on December 4, 2026 (`2026-12-04T21:17:53Z`) |

## Problem Statement

The native `string.pattern` evaluator used full-string regex matching rather than substring matching, diverging from CEL `matches` semantics.

## My Contribution

Updated `StringRulesEvaluator` to perform substring matching aligned with CEL and added a proto test fixture and unit tests covering issue `#564`.

## Technical Implementation

- Modified `src/main/java/build/buf/protovalidate/StringRulesEvaluator.java`.
- Added regression tests in `src/test/java/build/buf/protovalidate/StringRulesEvaluatorTest.java`.
- Added a fixture message in `src/test/resources/proto/validationtest/validationtest.proto`.

## Testing & Validation Performed

- `StringRulesEvaluatorTest`: **81 tests passed**.
- Full Gradle test suite: **249 tests passed**.
- `spotlessCheck`: passed.
- Javadoc: passed.
- **Limitation noted:** License-header tasks were excluded locally because Go was unavailable in the environment.

## Current PR Status

**Closed (Not Merged)** on December 4, 2026 (`2026-12-04T21:17:53Z`). The maintainer (`pkwarren`) closed `#566` in favor of `#567`, which additionally handled `bytes.pattern` and moved tests upstream into the conformance suite. A CLA check was also pending at the time of submission.

## What I Learned

Checking sibling rules (like `bytes.pattern` alongside `string.pattern`) and upstream conformance suites early helps align a patch with the repository's broader architecture.

---

[← Day 03](day-03.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 05 →](day-05.md)
