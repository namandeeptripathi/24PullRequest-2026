# Day 06 — fix(browser): report unread elements in capped snapshots

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 06 · December 5, 2026 (`2026-12-05T15:42:09Z`) |
| **Repository** | [`reticlehq/reticle`](https://github.com/reticlehq/reticle) |
| **Issue** | [#2648](https://github.com/reticlehq/reticle/issues/2648) |
| **Pull Request** | [#2664](https://github.com/reticlehq/reticle/pull/2664) |
| **Primary Language** | TypeScript |
| **Diff Stats** | `+422 / −26` across 7 files (2 commits) |
| **Current Status** | **Open** (as of December 25, 2026) |

## Problem Statement

When browser page snapshots were capped via `look { limit }`, the visible DOM tree was bounded, yet the snapshot could still emit up to 50 unread branch references without reporting the total count of unread DOM elements.

## My Contribution

Capped unread branch references at 5, introduced an `unreadElements` total count, preserved `unreadOverflow`, handled ignored/shadow/same-origin iframe DOM traversal properly, and added browser and server test coverage.

## Technical Implementation

- Updated browser DOM snapshot and ignore logic in:
  - `adapters/realm/browser/src/dom/snapshot.ts`
  - `adapters/realm/browser/src/dom/dom-ignore.ts`
- Updated server snapshot tool output in `server/src/surface/tools/snapshot-tool.ts`.
- Added/updated tests across:
  - `adapters/realm/browser/src/dom/dom-ignore.test.ts`
  - `adapters/realm/browser/src/dom/snapshot.unread.test.ts`
  - `server/src/surface/tools/snapshot-limit.test.ts`
- Added changeset note `.changes/2648-snapshot-unread-elements.md`.

## Testing & Validation Performed

- `pnpm verify`: passed.
- Focused browser snapshot and ignore tests: passed.
- Focused server snapshot tests: passed.
- `pnpm test:e2e`: **66/66 specs passed**; soak gate passed.
- `git diff --check`: passed.

## Current PR Status

**Open** — awaiting maintainer review.

## What I Learned

Designing bounded outputs for AI agent tooling requires thinking about both token/payload limits (5 vs. 50 unread refs) and visibility signals (`unreadElements` + `unreadOverflow`) so callers know what was omitted.

---

[← Day 05](day-05.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 07 →](day-07.md)
