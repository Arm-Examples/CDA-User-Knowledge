# CDA User Knowledge

[CMSIS Developer Assistant (CDA)](https://marketplace.visualstudio.com/items?itemName=arm.cmsis-developer-assistant) uses a knowledge base built from Markdown files. Compared to classic agent skills the benefits are:

- Different AI agents can use the same guidance.
- CDA loads only what each task needs, keeping the agent's context small.

See [Extending the knowledge base](https://marketplace.visualstudio.com/items?itemName=Arm.cmsis-developer-assistant#extending-the-knowledge-base)
in the CMSIS Developer Assistant README.

## Where to store knowledge entries

User knowledge can be personal and available across your workspaces, or shared
with everyone who works on a specific project.

| Scope | Markdown source folder |
|-------|------------------------|
| Personal, across workspaces | `~/.cmsis/kb/` |
| Shared with the project | `<solution-dir>/.cmsis/kb/` |


## Create a knowledge entry

1. Complete and verify the task on a representative project. Keep the working
   artifact, console output, or other evidence that proves the procedure works.
2. Save the entry as a descriptively named Markdown file in the chosen folder.
   Follow the [knowledge entry format](#knowledge-entry-format).
3. In VS Code, run the command for your chosen folder.
   - **CMSIS Developer Assistant: Build User Knowledge Index** for
     `~/.cmsis/kb/`.
   - **CMSIS Developer Assistant: Build Workspace Knowledge Index** for a
     solution-local `.cmsis/kb/` directory.
4. Run **CMSIS Developer Assistant: Open Knowledge Browser**, find the entry by
   its `id`, and test it on the representative project.
5. Revise the entry until the indexed guidance produces the verified result.
   Change `status` from `draft` to `reviewed` after review.

## Knowledge entry format

A knowledge entry is a Markdown file that begins with YAML front matter.
Put the metadata between two lines containing only `---`. Write the guidance
in Markdown after the closing delimiter.

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Stable, unique unit ID. Start with a lowercase letter or digit. Use lowercase letters, digits, hyphens, underscores, and dots. |
| `type` | Yes | `concept`, `procedure`, `rule`, `pattern`, or `troubleshooting` (see table below). |
| `title` | Yes | One-line title displayed in the Knowledge Browser. |
| `summary` | Yes | Search-result summary of up to 40 words. |
| `status` | Yes | `draft` or `reviewed`. Use `draft` until the guidance has been reviewed. |
| `license` | Recommended | License identifier from the [SPDX License List](https://spdx.org/licenses/), such as `Apache-2.0`. CDA warns if it is missing. |

| `type` | Description | Example |
| --- | --- | --- |
| `concept` | Explain what something is or how it works. | Explain how a CMSIS solution selects a build context. |
| `procedure` | Give the steps to complete and verify a task. | Start an application example and verify its first-boot marker. |
| `rule` | State a requirement or prohibition that applies within a defined scope. | In a project that forbids heap allocation, use static buffers and fixed-size pools. |
| `pattern` | Describe a reusable solution and when to apply it. | Use a CI target matrix to run the same regression checks across supported FVP targets. |
| `troubleshooting` | Start from an observed symptom or diagnostic and explain how to confirm the cause and fix it. | Resolve a missing RTE startup file by refreshing the solution and rebuilding. |

**Example:**

```markdown
---
id: my-guidance.verify-first-boot
type: procedure
title: Verify First Boot
summary: Build and run the active target, then confirm that the application started.
status: draft
license: Apache-2.0
---

# Verify first boot

1. Confirm that `FirstBoot.csolution.yml` is active.
2. Build through CDA's `cmsis_action`. If the build fails, report its
   diagnostics.
3. Run the image and check **CMSIS Run** for the exact line `Hello World`.
   Semihosting is always enabled for this example.
4. Report the active target, build result, and the observed `Hello World`
   output. If the output console is inaccessible, ask for the visible line and
   report output verification as pending.
```

## How to create knowledge units

CDA can help to create knowledge units. Use this two-step approach:

1. Complete the task by prompting CDA on a representative project. Review the result and save the working artifact or other evidence.
2. Ask CDA to turn that work into a reusable knowledge unit. Give it the verified artifact, the destination, and the expected outcome. Have it capture the prerequisites, steps, and a repeatable check.

### Example: capture a GitHub Actions workflow

First, work with CDA to create a GitHub Actions workflow for a representative csolution project. Review the workflow file and a completed run. In our case we create a workflow that runs an application on FVP simulation or just validates the build step for hardware.

Then give CDA a prompt like this:

> Create a reusable CDA knowledge unit for the GitHub Actions workflow at `.cmsis/kb/` in the solution directory.
>
> Use CDA’s active solution. For a solution with several target types, ask whether to cover the selected target or all target types. Use a matrix to cover all targets.
>
> Offer an FVP simulation test for targets that run on FVP. For hardware targets, kkKeep build-only targets in the matrix and skip the simulator step. If expected application output unknown, show a provisional output check and label it as such. Explain how to run an existing test, observe its expected output, and replace the provisional check with an assertion that verifies the result.
>
> Give the workflow read-only repository permissions. Use `build-<solution-name>.yml` for a build-only workflow and `test-<solution-name>.yml` when it runs FVP tests. Include prerequisites, a verification procedure, and the evidence to report.

Use a descriptively named Markdown file. Follow the indexing steps above, find and open the unit by ID in **Open Knowledge Browser**, and try the workflow using the indexed guidance.
