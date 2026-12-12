---
name: lift-level-pm-cp
description: Lifts one or more accepted children's science readers from Content/ to higher PM reading levels and saves GH Copilot first drafts to Drafts/. Use when asked to lift, level up or raise readers to a higher PM level.
---

# Lift Level PM - GH Copilot

## Objective

Make the same reader harder to read: keep the topic and core ideas, raise the text to the target PM level, and make the passage longer mostly by expanding the ideas it already has. Produce first drafts without stopping for the user. Check each step and each draft against this aim.

## Input

A list of one or more requests. Each request has:

- **Topic** (required), such as "Electrons".
- **Target PM level** (required).
- **Version suffix** (optional), such as "v2".

For example: "Electrons to 12, Lightning to 10, Gravity to 9 v2."

Start when you have the list. Do not ask questions. If a request cannot be done, skip it and report it at the end.

## Method

Do steps 1–8 for each request, then step 9 once.

1. In `Content/`, find the files named `<Topic> - PM Level <N>.md`. Take the one with the highest number N as the source. Ignore `Drafts/`, including drafts made earlier in the same run. If there is none, skip the request: "no source in Content/".
2. If the target level is missing or not higher than the source level, skip the request and record why.
3. Read the source. List its core ideas and its bold stretch words.
4. Plan the lift:
   - Find the word range for the target level in the length table (Context). Choose a word target inside that range. Reading complexity comes first, and the range is a guide.
   - Fill the extra length by expanding existing ideas: give reasons, examples, and links between ideas.
   - Add one new idea or one new stretch word only if the expanded ideas cannot fill the length well.
5. Write the passage at the target level, following the plan. Put roughly one key idea in each sentence.
6. Write roughly one comprehension question per key idea. Make each one a plain question the child can answer by looking back at the passage. Do not make questions tricky.
7. Verify the draft (see Guidelines and verification). Fix anything that fails.
8. Save to `Drafts/` as `<Topic> - PM Level <target> - cp.md`, where `cp` is the platform code for GH Copilot. If the request has a version suffix, add it after the level and before the platform code: `<Topic> - PM Level <target> <suffix> - cp.md`. Overwrite a file of the same name. Never write to `Content/`.
9. Send the report (see Output).

## Context

- Follow the project's `Agents.md` for all general standards: accuracy, real terminology, Australian English, reader format, and the §9 quality checklist.
- A reader file has a heading (`### <Topic> – PM Level <N>`), one passage, and comprehension questions. The number of questions follows the number of key ideas, which can differ from the 3–5 in `Agents.md`.
- Every reader file must begin with this YAML front matter, before the heading:

  ```yaml
  ---
  date: YYYY-MM-DD
  platform: Copilot
  source: [filename of the immediately preceding source reader]
  ---
  ```

  - Set `date` to the ISO date (`YYYY-MM-DD`) on which the reader is generated or revised.
  - Set `platform` to `Copilot`.
  - Set `source` to the filename of the immediately preceding reader from which this version was derived. For a lift, use the source reader filename from step 1. For a reader created from scratch, use `Original`.
  - When revising an existing reader, replace the old metadata with a new date, the current platform, and the filename of the reader being revised as the source; do not use an earlier reader in the derivation chain.
  - Do not add any other metadata fields. Do not include the front matter in the passage or in any prose count.
- These are first drafts. The user reviews them, refines them with a separate skill, and moves them to `Content/`.
- At a higher PM level, the text gets harder through longer sentences, more clauses joined with words like *because*, *so*, *when* and *which*, less repetition, and more links between ideas. Harder words alone do not make a higher level.
- Work as an experienced early-years teacher who writes levelled readers: build each level from the one before, so a child who read the source meets familiar ideas and words, now in harder text.

Length table (project guidelines, not official PM specifications):

| PM level | Suggested words |
|---|---:|
| 1–3 | 10–30 |
| 4–6 | 25–50 |
| 7–8 | 40–70 |
| 9–10 | 60–90 |
| 11–12 | 75–110 |
| 13–14 | 90–130 |
| 15–18 | 110–180 |

As levels increase, use longer passages and more connected ideas to build reading stamina. Keep the number and complexity of ideas right for the reader.

## Guidelines and verification

Avoid these mistakes:

- **Rewriting instead of lifting.** Do not change the angle on the topic, drop core ideas, or lose stretch words. Keep every item from the step 3 list.
- **Missing the level.** Do not jump several levels, and do not just swap a few words. Change sentence structure and links between ideas to match the target level.
- **Padding.** Do not add adjectives or vague "educational" sentences to reach the word count. Every added sentence must give a reason, an example or a link between ideas. If the passage is complete below the range, leave it short and say why in the report.
- **Too many ideas.** Do not add a new idea at every level. Expand existing ideas first.

Before saving each draft, run these checks yourself:

- Count the passage's words with a shell command, not by estimate. Count the passage only, not the heading or questions. Pass: the count is inside the target range, or the report explains why not.
- Tick off each core idea and stretch word from step 3 against the draft. Pass: all of them are present.
- Check the heading shows the new level, the spelling is Australian, and the `Agents.md` §9 checklist passes.
- Check the YAML front matter is first and contains only `date`, `platform` and `source`, with the correct current date, platform and immediately preceding source filename.

## Output

One draft file in `Drafts/` per completed request, and one report in chat. You are finished when every request is saved or listed as skipped.

<example>
Saved: Drafts/Electrons - PM Level 12 - cp.md
  Source: Content/Electrons - PM Level 10.md
  Passage: 68 → 94 words (range 75–110). Questions: 7.
  Expanded: why electrons move in a wire; added an example of static charge.
  New: none.

Saved: Drafts/Lightning - PM Level 10 - cp.md
  Source: Content/Lightning - PM Level 8.md
  Passage: 55 → 78 words (range 60–90). Questions: 6.
  Expanded: how charge builds up in a cloud.
  New: stretch word **attract**.

Skipped: Gravity to 9 v2 (no source in Content/).
</example>
