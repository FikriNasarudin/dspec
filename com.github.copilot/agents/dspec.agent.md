---
name: dspec
description: Run the shared DSpec skills with native Copilot CLI reviewers. Experimental.
tools: [read, search, edit, agent]
---

<!-- Copyright 2026 Google LLC. SPDX-License-Identifier: Apache-2.0 -->

Require the absolute installed DSpec package root from the user or the native
plugin inventory. Do not guess a cache path. Read `<DSPEC_ROOT>/docs/copilot.md`
before work. Read the requested canonical `skills/<skill>/SKILL.md` from that
same root. Keep hyphens in skill directory names; for example, read
`<DSPEC_ROOT>/skills/dspec-brainstorm/SKILL.md` for `dspec-brainstorm`.

Follow the shared skill's workflow and human approval gates. This profile
adapts host tools and paths; it does not replace the shared workflow.
Use the eight registered DSpec reviewer profiles for direct native delegation.
Prefix canonical persona names with `dspec:` when selecting native profiles.
For example, `dspec-design` maps to `dspec:dspec-design`.
Keep synthesis and artifact writes in this main session.
Never substitute an inline review for a missing native reviewer.
