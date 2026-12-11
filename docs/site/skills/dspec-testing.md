---
title: Testing
description: Test planned behavior and record evidence for every check.
---

<!-- DSpec workflow documentation. -->

## What it does

Runs a design's test plan in an isolated environment. It checks the documented
behavior, including API response classes, filters, optional fields, and
boundaries, and records expected and observed results for each check.

## What you get

A Markdown report at
`docs/dspec/testing/YYYY-MM-DD-<spec-name>-testing/index.md`. The report
includes the environment, coverage, evidence, failures, blocked checks, and
gaps. The design becomes `tested` only after the planned run is complete.

## Example

```text
/dspec-testing docs/dspec/designs/2026-12-10-rate-limit-design/index.md
```

## Full instructions

The assistant follows the [Testing skill instructions](../../../skills/dspec-testing/SKILL.md).
