# Day 02 — Fix NullPointerException when InventoryAction is null

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 02 · December 2, 2026 (`2026-12-02T15:54:51Z`) |
| **Repository** | [`PikaMug/Quests`](https://github.com/PikaMug/Quests) |
| **Issue** | [#2429](https://github.com/PikaMug/Quests/issues/2429) |
| **Pull Request** | [#2430](https://github.com/PikaMug/Quests/pull/2430) |
| **Primary Language** | Java |
| **Diff Stats** | `+1 / −1` across 1 file (1 commit) |
| **Current Status** | **Open** (as of December 25, 2026) |

## Problem Statement

`BukkitPlayerListener.onInventoryClickEvent` could throw a `NullPointerException` when `InventoryAction` was `null`.

## My Contribution

Added a minimal, defensive null check to return early when `InventoryAction` is `null` or `InventoryAction.NOTHING`.

## Technical Implementation

- Modified `bukkit/src/main/java/me/pikamug/quests/listeners/BukkitPlayerListener.java` (1 line added, 1 line removed).
- Guarded the event handler against a `null` `InventoryAction` alongside the existing `InventoryAction.NOTHING` early return.

## Testing & Validation Performed

- Maven compile: `BUILD SUCCESS`.
- `git diff --check`: passed.
- Verified that only the single target source file was changed.

## Current PR Status

**Open** — awaiting maintainer review.

## What I Learned

Even a one-line defensive guard in an event listener can eliminate a crash path cleanly while keeping the diff minimal and easy for maintainers to review.

> **Disclosure:** As noted in the original PR description, AI assistance was used to investigate and prepare the fix.

---

[← Day 01](day-01.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 03 →](day-03.md)
