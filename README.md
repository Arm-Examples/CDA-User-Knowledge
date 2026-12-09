[![Test FirstBoot](https://github.com/Arm-Examples/CDA-User-Knowledge/actions/workflows/test-firstboot.yml/badge.svg?branch=main)](https://github.com/Arm-Examples/CDA-User-Knowledge/actions/workflows/test-firstboot.yml)

# CDA User Knowledge

[CMSIS Developer Assistant (CDA)](https://marketplace.visualstudio.com/items?itemName=arm.cmsis-developer-assistant)
uses a knowledge base built from Markdown files.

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

## Index and find an entry

After saving an entry, open the VS Code Command Palette and run the command
for its folder.

- **CMSIS Developer Assistant: Build User Knowledge Index** for
  `~/.cmsis/kb/`.
- **CMSIS Developer Assistant: Build Workspace Knowledge Index** for
  `<solution-dir>/.cmsis/kb/`.

Run **CMSIS Developer Assistant: Open Knowledge Browser** and find the entry
by its ID. These steps require a CDA version that provides the index commands.

## Knowledge entry format

A knowledge entry is a Markdown file that begins with YAML front matter.
Put the metadata between two lines containing only `---`. Write the guidance
in Markdown after the closing delimiter.

| Field | Required | Description |
| --- | --- | --- |
| `id` | Yes | Stable, unique entry ID. Start with a lowercase letter or digit. Use lowercase letters, digits, hyphens, underscores, and dots. |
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

## Try the FirstBoot example

Open the [FirstBoot example](example/README.md) in VS Code and index its
[project knowledge entry](example/.cmsis/kb/verify-first-boot.md). Ask CDA to use it:

> Verify first boot for this project.

The example includes a `Simulator` target. If you have a connected
NUCLEO-F756ZG board, you can also try this prompt:

> Add a target to the FirstBoot solution for my connected NUCLEO-F756ZG board.
> Configure ST-Link for semihosting, then verify first boot.

## Create a knowledge entry with CDA

1. Complete a task with CDA on a representative project. Review the result
   and save a working artifact or other evidence.
2. In the same conversation, ask CDA to turn the verified work into a
   reusable knowledge entry. Give it the evidence, the destination folder,
   and the expected result. Include the prerequisites, steps, and a
   repeatable check.

### Example: capture a GitHub Actions workflow

Use CDA to create a GitHub Actions workflow for a representative CMSIS
solution. Review the workflow and a completed run.

In the same conversation, give CDA a prompt like this:

> Create a reusable CDA knowledge entry for this GitHub Actions workflow. Save
> it in `.cmsis/kb/` in the solution directory.
>
> Use CDA’s active solution. If it has several target types, ask whether to
> cover the selected target or all targets. Use a matrix when testing all targets.
>
> Offer an FVP test for simulator targets. Keep hardware targets in the matrix
> as build-only jobs. If the expected output is unknown, label the output check
> as provisional. Explain how to run the application, observe its output, and
> turn that output into an assertion.
>
> Give the workflow read-only repository permissions. Use
> `build-<solution-name>.yml` for a build-only workflow and
> `test-<solution-name>.yml` for a workflow that runs FVP tests. Include the
> prerequisites, verification steps, and evidence to report.

Give the Markdown file a descriptive name. Follow the
[indexing steps](#index-and-find-an-entry), then test the indexed guidance on
the representative project.

## Related

- [AVH CI Template](https://github.com/Arm-Examples/AVH_CI_Template) for running CMSIS unit tests on an Arm FVP with GitHub Actions.
- [SEGGER RTT with pyOCD](https://github.com/Arm-Examples/SEGGER-RTT) for reading debug output while the target runs.
- [Raspberry Pi GitHub Actions runner](https://github.com/Arm-Examples/.github/blob/main/profile/RPI_GH_Runner.md) for hardware-in-the-loop testing.
