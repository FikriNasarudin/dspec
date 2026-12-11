---
name: dspec-testing
license: Apache-2.0
description: >-
  Test software behavior against a DSpec testing plan and produce an evidence-
  backed Markdown report. Use for systematic verification of functions, APIs,
  filters, optional fields, and error paths.
metadata:
  logo: assets/icon.svg
---

<!-- New DSpec workflow. Distributed under the repository's Apache-2.0 license. -->

# DSpec Testing

In Codex or ChatGPT, apply [Codex integration](../../docs/codex.md) preflight
before each phase. In Claude Code or Cowork, read
`${CLAUDE_PLUGIN_ROOT}/docs/claude.md` first.

Run the design's **Testing Plan for dspec-testing** and report each check with
reproducible evidence. Apply the [shared repository and testing rules](../../resources/multi_repo_workflow.md).

Use repositories named or linked in the current request or design; otherwise
use the current repository only. Run writes only in isolated local/test
environments with disposable fixtures; never run destructive or write tests on
production. If an environment or credential is unavailable, record the check as
blocked or not run rather than substituting an unapproved environment.
Run this phase after implementation is complete (`Status: implement`). If the
design is earlier in the lifecycle, report that prerequisite and do not mark it
`tested`.

## Workflow

1. Read the design index and testing plan. Inventory every in-scope function in
   the planned components, API operation, input/output branch, documented success/error response
classes, filters, optional fields, and boundary conditions across each repo.
Compare this inventory to the plan and record omissions before testing.
2. Select or create an isolated test environment. Record its type and relevant
version/configuration without exposing secrets. Identify fixture setup and
cleanup. Do not erase or overwrite user data.
3. Execute every planned test. For each API operation, cover every documented
success and error response class; exercise every filter and optional field,
including omitted/present and relevant valid/invalid values. For functions,
cover documented outputs, error behavior, and boundaries. If the Cartesian
product of inputs is too large, use a systematic combination strategy and
name every uncovered combination.
4. Record evidence per check: stable ID, repo, feature/operation/function,
   inputs or
request (redacted), command/tool, environment, expected result, observed result,
evidence reference or concise output, and `PASS`, `FAIL`, `BLOCKED`, or `NOT RUN`.
Never fabricate results or claim broader coverage than executed.
5. Write the report to
   `docs/dspec/testing/YYYY-MM-DD-<spec-name>-testing/index.md`. Use local date
   and kebab-case slug; do not overwrite an existing report directory. Include
   scope, environment, coverage matrix, per-check evidence, defects, skipped
   combinations, and a summary of results.
6. Link the report from the design index and set its status to `tested` only
   when the full planned run is complete. Report failures and accepted gaps plainly;
   if required checks remain blocked or unrun, preserve the prior status.
