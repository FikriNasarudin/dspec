---
title: Implement
description: Implement approved design slices with test-driven development.
---

<!-- DSpec workflow documentation. -->

## What it does

Implements an approved design in independent, dependency-aware vertical slices.
Where supported, it delegates independent slices to fresh-context subagents,
requires red-green-refactor TDD for each slice, and checks the integrated result.

## When to use it

Use Implement after [Review](/skills/dspec-review) passes and the design status
is `approve`.

## What you get

Implemented slices, focused test evidence, integration results, and a design
status of `implement` when the planned implementation and required checks are
complete.

## Example

```text
/dspec-implement docs/dspec/designs/2026-12-10-rate-limit-design/index.md
```

## Full instructions

The assistant follows the [Implement skill instructions](../../../skills/dspec-implement/SKILL.md).
