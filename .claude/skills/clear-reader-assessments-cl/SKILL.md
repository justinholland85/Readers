---
name: clear-reader-assessments-cl
description: Clear reader-assessment run files and collation results from Assessment/, optionally for one topic, after listing them and getting explicit confirmation. Use when asked to clear, reset or delete reader assessments.
disable-model-invocation: true
---

# Clear Reader Assessments - Claude

## Purpose

Clear reader-assessment run files and collation results so that a new assessment experiment can begin.

This skill only deletes files. It does not assess, collate, revise, back up or move anything.

## Inputs

- **Topic (optional):** For example, `Clear the Electricity assessments.`

If no topic is supplied, the scope is every assessment run file and collation result that matches the naming conventions below, across all topics.

## What counts as a clearable file

Identify files by their exact name and location, never by extension alone. Do not assume every Markdown file in these folders can be deleted.

| Role | Folder | Exact filename pattern |
|---|---|---|
| Codex assessment run | `Assessment/Codex/` | `[Topic] - cx - Run [NN].md` |
| Copilot assessment run | `Assessment/Copilot/` | `[Topic] - cp - Run [NN].md` |
| Claude assessment run | `Assessment/Claude/` | `[Topic] - cl - Run [NN].md` |
| Collation result | `Assessment/Results/` | `[Topic] - [cx, cp or cl] - Summary.md` |

Matching rules:

- `[NN]` is exactly two digits.
- The platform code in a run filename must match its folder: `cx` in `Codex/`, `cp` in `Copilot/`, `cl` in `Claude/`.
- Look only at files directly inside these four folders. Do not look in subfolders.
- When a topic is supplied, `[Topic]` must equal it exactly, ignoring letter case only. A topic of `Electricity` does not match `Electricity Circuits` or `Static Electricity`.

## Always protected

Never delete or modify:

- `Assessment/Instructions/`, including `Assessment.md` and `Collation.md`.
- The assessor agent files kept in the platform folders, such as `reader-assessor.md`, `reader-assessor.toml` and `reader-assessor.agent.md`.
- Any skill or agent definition, wherever it is stored.
- Reader drafts, original readers and anything in `Content/`, `Drafts/` or `Revisions/`, including revision feedback documents.
- Anything under `Assessment/Revisions/`, if that folder exists.
- Any subfolder, and any file that does not exactly match a pattern above.

## Ambiguous files

Do not delete a file if its role is unclear. Leave it untouched and list it as **ambiguous** in the summary. Examples:

- A run file whose platform code does not match its folder, such as `Electricity - cl - Run 01.md` in `Assessment/Codex/`.
- A near-match, such as `Electricity - cl - Run 1.md`, `Electricity - cl - Run 01 (copy).md` or `Electricity - cl - Summary v2.md`.
- A file in `Assessment/Results/` that is not a `Summary.md` file.
- When a topic is supplied, a file whose topic resembles it but does not match exactly.

## Execution

1. Determine the topic, if one was supplied.
2. List the contents of `Assessment/Codex/`, `Assessment/Copilot/`, `Assessment/Claude/` and `Assessment/Results/`. Report any folder that is missing. Do not create it.
3. Sort every file into three groups:
   - **To delete:** exact matches within scope.
   - **Ambiguous:** see above.
   - **Untouched:** everything else, including protected files and files for other topics.
4. If nothing is in **To delete**, report that and stop.
5. Present a summary before taking any action:
   - The topic, or "all topics".
   - **To delete**, grouped by folder, with each full path and a count per folder and in total.
   - **Ambiguous**, with each path and the reason.
   - **Untouched**, grouped by folder.
6. Ask the user to confirm the deletion of exactly the listed files, and wait for the reply.
   - Only an explicit, unambiguous yes counts as confirmation.
   - Invoking this skill or naming a topic is not confirmation.
   - A reply that is unclear, partial or asks for changes is not confirmation. If the user narrows the list, present the revised list and ask again.
   - If the user declines, delete nothing and stop.
7. After confirmation, check that each listed file still exists and still matches its pattern. Then delete only those files, one at a time, by exact path.
   - Do not use wildcards, recursive deletion, or delete folders.
   - Do not delete any file that was not in the confirmed list, even if it appeared since.
   - Do not create backups or move files.
8. If a deletion fails, record it and continue with the remaining confirmed files.

## Completion report

Report:

- The topic, or "all topics".
- Every file deleted, grouped by folder.
- Every deletion that failed, with the reason.
- Every ambiguous file, left untouched, with the reason.
- The untouched files that remain in the four folders, including protected files.
- Any missing folders.
