---
name: dspec-api-docs
license: Apache-2.0
description: >-
  Create or update structured API documentation from source code and API
  contracts, organized by repository, service, and API.
metadata:
  logo: assets/icon.svg
---

<!-- New DSpec workflow. Distributed under the repository's Apache-2.0 license. -->

# DSpec API Docs

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. In Claude Code or Cowork, read
`${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

Document the API contract from the selected repository's source code, schemas,
OpenAPI definitions, and existing tests. Apply the [shared repository scope
rules](../../resources/multi_repo_workflow.md). Use repos named or linked in the
current request; otherwise use the current repository. Do not infer scope from
sibling directories.

Create or update one API artifact at
`docs/dspec/apis/<repo-name-if-multiple>/<service-or-app-name>/<api-name>/index.md`.
Omit the repository directory for a single current-repository target; include
its kebab-case repository slug when documenting multiple repositories. Use
kebab-case service/API names and do not overwrite a different API's folder.

Document the API purpose and ownership, base path and version, authentication
and authorization, operations, parameters and filters, required/optional fields,
request and response schemas, success and error status codes, examples,
pagination/rate limits when present, side effects, and links to source/contracts.
Separate verified source facts from assumptions and note unsupported or unknown
contract details. Do not invent behavior. Keep examples free of secrets and
personal data. If an existing OpenAPI contract is available, preserve it as the
source of truth and link to it instead of silently contradicting it.

Use this structure in `index.md`:

1. API overview, owner/service, version, and source links.
2. Base URL/path, authentication, authorization, and shared conventions.
3. One operation section per method/path with purpose, parameters/filters,
   required and optional fields, request schema, and examples.
4. Success and error responses with status codes and response schemas.
5. Pagination, rate limits, side effects, and operational notes when present.
6. Verified unknowns and contract questions that need an owner decision.
