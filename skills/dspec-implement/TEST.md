# Test Plan: DSpec Implement

Validate the skill's observable workflow with the co-located scenarios:

- Requires `Status: approve` and refuses to implement a draft or blocked design.
- Selects only explicitly scoped repositories and falls back to the current repo.
- Schedules independent vertical slices concurrently only with zero-context
  subagents; respects dependencies and uses an inline fallback otherwise.
- Requires red, green, and refactor evidence for each slice, then integrated
  checks before setting `Status: implement`.
- Leaves partial work at `approve`, records unrun checks honestly, and does not
  publish, deploy, or mutate production without separate authorization.

Frontmatter, scenario coverage, links, and package inclusion are checked by the
repository's unit test suite.
