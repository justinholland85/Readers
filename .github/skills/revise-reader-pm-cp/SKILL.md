---
name: revise-reader-pm-cp
description: Revises an existing children's science reader in response to assessment feedback and the user's additional guidance. Use when asked to revise, improve or update a reader in Revisions/.
---

# Revise Reader PM - GH Copilot

## Objective

Revise an existing reader as a genuine, evidence-led improvement. Preserve the topic and learning objectives, retain scientific accuracy, and address both linguistic and conceptual accessibility. Use the latest draft, its matching feedback, and the user's comments to decide what should change.

## Input

The user provides:

- A topic identifier, such as `Electricity_14`.
- Optional comments describing the desired changes or priorities.

Do not ask the user to provide draft or feedback filenames or a revision number.

Example:

`Revise Electricity_14. The reader is too difficult, both conceptually and in terms of its PM reading level. Pay particular attention to explaining the distinction between electrical charge and energy.`

## Find the source material

1. Treat the topic identifier as the folder name under `Revisions/`, for example `Revisions/Electricity_14/`.
2. Find the highest available matching draft and feedback stage numbers:
   - `Draft_<N>.md`
   - `Feedback_<N>.md`
3. Select the highest stage found for each file. The draft and feedback stages must match at the same highest available number.
4. Use `Draft_<N>.md` and `Feedback_<N>.md` together.
5. The next revision stage is `N + 1`.

Apply these rules strictly:

- Never assume the highest number is zero.
- Never silently use an older pair when the latest draft and feedback numbers do not match.
- Report clearly if `Revisions/<Topic>/` is missing.
- Report clearly if `Draft_<N>.md` or `Feedback_<N>.md` is missing.
- Report clearly if the draft and feedback highest numbers differ.
- If the latest pair cannot be identified, stop and do not produce a revision.
- Do not fall back to the original reader or to a draft outside `Revisions/<Topic>/`.

## Method

Read the latest draft and feedback, and follow the user's comments.

1. Identify the topic and current PM level from the draft heading.
2. Read the current draft. List its main learning objectives, core scientific ideas, factual claims and important stretch vocabulary.
3. Read the matching feedback as diagnostic evidence. Do not mechanically implement every suggestion.
4. Use the user's comments to set priorities. Give those priorities more weight than lower-value feedback suggestions.
5. Distinguish conceptual difficulty from linguistic difficulty:
   - If the concept is unclear, explain or structure it more clearly.
   - If the language is too difficult, simplify sentence structure or vocabulary as appropriate.
   - Do not reduce the PM level merely to make a difficult concept seem simpler.
   - Do not strip away scientific accuracy or introduce a misleading analogy.
6. Preserve the intended topic and learning objectives.
7. Use British English and the project's `Agents.md` standards.
8. Make a genuine revision. Expand, reorganise or clarify the explanation where needed rather than changing only a few words.
9. Preserve the reader's format:
   - A heading identifying the topic and PM level.
   - One explanatory passage.
   - Comprehension questions connected to the revised passage.
10. Follow the PM-level methodology in `lift-level-pm-cp`:
   - Use the length table and sentence-complexity guidance as appropriate to the reader's current level.
   - Use longer or shorter sentences and clauses to respond to the stated reading-level issue.
   - Keep technical stretch vocabulary when it is useful and accurate.
   - Keep one key idea reasonably clear in each sentence.
   - Make comprehension questions plain and answerable from the passage.

## Length and level review

Use the current PM level as the starting point. Lower or raise it only where the revision plan and the user's guidance require it.

Use this project length table as a guide:

| PM level | Suggested words |
|---|---:|
| 1–3 | 10–30 |
| 4–6 | 25–50 |
| 7–8 | 40–70 |
| 9–10 | 60–90 |
| 11–12 | 75–110 |
| 13–14 | 90–130 |
| 15–18 | 110–180 |

Count the passage only, not the heading or questions. Do not pad it to reach a range, and do not leave a concept vague merely to shorten it.

## Verification

Before saving, verify:

- The revision addresses the user's priorities.
- Important feedback concerns are addressed where appropriate.
- All core scientific ideas remain accurate.
- Conceptual and linguistic difficulties are treated separately.
- The heading, spelling and vocabulary use British/Australian English.
- The passage is genuine revision, not a small wording change.
- Comprehension questions test ideas in the revised passage.
- The YAML front matter contains only `date`, `platform` and `source`.
- The passage word count is appropriate to the stated PM level.
- The source is the latest matching draft filename, not an earlier draft or original reader.

## Output

Save the revised reader to `Drafts/` using the existing lift-reader PM naming convention:

`<Topic> - PM Level <target> v<N>.md`

In this convention:

- `<Topic>` and `<target>` come from the revised reader.
- `<N>` is the next revision stage (`N + 1`).
- The suffix is based on the existing version-suffix form used by `lift-level-pm-cp`, such as `v2`.
- Use one shared revision chain. Do not add a platform code or create platform-specific revision chains.

At the very top of the file, before the heading, include:

```yaml
---
date: YYYY-MM-DD
platform: Copilot
source: [Filename of the immediately preceding draft]
---
```

Metadata rules:

- Set `date` to the date of generation or revision in ISO format.
- Set `platform` to the name of the platform performing the revision, such as `Codex`, `Copilot` or `Claude`.
- Set `source` to the filename of the latest draft used, such as `Draft_0.md` or `Draft_5.md`, not the revision chain's original reader.
- Do not add any other metadata fields.
- Do not include the YAML front matter in the reader prose or passage word count.

Do not overwrite:

- The source draft.
- The feedback document.
- Any previous revision.
- Any existing output file.

Before saving, check whether the proposed output filename already exists. If it does, do not overwrite it. Report the conflict and ask the user how to proceed.

Do not create or modify assessment reports. Do not automatically run an assessment after the revision.

At the end, report:

- The draft file used.
- The feedback file used.
- The output file saved.

