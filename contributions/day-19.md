# Day 19 — docs(examples): add governed credit scoring experiment (#133)

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 19 · December 16, 2026 (`2026-12-16T18:06:38Z`) |
| **Repository** | [`esploro-group/autoxgb`](https://github.com/esploro-group/autoxgb) |
| **Issue** | [#133](https://github.com/esploro-group/autoxgb/issues/133) |
| **Pull Request** | [#137](https://github.com/esploro-group/autoxgb/pull/137) |
| **Primary Language** | Python |
| **Diff Stats** | `+239 / −1` across 3 files (1 commit) |
| **Current Status** | **Merged** on December 16, 2026 (`2026-12-16T18:10:42Z`) |

## Problem Statement

The repository lacked an end-to-end runnable example demonstrating the `GovernedExperiment` API for financial tabular modeling with leakage blocking and holdout governance.

## My Contribution

Added a deterministic synthetic credit-scoring example demonstrating governance checks, an integration smoke test verifying its artifacts, and updated example documentation.

## Technical Implementation

- Added `examples/governed_credit_scoring.py` using synthetic loan application data to demonstrate:
  - Explicitly declared, sealed out-of-time holdout.
  - Deliberately planted post-outcome leakage feature (`chargeoff_amount`) to trigger governance blocking.
  - Corrected fit after removing the leakage feature.
  - Single final holdout unseal.
  - Governance model card, persistent experiment artifacts, and development-vs-out-of-time metrics comparison.
- Added an integration smoke test in `tests/integration/test_examples.py`.
- Documented the example in `examples/README.md`.
- No production source code was modified.

## Testing & Validation Performed

- Executed the governed credit-scoring example with default settings (~18 seconds).
- Integration example tests: **4 passed**.
- Governance unit tests: **14 passed**.
- Ruff, Black formatting check, and `git diff --check`: passed.

## Current PR Status

**Merged** on December 16, 2026 (`2026-12-16T18:10:42Z`), closing issue [`#133`](https://github.com/esploro-group/autoxgb/issues/133).

## What I Learned

Synthetic, deterministic examples with an intentionally planted leakage feature teach ML governance APIs far more effectively than static API docs alone, and an integration smoke test keeps the example from rotting over time.

---

[← Day 18](day-18.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 20 →](day-20.md)
