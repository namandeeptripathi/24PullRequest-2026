# Day 07 — Fix low-amplitude search-back false positives (#24)

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 07 · December 6, 2026 (`2026-12-06T18:51:43Z`) |
| **Repository** | [`yeab7505/tenasig`](https://github.com/yeab7505/tenasig) |
| **Issue** | [#24](https://github.com/yeab7505/tenasig/issues/24) |
| **Pull Request** | [#28](https://github.com/yeab7505/tenasig/pull/28) |
| **Primary Language** | Python |
| **Diff Stats** | `+235 / −16` across 4 files (2 commits) |
| **Current Status** | **Merged** on December 8, 2026 (`2026-12-08T20:41:40Z`) |

## Problem Statement

Search-back logic in the Pan-Tompkins ECG R-peak detector introduced false-positive beat detections on low-amplitude leads (including the PTB-XL `00876` aVF regression captured in [Day 03](day-03.md)).

## My Contribution

Implemented noise-floor gating, morphology-based rescue, minimum RR-interval bounding, steepness-weighted MWI peak selection, and improved transient rejection — then updated regression tests and validation documentation.

## Technical Implementation

- Modified `src/tenasig/ecg.py` with:
  - NPKI-based search-back gating and morphology-based rescue.
  - Minimum RR interval bound to prevent false-beat cascades.
  - Steepness-weighted MWI peak selection to prioritize QRS complexes over P/T waves.
  - Improved initial bandpass transient rejection.
- Updated `tests/test_regressions.py` (the `00876 aVF` regression now passes without `xfail`).
- Updated `VALIDATION.md` and `CHANGELOG.md` documenting results and individual-lead trade-offs.

## Testing & Validation Performed

- **145 tests passed**; Ruff passed.
- **PTB-XL full dataset (21,799 records, maintainer-run comparison vs. v0.5.0, ~33 min on 4 workers, 0 crashes):**
  - Records where every lead matches: **13,870 (63.63%) → 14,036 (64.39%)**.
  - Records where all but at most one lead match: **18,483 (84.79%) → 18,512 (84.92%)**.
  - Matching leads: **246,306/261,588 (94.16%) → 246,519/261,588 (94.24%)**.
  - False positives: **30,189 → 26,110**.
  - False negatives: **15,403 → 14,904**.
  - Gross sensitivity: **99.52% → 99.54%**; PPV: **99.07% → 99.19%**.
- **MIT-BIH (44 records):** False positives **465 → 454**; false negatives unchanged at **336**; record 228 sensitivity remained **99.85%**.

## Current PR Status

**Merged** on December 8, 2026 (`2026-12-08T20:41:40Z`), resolving issue [`#24`](https://github.com/yeab7505/tenasig/issues/24).

## What I Learned

Signal-processing improvements have to be evaluated against full benchmark corpora, not just a single failing record, and individual-lead trade-offs should be documented transparently in validation logs.

---

[← Day 06](day-06.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 08 →](day-08.md)
