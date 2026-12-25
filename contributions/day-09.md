# Day 09 — docs: improve benchmark hardware report template

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 09 · December 8, 2026 (`2026-12-08T19:57:24Z`) |
| **Repository** | [`Alper-YLMZ/NOMA`](https://github.com/Alper-YLMZ/NOMA) |
| **Issue** | [#13](https://github.com/Alper-YLMZ/NOMA/issues/13) |
| **Pull Request** | [#14](https://github.com/Alper-YLMZ/NOMA/pull/14) |
| **Primary Language** | Python (documentation/template-only change) |
| **Diff Stats** | `+24 / −2` across 1 file (1 commit) |
| **Current Status** | **Merged** on December 9, 2026 (`2026-12-09T17:02:54Z`) |

## Problem Statement

The existing benchmark issue template lacked structured fields for laptop testers to report complete, reproducible hardware specifications and calibration failures.

## My Contribution

Expanded the benchmark issue template with structured hardware, calibration status, and failure-stage fields while keeping privacy guidance and JSON export instructions intact.

## Technical Implementation

- Modified `.github/ISSUE_TEMPLATE/benchmark.md` (`+24 / −2`) to add fields for:
  - Windows version, NOMA version, CPU, GPU, RAM, power source, calibration mode, selected model, and backend.
  - Calibration status, failure stage, and optional error message.
- Clarified that testers can submit reports even when calibration fails before generating a JSON export.
- Preserved existing JSON export review and privacy guidance.

## Testing & Validation Performed

- Reviewed Markdown structure and YAML front matter.
- `git diff --check`: passed.
- Confirmed only `.github/ISSUE_TEMPLATE/benchmark.md` was modified.

## Current PR Status

**Merged** on December 9, 2026 (`2026-12-09T17:02:54Z`), closing issue [`#13`](https://github.com/Alper-YLMZ/NOMA/issues/13).

## What I Learned

Well-structured issue templates save maintainers triage time by capturing failure context (like power source and failure stage) up front, especially for hardware-dependent benchmarks.

---

[← Day 08](day-08.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 10 →](day-10.md)
