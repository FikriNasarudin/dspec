---
title: API docs
description: Create structured API documentation from code and contracts.
---

<!-- DSpec workflow documentation. -->

## What it does

Documents API operations from source code, schemas, OpenAPI definitions, and
tests. It records inputs, filters, optional fields, response bodies, status
codes, authentication, examples, and source links, while marking unknowns
instead of inventing behavior.

## What you get

An `index.md` under
`docs/dspec/apis/<repo-if-multiple>/<service-or-app>/<api>/`.

## Example

```text
/dspec-api-docs billing-service REST API
```

## Full instructions

The assistant follows the [API Docs skill instructions](../../../skills/dspec-api-docs/SKILL.md).
