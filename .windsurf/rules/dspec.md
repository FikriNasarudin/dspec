---
trigger: model_decision
description: Route DSpec requests to shared skills. Require fresh-context isolation for Goldfish reviews.
---

<!-- DSpec workflow extension; upstream Apache-2.0 licensing is retained. -->

# DSpec Routing and Isolation Contract (Experimental)

1. Require a workspace-root checkout. Resolve all DSpec workflows from `skills/<skill-name>/SKILL.md`, `agents/*.md`, and `resources/document_standards/*.md` at the repository root without copied skill text.
2. Preserve all human approval pauses and file-output boundaries from each `SKILL.md`.
3. Run `dspec-draft`, `dspec-resolve`, and `dspec-drift-report` in the active session; in `dspec-bootstrap`, run scout steps inline when no subagent tool exists.
4. Run Goldfish swarm workflows (`dspec-brainstorm`, `dspec-review`, `dspec-review-loop`) only with fresh-context, read-only subagents that receive zero parent history. If the host agent cannot create these subagents, stop immediately, report that a same-context review is not a Goldfish review, and invoke no file-write or shell tools.
5. Launch every Goldfish reviewer with the host's read-only subagent profile (`subagent_explore` in the Devin CLI). Never give a reviewer a write-capable profile and never resume a reviewer. Goldfish returns findings as text; the review parent writes review files and approved design edits.
6. `dspec-implement` may delegate code changes only to zero-history workers assigned an approved vertical slice, with writes restricted to its named repository and files. Keep code workers separate from read-only Goldfish reviewers.
