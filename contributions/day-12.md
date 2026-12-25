# Day 12 — fix(show): redact sensitive headers by default

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 12 · December 12, 2026 (`2026-12-12T18:07:26Z`) |
| **Repository** | [`Mehdi-charfi/api-shadow`](https://github.com/Mehdi-charfi/api-shadow) |
| **Issue** | [#2](https://github.com/Mehdi-charfi/api-shadow/issues/2) |
| **Pull Request** | [#10](https://github.com/Mehdi-charfi/api-shadow/pull/10) |
| **Primary Language** | Python |
| **Diff Stats** | `+192 / −6` across 5 files (1 commit) |
| **Current Status** | **Merged** on December 12, 2026 (`2026-12-12T18:19:22Z`) |

## Problem Statement

Previously recorded HTTP exchanges displayed through `api-shadow show` exposed sensitive headers (such as authorization tokens and cookies) unless manually masked.

## My Contribution

Implemented default secret redaction for both terminal and `--json` output of `api-shadow show`, without mutating stored session files, and added an explicit `--no-redact` opt-out flag.

## Technical Implementation

- Added `redact_exchange()` in `src/api_shadow/redact.py` to return a redacted copy without modifying the original exchange.
- Enabled sensitive-header redaction by default in `src/api_shadow/cli.py` and `src/api_shadow/report.py` for both terminal and `--json` outputs.
- Added `--no-redact` as an explicit opt-out.
- Reused existing redaction utilities to preserve cookie names and `Set-Cookie` attributes while hiding secret values.
- Added regression tests in `tests/test_cli.py` and `tests/test_redact.py` covering both output formats, opt-out behavior, and preservation of stored session files.

## Testing & Validation Performed

- `pytest -q`: **223 passed**.
- `ruff check src tests`: passed.
- `git diff --check`: passed.

## Current PR Status

**Merged** on December 12, 2026 (`2026-12-12T18:19:22Z`), closing issue [`#2`](https://github.com/Mehdi-charfi/api-shadow/issues/2).

## What I Learned

Safe-by-default CLI output (with an explicit opt-out like `--no-redact`) protects users from accidentally pasting secrets into issues or logs, while returning immutable redacted copies ensures stored replay data remains intact.

---

[← Day 11](day-11.md) · [Tracker](../CONTRIBUTIONS.md) · [Next: Day 13 →](day-13.md)
