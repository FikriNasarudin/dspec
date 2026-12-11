# Test Plan: DSpec API Docs

Validate the skill's observable workflow with the co-located scenarios:

- Discovers only named/contextual repositories, falling back to the current
  repository.
- Documents operations, parameters, filters, optional fields, response schemas,
  success/error codes, auth, and examples from verifiable sources.
- Distinguishes unknowns from verified facts and does not invent API behavior.
- Uses the required repo/service/API hierarchy and an `index.md` entrypoint.

Frontmatter, scenario coverage, links, and package inclusion are checked by the
repository's unit test suite.
