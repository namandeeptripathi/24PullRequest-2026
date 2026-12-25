# Day 08 — Make compound costs informational and verify atomic payment

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 08 · December 8, 2026 (`2026-12-08T05:04:30Z`) |
| **Repository** | [`Son9502/optcg`](https://github.com/Son9502/optcg) |
| **Issue** | [#32](https://github.com/Son9502/optcg/issues/32) |
| **Pull Request** | [#39](https://github.com/Son9502/optcg/pull/39) |
| **Primary Language** | Java |
| **Diff Stats** | `+859 / −84` across 8 files (3 commits) |
| **Current Status** | **Merged** on December 11, 2026 (`2026-12-11T07:47:42Z`) |

## Problem Statement

After the maintainer clarified that `CardCompiler.parseCostNodes()` already split compound-cost clauses correctly, `CardCompatibilityReport` still treated `COMPOUND_COST` flags as failures rather than informational markers, and atomic payment behavior lacked dedicated engine tests.

## My Contribution

Reclassified `COMPOUND_COST` as informational in the compatibility report (while keeping genuine failure flags failing) and added engine, parser, and compiler tests verifying atomic payment of compound-cost pairs.

## Technical Implementation

- Kept `COMPOUND_COST` rows in `src/main/java/tools/CardCompatibilityReport.java` as informational so they do not inflate failure totals.
- Added atomic payment tests in `src/test/java/engine/core/AbilityManagerTest.java` covering four pairs:
  - `DON_REST + TRASH_SELF`
  - `TRASH + REST_SELF`
  - `TRASH_SELF + LIFE_TO_HAND`
  - `REST_SELF + LIFE_TO_TRASH`
- Verified both successful payment and zero partial spend on failed payment.
- Added synthetic compound-cost splitting tests in `src/test/java/tools/ParserTest.java`, `src/test/java/tools/CardCompilerTest.java`, and `src/test/java/tools/CardCompatibilityReportTest.java`.
- Updated `CONTRIBUTING.md` and supporting files (`src/main/java/engine/cards/abilities/Cost.java`, `src/main/java/engine/core/GameState.java`). No runtime payment logic or production cost-parsing/compiler logic was changed.

## Testing & Validation Performed

- `mvn test`: **393 tests, 0 failures, 0 errors, 0 skipped**.
- `git diff --check`: passed.
- Offline compatibility report: **2,967 cards analyzed** — **642 with genuine issues**, **2,325 passing**, **6 informational `COMPOUND_COST` flags**.
- Confirmed the 4 compound-only cards moved out of failure totals while `EB05-017` and `OP11-022` stayed flagged for their separate issues.

## Current PR Status

**Merged** on December 11, 2026 (`2026-12-11T07:47:42Z`), addressing issue [`#32`](https://github.com/Son9502/optcg/issues/32).

## What I Learned

Clarifying assumptions with maintainers before modifying production code avoids unnecessary rewrites and keeps PRs focused on proving invariants with targeted tests and accurate reporting.

---

[← Day 07](day-07.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 09 →](day-09.md)
