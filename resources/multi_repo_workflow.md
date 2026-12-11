# Multi-repository workflow and design status

<!-- Copyright 2026 DSpec. Workflow additions for this DSpec fork. -->

## Repository scope

Use only repositories named or linked in the current user request or the
source design. If neither identifies a repository, use the current repository.
Do not infer scope from sibling folders, previous conversation mentions, or
unrelated workspace checkouts. Resolve each repository root and confirm it is a
Git repository before reading or changing it. Keep reads, edits, tests, and
reports attributed to the repository they concern. Do not follow a path outside
the selected repositories unless the user explicitly includes it.

For multi-repository work, maintain one explicit repository list and map every
design decision, implementation slice, finding, test, and API document to one
or more entries in that list. A reviewer or worker receives only the repository
paths and files needed for its assignment. If a path cannot be read or a repo
cannot be identified, report the exact gap and do not silently substitute a
different repository.

## Design artifacts and status

The canonical design is `docs/dspec/designs/YYYY-MM-DD-<spec-name>-design/index.md`.
Use the local date in `YYYY-MM-DD` form and a kebab-case spec name. The index
file is the source of truth for status and affected repositories.

Valid status values and transitions:

* `draft`: draft artifact is finalized and ready for review.
* `approve`: review has passed and no unresolved blocking finding remains.
* `implement`: all planned slices and their integration work are complete.
* `tested`: the planned test run is complete and its report is linked. Record
  failures, blocked checks, and coverage gaps in the report; do not claim that
  they passed. Do not advance status when a required phase is incomplete.

Each skill may update only the status it owns. Preserve the rest of the index
content and record the status change with its report or implementation summary.

## Reports and temporary files

Place review and resolve working reports in `docs/dspec/temp/`. Include the
design slug and repository slug in filenames when needed to avoid collisions.
After resolution is complete, remove only the temporary reports created for
that resolution. Keep canonical design, implementation, testing, and API-docs
artifacts in their specified directories.

## Vertical implementation plans

Describe work as end-to-end vertical slices that each produce independently
verifiable behavior. For every slice, name affected repositories and files,
acceptance criteria, TDD test cases, dependencies, and completion evidence.
State dependencies between slices explicitly. Independent slices may be
implemented concurrently; dependent slices wait for their prerequisites. The
implementer integrates all completed slices and verifies the combined behavior
before marking the design `implement`.

## Testing evidence

Run mutating tests only in an isolated local or test environment with disposable
fixtures. Never direct write or destructive tests at production. Exercise each
documented filter and optional field, and each documented success and error
response class. Where parameter combinations make exhaustive enumeration
impractical, use a documented systematic coverage strategy and list every
untested combination. Evidence must identify the check, command or request,
environment, expected result, observed result, and outcome; redact secrets and
personal data.
