# Day 03 — Add PTB-XL 00876 low-amplitude regression fixture

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 03 · December 3, 2026 (`2026-12-03T05:12:11Z`) |
| **Repository** | [`yeab7505/tenasig`](https://github.com/yeab7505/tenasig) |
| **Issue** | [#20](https://github.com/yeab7505/tenasig/issues/20) |
| **Pull Request** | [#26](https://github.com/yeab7505/tenasig/pull/26) |
| **Primary Language** | Python |
| **Diff Stats** | `+10 / −0` across 3 files (2 commits) |
| **Current Status** | **Merged** on December 4, 2026 (`2026-12-04T12:08:38Z`) |

## Problem Statement

False-positive beat detections observed on the low-amplitude aVF lead of PTB-XL ECG record `00876` did not have a checked-in regression fixture to anchor future detector fixes.

## My Contribution

Added the 100 Hz PTB-XL `00876` regression fixture, documented the dataset record and issue, and added a strict `xfail` regression test comparing aVF detections against lead II.

## Technical Implementation

- Added fixture file `tests/data/ptbxl_00876_lr.npz`.
- Documented the record and observed false-positive behavior in `tests/data/README.md`.
- Added a `pytest.mark.xfail(strict=True)` regression test in `tests/test_regressions.py`.
- Intentionally left the detector implementation unchanged so the fixture strictly tracks the known defect (later fixed in [Day 07](day-07.md)).

## Testing & Validation Performed

- `pytest -q`: **138 passed, 1 xfailed**.
- `ruff check .`: passed.
- `git diff --check`: passed.

## Current PR Status

**Merged** on December 4, 2026 (`2026-12-04T12:08:38Z`), closing issue [`#20`](https://github.com/yeab7505/tenasig/issues/20).

## What I Learned

Separating a reproducible `xfail(strict=True)` regression fixture from the algorithmic fix makes scientific/signal-processing bugs easier to review and automatically signals when a later PR resolves the issue.

> **Disclosure:** As noted in the original PR description, AI assistance was used during investigation and implementation.

---

[← Day 02](day-02.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 04 →](day-04.md)
