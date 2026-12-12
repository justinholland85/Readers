---
name: assess-reader-cx
description: Coordinate multiple independent assessments of a supplied reading passage using parallel reader-assessor subagents, then save the individual reports.
---

# Assess Reader

## Purpose

Coordinate independent assessments of a supplied reading passage.

The skill delegates all assessment work to independent `reader-assessor` subagents. It does not assess the passage itself.

## Inputs

Obtain from the user's request:

- **Passage:** The complete text to assess, supplied directly in the prompt.
- **Topic:** A short topic name used to identify the assessment outputs.
- **Platform code:** The code identifying the platform running the assessment.
- **Iterations:** The number of independent assessments to perform.

If the iteration count is not specified, default to **3**.

Use these platform codes:

| Platform | Code |
|---|---|
| Claude | `cl` |
| Codex | `cx` |
| Copilot | `cp` |

If the topic or platform code is unclear, ask the user.

## Execution

1. Read `Assessment/Instructions/Assessment.md`.
2. Identify the passage, topic, platform code and iteration count.
3. Spawn the specified number of independent `reader-assessor` subagents.
4. Give every subagent:
   - The identical passage.
   - The location of the shared assessment instructions.
   - An instruction to perform exactly one independent assessment.
5. Run all subagents in parallel.
6. Do not perform an assessment yourself.
7. Do not share the reasoning or results of one subagent with another.
8. Wait for all subagents to complete.

Each subagent must operate independently, without access to the results of other iterations.

## Output files

Save each completed assessment as a separate Markdown file in the appropriate platform directory.

Use this filename convention:

`[Topic] - [PlatformCode] - Run [NN].md`

Examples:

- `Electricity - cx - Run 01.md`
- `Electricity - cx - Run 02.md`
- `Electricity - cx - Run 03.md`

Use two-digit run numbering, starting at `01`.

Output directories:

- Codex: `Assessment/Codex/`
- Claude: `Assessment/Claude/`
- Copilot: `Assessment/Copilot/`

Use the supplied platform code to select the directory.

Do not overwrite existing assessment reports. If a filename already exists, stop and report the conflict rather than silently replacing it.

## Completion report

When all subagents have finished, report:

- Topic assessed.
- Platform code.
- Number of assessments requested.
- Number successfully completed.
- Locations of the resulting files.
- Any failures or issues.

Do not summarise, reconcile or combine the assessment results. Collation is a separate task.

## Operating principles

- Every iteration is an independent assessment.
- All iterations receive identical source material and instructions.
- All iterations run in parallel where supported.
- The subagents perform the assessments; the parent coordinates execution and file management.
- Preserve the original passage and shared assessment instructions.
- Never invent results or claim an assessment completed when it did not.