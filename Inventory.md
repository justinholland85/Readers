# Skills, Instructions and Agents Inventory

## Shared project instructions

| Item | Location | Purpose |
|---|---|---|
| Children's learning reader instructions | [Agents.md](./Agents.md) | Governs the project's educational philosophy, scientific accuracy, PM levels, reader format, British/Australian English and quality checks. |
| Reader assessment methodology | [Assessment/Instructions/Assessment.md](./Assessment/Instructions/Assessment.md) | Defines the independent reader-accessibility assessment process and report format. |
| Reader assessment collation methodology | [Assessment/Instructions/Collation.md](./Assessment/Instructions/Collation.md) | Defines how to collate and analyse existing assessment reports without creating a fresh assessment. |

## Codex

### Skills

| Skill | Location | Purpose |
|---|---|---|
| `assess-reader-cx` | [Skills/assess-reader-cx/SKILL.md](./Skills/assess-reader-cx/SKILL.md) | Coordinates independent assessments and saves individual assessment reports. |
| `clear-reader-assessments-cx` | [Skills/clear-reader-assessments-cx/SKILL.md](./Skills/clear-reader-assessments-cx/SKILL.md) | Lists assessment run files and collation results, optionally for one topic, and deletes them after explicit confirmation. |
| `collate-reader-assessments-cx` | [Skills/collate-reader-assessments-cx/SKILL.md](./Skills/collate-reader-assessments-cx/SKILL.md) | Collates existing Codex, Copilot and Claude assessments for a topic. |
| `lift-level-pm-cx` | [Skills/lift-level-pm-cx/SKILL.md](./Skills/lift-level-pm-cx/SKILL.md) | Lifts readers to a higher PM level and saves Codex first drafts. |
| `lift-readers-in-parallel-cx` | [Skills/lift-readers-in-parallel-cx/SKILL.md](./Skills/lift-readers-in-parallel-cx/SKILL.md) | Identifies reader topics and coordinates parallel lifting subagents. |
| `revise-reader-pm-cx` | [Skills/revise-reader-pm-cx/SKILL.md](./Skills/revise-reader-pm-cx/SKILL.md) | Revises a reader from the latest matching draft and feedback files. |

### Agents

| Agent | Location | Purpose |
|---|---|---|
| `reader-assessor` | [.codex/agents/reader-assessor.toml](./.codex/agents/reader-assessor.toml) | Independently assesses one reading passage using the shared assessment methodology. |
| `reader-lifter` | [.codex/agents/reader-lifter.toml](./.codex/agents/reader-lifter.toml) | Lifts one reader to a specified PM level using the lift-level-pm-cx skill. |

## GitHub Copilot

### Skills

| Skill | Location | Purpose |
|---|---|---|
| `assess-reader-cp` | [.github/skills/assess-reader-cp/SKILL.md](./.github/skills/assess-reader-cp/SKILL.md) | Coordinates independent Copilot assessments and saves individual assessment reports. |
| `clear-reader-assessments-cp` | [.github/skills/clear-reader-assessments-cp/SKILL.md](./.github/skills/clear-reader-assessments-cp/SKILL.md) | Lists assessment run files and collation results, optionally for one topic, and deletes them after explicit confirmation. |
| `collate-reader-assessments-cp` | [.github/skills/collate-reader-assessments-cp/SKILL.md](./.github/skills/collate-reader-assessments-cp/SKILL.md) | Collates existing cross-platform assessment reports. |
| `lift-level-pm-cp` | [.github/skills/lift-level-pm-cp/SKILL.md](./.github/skills/lift-level-pm-cp/SKILL.md) | Lifts readers to a higher PM level and saves GitHub Copilot first drafts. |
| `revise-reader-pm-cp` | [.github/skills/revise-reader-pm-cp/SKILL.md](./.github/skills/revise-reader-pm-cp/SKILL.md) | Revises a reader from the latest matching draft and feedback files. |

### Agents

| Agent | Location | Purpose |
|---|---|---|
| `reader-assessor` | [.github/agents/reader-assessor.agent.md](./.github/agents/reader-assessor.agent.md) | Independently assesses one reading passage using the shared assessment methodology. |

## Claude

### Skills

| Skill | Location | Purpose |
|---|---|---|
| `assess-reader-cl` | [.claude/skills/assess-reader-cl/SKILL.md](./.claude/skills/assess-reader-cl/SKILL.md) | Coordinates independent Claude assessments and saves individual assessment reports. |
| `clear-reader-assessments-cl` | [.claude/skills/clear-reader-assessments-cl/SKILL.md](./.claude/skills/clear-reader-assessments-cl/SKILL.md) | Lists assessment run files and collation results, optionally for one topic, and deletes them after explicit confirmation. Runs only when invoked by the user. |
| `collate-reader-assessments-cl` | [.claude/skills/collate-reader-assessments-cl/SKILL.md](./.claude/skills/collate-reader-assessments-cl/SKILL.md) | Collates existing cross-platform assessment reports. |
| `lift-level-pm-cl` | [.claude/skills/lift-level-pm-cl/SKILL.md](./.claude/skills/lift-level-pm-cl/SKILL.md) | Lifts readers to a higher PM level and saves Claude first drafts. |
| `revise-reader-pm-cl` | [.claude/skills/revise-reader-pm-cl/SKILL.md](./.claude/skills/revise-reader-pm-cl/SKILL.md) | Revises a reader from the latest matching draft and feedback files. |

### Agents

| Agent | Location | Purpose |
|---|---|---|
| `reader-assessor` | [.claude/agents/reader-assessor.md](./.claude/agents/reader-assessor.md) | Independently assesses one reading passage using the shared assessment methodology. |

## Assessor agent reference copies

Copies of each platform's `reader-assessor` definition are kept alongside that platform's assessment runs. They are identical to the live definitions listed above. The platforms load only the live definitions, so changes must be made there and copied here. The `clear-reader-assessments` skills protect these files.

| Platform | Copy | Live definition |
|---|---|---|
| Codex | [Assessment/Codex/reader-assessor.toml](./Assessment/Codex/reader-assessor.toml) | [.codex/agents/reader-assessor.toml](./.codex/agents/reader-assessor.toml) |
| GitHub Copilot | [Assessment/Copilot/reader-assessor.agent.md](./Assessment/Copilot/reader-assessor.agent.md) | [.github/agents/reader-assessor.agent.md](./.github/agents/reader-assessor.agent.md) |
| Claude | [Assessment/Claude/reader-assessor.md](./Assessment/Claude/reader-assessor.md) | [.claude/agents/reader-assessor.md](./.claude/agents/reader-assessor.md) |
