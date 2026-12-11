---
title: Draft
description: Turn a brief or notes into a design document.
---

<!-- DSpec workflow extension; upstream Apache-2.0 licensing is retained. -->

## What it does

The assistant writes a software design document one section at a time. It covers the problem and goals, technical plan, alternatives, vertical implementation slices, dependencies, and a test plan for `dspec-testing`. It stops after each section for your feedback.

## When to use it

Use Draft after [Brainstorm](/skills/dspec-brainstorm), or when you already have notes that describe what you want to build.

## What you get

A finalized design at `docs/dspec/designs/YYYY-MM-DD-<spec-name>-design/index.md`, with affected repositories and status `draft`. Continue to [Review](/skills/dspec-review) when the document is complete.

## Example

```text
/dspec-draft
```

## Full instructions

The assistant follows the [Draft skill instructions](../../../skills/dspec-draft/SKILL.md) in the repository.
