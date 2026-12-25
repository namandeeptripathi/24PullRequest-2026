# Day 17 — docs: add Gradle Kotlin DSL dependency snippets

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 17 · December 16, 2026 (`2026-12-16T05:43:16Z`) |
| **Repository** | [`ChoMinGi/langfuse-otel-java`](https://github.com/ChoMinGi/langfuse-otel-java) |
| **Issue** | [#49](https://github.com/ChoMinGi/langfuse-otel-java/issues/49) |
| **Pull Request** | [#63](https://github.com/ChoMinGi/langfuse-otel-java/pull/63) |
| **Primary Language** | Java (documentation-only change) |
| **Diff Stats** | `+20 / −0` across 1 file (2 commits) |
| **Current Status** | **Merged** on December 16, 2026 (`2026-12-16T07:48:42Z`) |

## Problem Statement

The `README.md` setup instructions only provided Maven dependency snippets, leaving Gradle Kotlin DSL users without copy-pasteable setup examples.

## My Contribution

Added Gradle Kotlin DSL dependency snippets matching the published `0.2.3` Maven coordinates for both the Spring Boot starter and the standalone core library.

## Technical Implementation

- Updated `README.md` (`+20 / −0`) with:
  - Gradle Kotlin DSL snippet for the Spring Boot starter (including `mavenCentral()` once).
  - Gradle Kotlin DSL snippet for the standalone core library.
  - Preserved the existing note about adding a Spring AI or LangChain4j provider dependency.

## Testing & Validation Performed

- Reviewed both Gradle snippets against their corresponding Maven examples.
- Confirmed `mavenCentral()` appeared only once.
- Checked Markdown code fences, formatting, and `git diff --check`.
- No Gradle build was run because this was a documentation-only change.

## Current PR Status

**Merged** on December 16, 2026 (`2026-12-16T07:48:42Z`), closing issue [`#49`](https://github.com/ChoMinGi/langfuse-otel-java/issues/49).

## What I Learned

Matching version coordinates and surrounding notes carefully when translating Maven snippets to Gradle Kotlin DSL prevents copy-paste friction for downstream adopters.

---

[← Day 16](day-16.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 18 →](day-18.md)
