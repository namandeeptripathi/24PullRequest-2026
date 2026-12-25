# Day 22 — Reject unsupported AUTOXGB_STORAGE_TYPE values

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 22 · December 22, 2026 (`2026-12-22T14:46:34Z`) |
| **Repository** | [`esploro-group/autoxgb`](https://github.com/esploro-group/autoxgb) |
| **Issue** | [#457](https://github.com/esploro-group/autoxgb/issues/457) |
| **Pull Request** | [#482](https://github.com/esploro-group/autoxgb/pull/482) |
| **Primary Language** | Python |
| **Diff Stats** | `+54 / −3` across 3 files (1 commit) |
| **Current Status** | **Merged** on December 22, 2026 (`2026-12-22T14:51:05Z`) |

## Problem Statement

When `AUTOXGB_STORAGE_TYPE` contained a typo or unsupported value, the storage factory silently fell back to local storage instead of failing loudly with an actionable error.

## My Contribution

Normalized the environment variable input, raised a descriptive `ValueError` for unsupported values while preserving default local storage when unset, added regression tests, and updated the changelog.

## Technical Implementation

- Updated `src/autoxgb/storage/factory.py` to:
  - Trim surrounding whitespace and compare case-insensitively.
  - Raise a descriptive `ValueError` for unsupported storage types.
  - Preserve default local storage when `AUTOXGB_STORAGE_TYPE` is unset.
- Added regression tests in `tests/unit/test_storage_factory.py` covering default, mixed-case, whitespace-padded, and unsupported values.
- Updated `CHANGELOG.md` under *Unreleased → Fixed*.

## Testing & Validation Performed

- `uv run pytest -q`: **731 passed, 1 skipped**.
- `uv run black --check .`: passed.
- `uv run ruff check src tests examples scripts`: passed.
- `uv run mypy src`: passed.
- `git diff --check`: passed.

## Current PR Status

**Merged** on December 22, 2026 (`2026-12-22T14:51:05Z`), fixing issue [`#457`](https://github.com/esploro-group/autoxgb/issues/457).

## What I Learned

Fail-fast validation on configuration environment variables prevents silent misconfigurations that are notoriously hard to debug in ML pipelines.

> **Disclosure:** As noted in the original PR description, AI coding assistance was used during implementation and testing.

---

[← Day 21](day-21.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 23 →](day-23.md)
