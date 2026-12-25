# Day 01 — Fix locale-dependent passthrough header matching

| Field | Value |
| :--- | :--- |
| **Sequence & Date (UTC)** | Day 01 · December 1, 2026 (`2026-12-01T15:41:26Z`) |
| **Repository** | [`adobe/commerce-cif-graphql-client`](https://github.com/adobe/commerce-cif-graphql-client) |
| **Issue** | [#65](https://github.com/adobe/commerce-cif-graphql-client/issues/65) |
| **Pull Request** | [#66](https://github.com/adobe/commerce-cif-graphql-client/pull/66) |
| **Primary Language** | Java |
| **Diff Stats** | `+39 / −3` across 2 files (1 commit) |
| **Current Status** | **Open** (as of December 25, 2026) |

## Problem Statement

HTTP passthrough header matching depended on the JVM default locale. Under locales with special case-folding rules such as Turkish (`tr-TR`), case-insensitive header comparisons can produce unexpected mismatches.

## My Contribution

Replaced default-locale string normalization with `Locale.ROOT` across passthrough header matching and added a regression test reproducing Turkish locale behavior.

## Technical Implementation

- Updated `src/main/java/com/adobe/cq/commerce/graphql/client/impl/GraphqlClientImpl.java` to normalize using `Locale.ROOT` for:
  - Configured passthrough headers.
  - Store header exclusion.
  - Incoming request headers.
- Added a `tr-TR` locale regression test in `src/test/java/com/adobe/cq/commerce/graphql/client/impl/GraphqlClientImplCachingTest.java`.

## Testing & Validation Performed

- Turkish locale regression test: **Passed (1/1)**.
- `GraphqlClientImplCachingTest`: **Passed (20/20)**.
- Import order validation: **Passed**.
- **Limitation noted:** Running the full test suite locally hit 2 failures and 33 errors due to Java 21 reflection and sandbox socket restrictions; full CI verification remains pending.

## Current PR Status

**Open** — awaiting maintainer review and CI verification.

## What I Learned

Using `Locale.ROOT` for protocol-level string normalization (such as HTTP header names) eliminates subtle environment-specific bugs without altering expected behavior in standard English locales.

---

[← Tracker](../CONTRIBUTIONS.md) · [Next: Day 02 →](day-02.md)
