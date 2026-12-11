# DSpec Setup & Workflow Guide

<!-- DSpec workflow extension; upstream Apache-2.0 licensing is retained. -->

## Background

The **DSpec (DSpec)** is an implementation of Spec-Driven
Development (SDD) based on Dave Rensin's foundational article
[Elephants, Goldfish, and the New Golden Age of Software Engineering](https://medium.com/@drensin/elephants-goldfish-and-the-new-golden-age-of-software-engineering-c33641a48874).

A general recommendation: start with the core philosophy before diving into the
tools. Going through the conversational sequence once or twice, especially if
you are unfamiliar with LLMs, will expose you to LLM quirks and develop your
intuition for using them.

If you do nothing else with DSpec, do that a few times to see if you're getting
better responses out of the LLMs than you were before. Other than your time,
it's free, you don't have to install anything, and the instructions are labeled
1 to N.

If you like what that's doing for you, you'll start to notice some things. You
won't like copy-pasting your prompts all the time. You'll see some repetition
and wish the LLM could just do steps 1 to X on its own. The DSpec framework is a
result of that. A bunch of people that practiced it for a while noticed some
emerging patterns and tried to make it easier to get started with fewer steps.

## Runtime Setup

The DSpec skills and personas are packaged as a plugin for **Antigravity**, **Claude Code**, **Claude Cowork**, **OpenAI Codex**, and **ChatGPT Work** (see [Harnesses](harnesses.md) for installation instructions).

1.  **Skills**: The skills in `skills/` can be installed via the plugin/extension
    manifest. This guide shows their commands without a prefix (e.g.
    `/dspec-brainstorm`, `/dspec-draft`, `/dspec-review`); see
    [Try your first design](../README.md#try-your-first-design) for how to
    invoke them in Antigravity (agy CLI), Claude Code, and Codex, such as the
    `/dspec:` prefix.
2.  **Personas**: The prompts in `agents/` define isolated system instructions
    for subagents.

## Main Workflow

While DSpec has a "main workflow", this process is not a prescription. The skills
are designed to be fluid. You can and should reach for them out of order if that
suits your needs.

The general goal is to have:

*   Code that does what you want
*   Documentation that explains why the code exists the way it does

You may find yourself going back and forth between skills to solve your problem
at hand, and this is encouraged. Do not forcibly use the design-first process if
you believe you can one-shot a simple bug fix. Use the right tool for the job.

Use whichever skill serves your immediate bottleneck.

### Core Loop

The "core" workflow looks like:

1.  **`/dspec-brainstorm`**: Start an upstream ideation session. This command
    prompts the developer to clarify the concept, then spawns a multi-lens Goldfish
    swarm to stress-test the concept and generate a structured `concepts_brief.md`
    artifact.

2.  **`/dspec-draft`**: Turns a concept brief or initial idea into a dated design
    at `docs/dspec/designs/YYYY-MM-DD-<spec-name>-design/index.md`. The design
    names affected repositories and contains dependency-aware vertical slices
    plus a dedicated testing plan. If no repository is named in the request or
    design, workflows use the current repository only.

3.  **`/dspec-review`**: Reviews a design with **Goldfish**. Performs a
    multi-stage review of a design doc in a fresh, zero-context session to
    validate its completeness, clarity, self-containment, and readiness.

    This will provide *a lot* of feedback by design. Take what you think is
    relevant. Ignore the rest. A review of all five stages runs at least 10
    reviewer subagents, which takes time and tokens; see
    [What does a review cost, and how long does it take?](faq.md#q-what-does-a-review-cost-and-how-long-does-it-take).

4.  **Human Review**: Send a Pull Request with your design to another human. DSpec
    does not replace human oversight, but encourages it. Human reviews are
    essential for ensuring long-term product consistency and prioritization.

5.  **`/dspec-implement`**: After review passes, the design status becomes
    `approve`. Implement independent vertical slices with red-green-refactor
    TDD. After every slice and integration check finishes, status becomes
    `implement`.

    > NOTE: Every team is going to have different skills that are relevant to
    > their implementation phase. Put project-specific commands and acceptance
    > checks in the design's slice and testing plans.

6.  **`/dspec-testing`**: Run the planned verification in an isolated test
    environment. The skill records expected/observed results and evidence for
    every check under `docs/dspec/testing/YYYY-MM-DD-<spec-name>-testing/index.md`.
    The status becomes `tested` when the planned run is complete; failures and
    gaps remain visible in the report.

7.  **`/dspec-api-docs`**: Create structured API documentation from code and
    contracts under `docs/dspec/apis/`.

## What to Run Next

When you return to a project, use the artifacts below to find the step to
continue. Check the working directory, your configured
[artifact directory](harnesses.md#artifact-directory), and `scratch/`.
New designs live in `docs/dspec/designs/`; legacy designs in `docs/designs/`
remain valid review targets.

A file shows that a step started, not that it finished. Match reports to the
design you mean; they may be partial or left over from another run. These are
starting points, not a required sequence.

| Artifact (written by) | Next step |
| :------------------- | :-------- |
| No artifacts or design yet | `/dspec-brainstorm` for a new idea, or `/dspec-bootstrap` to document existing code |
| `concepts_brief.md` (`/dspec-brainstorm`) | Review the brief, then use `/dspec-draft`. It can also start from notes or `discussion_summary.md` |
| `design_draft.md` (`/dspec-draft`) | Continue drafting until ready to save as `docs/dspec/designs/<date>-<spec>-design/index.md` |
| `docs/dspec/designs/<date>-<spec>-design/index.md` | Use `/dspec-review` on the design and its declared affected repositories |
| Reports under `docs/dspec/temp/` | Continue the pending review or resolve findings; temporary reports are removed after resolution |
| Design status `approve` | Use `/dspec-implement` to execute vertical slices with TDD |
| Design status `implement` | Use `/dspec-testing` to run planned verification and collect evidence |
| Design status `tested` | Review the linked report for results, failures, and coverage gaps |

Before implementing, confirm which design is in scope, that no review or
resolution step is pending, and that a human approved the design. A saved
design or resolved report alone does not establish approval.

Commands above use the same [host-specific forms](../README.md#try-your-first-design)
as the core loop. For a different task, choose from the
[skill descriptions](../README.md#choose-a-skill) instead of inferring a stage from files.

## Get Help with Setup

Start with the [harness guide](harnesses.md) and its linked instructions for
your application. If a skill is missing, check that installation and the
command form first. If a reviewer cannot read its persona or standards, check
the application's read permissions. A Goldfish review requires fresh-context
subagents; without them, stop and use a supported application.

For a usage question the guides do not answer, use
[Discussions Q&A](https://github.com/FikriNasarudin/dspec/discussions/categories/q-a).
For a failure, [open an issue](https://github.com/FikriNasarudin/dspec/issues/new?template=bug_report.yml)
with the application version, DSpec version or commit, command, and error.
Remove secrets and private project content from any logs.

## Drift Detection

To ensure that your design specifications and active codebase remain
synchronized over time, DSpec provides a drift detection skill:

*   **`/dspec-drift-report`**: Scan your design directory and referenced code for
    drift. Any detected divergence should be reconciled. Either update the doc,
    or the code. Human picks which.

We recommend running this once per week. If you have a regular maintenance
rotation, incorporating this as a weekly ritual is useful.

## Bootstrapping Existing Codebases

### Structure

We recommend DSpec project directories look something like this:

```text
path/to/project
├── _agents/                   # (optional, but recommended)
│   └── skills
│       └── <project>_elephant # Custom skill to load project context.
│           └── SKILL.md
└── docs/
    └── designs/               # DSpec design directory
        ├── SITEMAP.md         # An index of design artifacts
        └── FEATURE.md         # A detailed design specification
```

### Bootstrapping

`/dspec-bootstrap <path/to/project>` automatically generates, formats, and
performs a first-pass verification of READMEs across a directory tree to
establish codebase context. Humans should still review this output. It does this
using a bottom-up, recursive summarization process:

1.  **Leaf Directories**: For each leaf directory, generate a `README.md` that
    explains the directory's purpose and documents the function of each file.

2.  **Parent Directories**: Move up the tree recursively, generating parent
    `README.md` files by summarizing the subdirectories' READMEs.

3.  **Root Directory**: Compile the root `README.md` to provide a complete,
    high-level map of the system's architecture.

The structured context hierarchy lets Elephants navigate codebases more easily.
DSpec prefers humans having control of these outputs, which is why this skill
exists. If all of your design artifacts already reference all the code, READMEs
may be unnecessary.

### Project Context Skill (Optional)

You can create a custom `<project>-elephant` skill specifically for your
project. This skill does not need to be complicated. It should tell the LLM
about your project, and give it links to the context you think is most relevant.
That's all.

This skill can be a handy way to give LLMs references to code paths, documents,
and important designs quickly.

As your codebase grows and more design documents are archived, this context
loader allows the Elephant to retrieve relevant architectural history, enabling
more informed design discussions and precise feature implementations.
