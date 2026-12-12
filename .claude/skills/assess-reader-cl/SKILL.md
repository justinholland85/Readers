---
name: assess-reader-cl
description: Coordinate independent Claude assessments of a supplied reading passage using the existing reader-assessor subagent, then save the individual reports.
---

# Assess Reader - Claude

## Purpose

Coordinate independent assessments of one complete reading passage for Claude.

The skill delegates all assessment work to independent `reader-assessor` subagents. It does not assess or collate the passage itself.

## Inputs

Obtain from the user's prompt:

- **Passage:** The complete text to assess, pasted directly into the prompt.
- **Topic:** A short topic name used in output filenames.
- **Platform code:** Use `cl` for Claude.
- **Iterations:** The number of independent assessments. Default to `3` when omitted.

Ask the user for a missing topic or passage. Do not proceed with guessed source text.

## Execution

1. Read `Assessment/Instructions/Assessment.md`. This is the only shared assessment instruction source.
2. Confirm the topic, platform code `cl`, passage and iteration count.
3. Before starting, check whether every requested output filename exists:
   - `[Topic] - cl - Run 01.md`
   - Continue sequentially with two-digit run numbers through the requested iteration count.
4. If any filename already exists, report the conflict and stop before launching subagents. Never overwrite or replace it.
5. Launch the specified number of independent instances of the existing Claude `reader-assessor` subagent definition at `.claude/agents/reader-assessor.md`.
6. Give every subagent the identical:
   - Complete passage.
   - Location of `Assessment/Instructions/Assessment.md`.
   - Instruction to perform exactly one independent assessment.
   - Instruction to return the complete report in the required Markdown format.
7. Launch subagents concurrently when the Claude execution environment supports parallel subagent calls. When it does not, launch independent instances sequentially and report the limitation.
8. Do not assess the passage or share one subagent's reasoning or result with another.
9. Wait for every launched subagent to finish.

## Platform capability

Claude subagent execution may vary by client:

- Claude Code or an environment with parallel task/tool calls can run the independent assessments concurrently.
- An environment that exposes subagents only for sequential calls must run each independent assessment separately and state that parallel execution was unavailable.
- Do not present sequential execution as parallel execution.
- Do not invent subagent results or claim a report was saved when it was not.

## Output files

Save each completed report separately in `Assessment/Claude/`.

Use the convention:

`[Topic] - cl - Run [NN].md`

Examples:

- `Electricity - cl - Run 01.md`
- `Electricity - cl - Run 02.md`

Use two-digit numbering from `01`.

Before writing any file, verify that its filename does not exist. Never overwrite an existing report. If a conflict is detected after an assessment has completed, save no replacement file and report the conflict.

## Completion report

Report:

- Topic and platform code.
- Passage length or whether the passage was supplied directly.
- Iterations requested.
- Number of reports successfully saved.
- Locations of every created file.
- Every launch or save failure.
- Whether execution was parallel or sequential.

Do not summarise or reconcile the assessment reports. Collation is separate and must not be performed by this skill.
