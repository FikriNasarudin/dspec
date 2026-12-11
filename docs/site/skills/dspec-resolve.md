---
title: Resolve findings
description: Check the findings and agree on changes.
---

<!-- DSpec workflow extension; upstream Apache-2.0 licensing is retained. -->

## What it does

The assistant collects review findings from the declared repositories in `docs/dspec/temp/` and suggests a fix for each one. Findings identify their repository and path. Findings that need your knowledge come first; temporary reports are removed after resolution.

You choose what happens next:

- Comment on the report to accept, reject, or question a finding.
- Accept all the suggested fixes.
- Go through the findings one at a time.
- Continue without changes.

## When to use it

Use Resolve findings after a review. Run it in the conversation that wrote the document, because that assistant knows the reasons for each decision.

## What you get

An updated document that contains the changes you approved.

## Example

```text
/dspec-resolve
```

## Full instructions

The assistant follows the [Resolve findings skill instructions](../../../skills/dspec-resolve/SKILL.md) in the repository.
