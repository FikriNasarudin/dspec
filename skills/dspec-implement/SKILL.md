---
name: dspec-implement
license: Apache-2.0
description: >-
  Implement an approved DSpec design through test-driven, independently
  verifiable vertical slices. Use for implementation work tied to a DSpec design.
metadata:
  logo: assets/icon.svg
---

<!-- New DSpec workflow. Distributed under the repository's Apache-2.0 license. -->

# DSpec Implement

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. In Claude Code or Cowork, read
`${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

Implement a reviewed design using red-green-refactor TDD, with fresh-context
subagents for independent vertical slices when the host supports them.

Apply the [shared repository scope, status, and slice rules](../../resources/multi_repo_workflow.md).
Use only repositories named or linked in the current request or design; if none
are identified, use the current repository. Do not infer scope from sibling
folders. Do not begin until the design has `Status: approve`. If review has not
passed or blocking findings remain, return to `dspec-review`/`dspec-resolve`.

## Workflow

1. Read the canonical design `index.md`, affected repo roots, vertical slices,
   dependencies, acceptance criteria, and TDD cases. Verify each root is a Git
   repository and each planned path stays inside its declared root. Confirm the
   design status is `approve`.
2. Build a dependency graph. Dispatch independent slices concurrently only
   when the host can create subagents with **zero parent conversation history**.
   Give each worker only its slice, required design sections, relevant files,
   repository roots, acceptance criteria, and test commands. Workers must not
   edit outside their assigned repository and slice. If fresh-context
   delegation is unavailable, execute slices in the parent context, respecting
   dependencies.
3. For each slice, follow red-green-refactor: add a failing test for the
   acceptance behavior, run it and record the failure, implement the smallest
   change, run the focused test to pass, then refactor and rerun. Include
   regression tests for existing behavior where the design requires it.
4. Review worker diffs, resolve file conflicts, and integrate completed slices.
   After all slices finish, run the design's combined unit, integration, and
   static checks across all affected repositories. Fix regressions before
   completion; do not claim unrun checks passed.
5. Summarize changed behavior, repositories, tests and evidence, unrun checks,
   and remaining gaps in the design. Update it to `Status: implement` only after every
   planned slice and the required integration checks are complete. Leave it at
   `approve` if implementation is partial.

Do not open pull requests, publish packages, deploy, or change production
systems as part of implementation unless the user separately requests that
action.
