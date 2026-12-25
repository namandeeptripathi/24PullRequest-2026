# Day 16 — docs: explain custom heuristic patterns

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 16 · December 15, 2026 (`2026-12-15T18:12:54Z`) |
| **Repository** | [`Vicente-MD/jev-resilience`](https://github.com/Vicente-MD/jev-resilience) |
| **Issue** | [#22](https://github.com/Vicente-MD/jev-resilience/issues/22) |
| **Pull Request** | [#25](https://github.com/Vicente-MD/jev-resilience/pull/25) |
| **Primary Language** | Java (documentation-only change) |
| **Diff Stats** | `+22 / −0` across 1 file (1 commit) |
| **Current Status** | **Merged** on December 15, 2026 (`2026-12-15T18:23:50Z`) |

## Problem Statement

The README did not clearly explain how to replace default heuristic patterns in `application.yml` or clarify that supplying a custom list replaces the built-in defaults rather than appending to them.

## My Contribution

Documented custom heuristic pattern configuration, regex/body matching semantics, matching vs. business-rejection examples, and verification results from the keyless payment demo.

## Technical Implementation

- Modified `README.md` (`+22 / −0`) to cover:
  - Configuring custom heuristic patterns in `application.yml`.
  - Clarifying that custom patterns replace built-in defaults.
  - Explaining case-insensitive regex matching and response-body inspection.
  - Showing examples distinguishing failures from legitimate business rejections.

## Testing & Validation Performed

- Tested the keyless payment demo with two configurations:
  - `SERVICE_OFFLINE + under maintenance`: downstream `HTTP 200` → screened endpoint `HTTP 503`.
  - `SERVICE_OFFLINE` only: downstream `HTTP 200` → screened endpoint `HTTP 200`.
- Confirmed custom patterns replace defaults.
- `git diff --check`: passed; only `README.md` was modified.

## Current PR Status

**Merged** on December 15, 2026 (`2026-12-15T18:23:50Z`), closing issue [`#22`](https://github.com/Vicente-MD/jev-resilience/issues/22).

## What I Learned

Verifying documentation examples directly against a running demo guarantees that configuration semantics (such as *replace* vs. *merge*) are accurate and trustworthy.

---

[← Day 15](day-15.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 17 →](day-17.md)
