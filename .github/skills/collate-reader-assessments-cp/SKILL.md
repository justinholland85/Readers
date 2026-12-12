---
name: collate-reader-assessments-cp
description: Collate existing Codex, Copilot and Claude reader-assessment reports for one topic using the shared collation methodology.
---

# Collate Reader Assessments - GitHub Copilot

## Purpose

Collate existing independent reader-assessment reports. This skill performs no new assessment and creates no subagents.

## Inputs

- **Topic:** A topic name supplied by the user.

If no topic is supplied:

1. Identify available topics from assessment filenames in `Assessment/Codex/`, `Assessment/Copilot/` and `Assessment/Claude/`.
2. Ask the user which topic to collate.
3. Do not select an arbitrary topic or report.

## Execution

1. Read and follow `Assessment/Instructions/Collation.md` as the single source of truth.
2. Identify the platform as GitHub Copilot and use platform code `cp`.
3. Locate all available assessment reports matching `[Topic] - [PlatformCode] - Run [NN].md` for the requested topic across:
   - `Assessment/Codex/`
   - `Assessment/Copilot/`
   - `Assessment/Claude/`
4. Read only accessible reports. If a report cannot be read, record the failure and limitation.
5. Follow `Assessment/Instructions/Collation.md` to analyse coverage, estimates, linguistic and conceptual accessibility, prerequisite knowledge, comprehension questions, within-platform variation, between-platform variation and overall interpretation.
6. Do not modify individual reports.
7. Do not perform a fresh passage assessment.
8. Do not invent missing reports or findings.

## Missing reports

Follow `Assessment/Instructions/Collation.md` for incomplete coverage.

- Proceed with available reports.
- Explicitly identify missing platforms and runs.
- If no assessment reports are found, do not produce a collation.

## Output file

Save the completed Markdown summary in `Assessment/Results/` using:

`[Topic] - cp - Summary.md`

Before writing:

- Check whether the summary filename already exists.
- If it exists, alert the user and obtain permission before overwriting.
- Never overwrite without explicit permission.

Use the report structure specified in `Assessment/Instructions/Collation.md`.

## Completion

Report the topic, number and locations of reports analysed, missing coverage, the result filename and any file-access failures.
