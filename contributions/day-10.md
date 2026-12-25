# Day 10 — fix: validate live CLI kwargs as JSON objects

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 10 · December 10, 2026 (`2026-12-10T06:07:21Z`) |
| **Repository** | [`selimfirat/pysad`](https://github.com/selimfirat/pysad) |
| **Issue** | No linked issue |
| **Pull Request** | [#1404](https://github.com/selimfirat/pysad/pull/1404) |
| **Primary Language** | Python |
| **Diff Stats** | `+199 / −11` across 4 files (2 commits) |
| **Current Status** | **Merged** on December 10, 2026 (`2026-12-10T19:01:49Z`) |

## Problem Statement

The `pysad-live` CLI options `--detector-kwargs` and `--calibrator-kwargs` needed strict JSON object parsing and validation to ensure consistent handling in both CLI and web modes.

## My Contribution

Implemented JSON parsing and validation for both options and updated component initialization and web-mode handling to use the validated dictionaries, with unit tests covering edge cases.

## Technical Implementation

- Updated `pysad/live/cli.py` and `pysad/live/server.py` to:
  - Parse and validate `--detector-kwargs` and `--calibrator-kwargs` as JSON objects.
  - Reject malformed JSON and non-object JSON values.
  - Reject non-standard JSON constants such as `NaN` and `Infinity`.
  - Pass parsed dictionaries consistently into component initialization and web-mode handling.
- Added test coverage in `tests/test_live_cli.py` and `tests/test_live_web.py`.

## Testing & Validation Performed

- Added and ran tests covering valid JSON objects, invalid/malformed inputs, non-standard JSON constants, and web-mode behavior (per PR summary; exact test count not recorded in the PR body).

## Current PR Status

**Merged** on December 10, 2026 (`2026-12-10T19:01:49Z`).

## What I Learned

Python's default `json.loads` accepts `NaN` and `Infinity` unless explicitly rejected; validating CLI arguments strictly at the boundary prevents subtle downstream failures across CLI and web modes.

---

[← Day 09](day-09.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 11 →](day-11.md)
