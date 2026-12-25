# Day 05 — docs(link swagger ui from the readme)

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 05 · December 4, 2026 (`2026-12-04T10:17:52Z`) |
| **Repository** | [`dmitriy-iliyov/spring-idempotency`](https://github.com/dmitriy-iliyov/spring-idempotency) |
| **Issue** | [#51](https://github.com/dmitriy-iliyov/spring-idempotency/issues/51) |
| **Pull Request** | [#52](https://github.com/dmitriy-iliyov/spring-idempotency/pull/52) |
| **Primary Language** | Java (documentation-only change) |
| **Diff Stats** | `+2 / −0` across 1 file (1 commit) |
| **Current Status** | **Merged** on December 4, 2026 (`2026-12-04T16:10:45Z`) |

## Problem Statement

The Quick start section in `README.md` did not list the Swagger UI URL or the OpenAPI specification URL, making interactive API exploration less discoverable for new users.

## My Contribution

Added both documentation endpoints directly to the existing Quick start table in `README.md`.

## Technical Implementation

- Modified `README.md` (`+2 / −0`) to add:
  - Swagger UI URL.
  - OpenAPI document URL.
- Kept the change strictly scoped to documentation; no application code or configuration was altered.

## Testing & Validation Performed

- Scoped documentation-only review confirming no code or configuration files were modified.

## Current PR Status

**Merged** on December 4, 2026 (`2026-12-04T16:10:45Z`), closing issue [`#51`](https://github.com/dmitriy-iliyov/spring-idempotency/issues/51).

## What I Learned

Small, focused documentation fixes that respect existing table formatting improve onboarding friction and tend to get merged quickly.

---

[← Day 04](day-04.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 06 →](day-06.md)
