# Day 13 — test: cover time-based greeting boundaries

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 13 · December 13, 2026 (`2026-12-13T17:54:33Z`) |
| **Repository** | [`ShashankS1011/Annapurna`](https://github.com/ShashankS1011/Annapurna) |
| **Issue** | [#62](https://github.com/ShashankS1011/Annapurna/issues/62) |
| **Pull Request** | [#75](https://github.com/ShashankS1011/Annapurna/pull/75) |
| **Primary Language** | Java |
| **Diff Stats** | `+36 / −0` across 2 files (1 commit) |
| **Current Status** | **Merged** on December 13, 2026 (`2026-12-13T18:35:23Z`) |

## Problem Statement

`GreetingUtils` selected greetings using the current wall-clock time directly, making the morning, afternoon, evening, and late-night boundary transitions difficult to test deterministically.

## My Contribution

Extracted a pure hour-accepting overload while preserving the existing no-argument API, and added deterministic unit tests for every greeting range and transition boundary.

## Technical Implementation

- Modified `app/src/main/java/com/example/annapurna/GreetingUtils.java` to expose an overload accepting an explicit hour parameter while preserving the existing no-argument method and user-facing messages.
- Added unit tests in `app/src/test/java/com/example/annapurna/GreetingUtilsTest.java` covering morning, afternoon, evening, late-night ranges, and transition boundaries.

## Testing & Validation Performed

- Standalone JUnit verification: **6 tests passed**.
- **Limitation noted:** `./gradlew testDebugUnitTest` could not be executed locally because the Android SDK was not installed or configured in the environment.

## Current PR Status

**Merged** on December 13, 2026 (`2026-12-13T18:35:23Z`), closing issue [`#62`](https://github.com/ShashankS1011/Annapurna/issues/62).

## What I Learned

Introducing a small, backwards-compatible overload that accepts time explicitly is one of the cleanest ways to turn clock-dependent logic into deterministic unit tests.

---

[← Day 12](day-12.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 14 →](day-14.md)
