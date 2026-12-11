---
title: Drafting and review
description: How context, independent review, and human decisions fit together.
---

<!-- DSpec workflow extension; upstream Apache-2.0 licensing is retained. -->

This page describes the built-in software design workflow. For other documents, use [Custom review](/skills/dspec-review-loop) with reviewers and standards that fit the task.

## Develop the idea with context

The Elephant is the drafting assistant. Give it the project background, constraints, existing documents, and unresolved questions.

Use [Brainstorm](/skills/dspec-brainstorm) to explore the problem and [Draft](/skills/dspec-draft) to develop the document.

## Review without the earlier conversation

Reviews use several AI agents and additional model tokens. Choose a review depth that fits the decision.

The Goldfish reviewers start fresh. They receive the draft and permitted supporting material, including relevant source code for software work. They do not inherit the conversation that led to the design.

Use [Review](/skills/dspec-review) to look for omissions, unclear assumptions, and decisions the document has not explained. “Fresh” refers to the reviewers’ conversation context. It does not mean they must work without evidence.

## Resolve the findings

Read the findings, check them against the project, and decide what to change. Use [Resolve findings](/skills/dspec-resolve) to work through that discussion.

You approve the plan before acting on it.

## Implement, test, and document APIs

Designs identify affected repositories and split work into end-to-end vertical
slices. Independent slices can be implemented concurrently; dependent slices
wait for their prerequisites. [Implement](/skills/dspec-implement) applies TDD
to each slice and integrates the whole design before setting status to
`implement`. [Testing](/skills/dspec-testing) runs the design's full test plan
in an isolated environment, records evidence per check, and advances status to
`tested` when the planned run is complete. [API docs](/skills/dspec-api-docs)
creates structured documentation from repository code and contracts.

Use only repositories named or linked in the current request or design. If
none are identified, the workflow falls back to the current repository.

## Start where you need to

You can review a document you already have. You do not need to run every command in order. The guide shows how to [review a design doc before you share it](/guides/review-a-design-doc).

For software work, [Document a codebase](/skills/dspec-bootstrap) can describe an existing project. [Check for drift](/skills/dspec-drift-report) can compare documents with code after implementation.
