---
name: lift-readers-in-parallel-cx
description: Identify one or more reader topics from the user's request and orchestrate parallel lifting to a specified PM reading level using independent reader-lifter subagents.
---

# Lift Readers in Parallel

## Purpose

Orchestrate the lifting of one or more educational readers to a specified higher PM reading level.

The parent agent coordinates the work. Independent `reader-lifter` subagents perform the actual writing.

## Instructions

### 1. Identify the topics

Interpret the user's prompt to determine which topics to process.

The user may specify:
- A single topic.
- A list of topics.
- All available topics.

Treat the identified topics as the complete set of work for this request. Do not add unrelated topics.

### 2. Identify the target reading level

Determine the requested target PM level from the prompt.

If the target level is not specified, ask the user before proceeding.

### 3. Locate the source readers

Reader filenames follow this convention:

`[Topic] - PM Level [Level].txt`

For each topic, identify the available source readers.

Select the highest available PM level that is lower than the requested target level.

If no suitable source reader exists, report the topic and continue with the other topics where possible.

Do not overwrite an existing target-level reader without explicit permission.

### 4. Delegate the work

For each topic with a suitable source reader:

- Spawn one independent `reader-lifter` subagent.
- Provide the subagent with the topic, source file and target PM level.
- Instruct it to use the `lift-level-pm-cx` skill.
- Ensure each subagent handles exactly one topic.

Run all subagents in parallel, not sequentially.

Do not perform the reader-writing task yourself.

### 5. Collect and report results

Wait for all subagents to finish.

Report the results organised by topic, including:
- Completed readers.
- Any topics that could not be processed.
- Any scientific issues or ambiguities identified by the subagents.

Return the complete reader texts or their output file locations, as appropriate.

## Operating principles

- Each topic is an independent unit of work.
- Subagents must not depend on the reasoning or conversation history of other subagents.
- Preserve all source readers.
- Do not silently overwrite existing files.
- Do not claim completion for work that a subagent has not successfully completed.
- Keep orchestration concise and avoid duplicating the detailed instructions contained in `lift-level-pm-cx`.
