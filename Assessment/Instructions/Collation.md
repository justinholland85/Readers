# Reader Assessment Collation

## Purpose

Collate and analyse a collection of independent assessments of the same reading passage.

Assessments may come from multiple AI platforms, with multiple independent runs conducted by each platform.

The purpose is to:
- Identify areas of agreement and disagreement.
- Examine variation between repeated runs from the same platform.
- Examine variation between different platforms.
- Produce an overall interpretation of the passage's linguistic and conceptual accessibility.
- Make the uncertainty and limitations of the results visible.

This is an analysis of existing assessments, not a new assessment of the passage.

## General principles

- Treat every assessment report as an independent result.
- Do not modify or rewrite the original assessment reports.
- Do not perform a fresh assessment of the passage.
- Do not assume that agreement necessarily indicates correctness.
- Do not conceal disagreement by presenting only averages or consensus.
- Distinguish observed results from your interpretation of them.
- Do not manufacture precision or statistical significance.
- Clearly identify missing reports and limitations in the available evidence.

Repeated runs from the same platform are useful for examining the consistency of that platform's judgement. They should not be treated as independent expert opinions.

Different platforms may share similar underlying models or training influences. Do not assume that agreement between platforms represents fully independent confirmation.

## 1. Identify the assessment reports

Identify all available assessment reports for the requested topic.

Reports are expected to be located in:

- `Assessment/Codex/`
- `Assessment/Copilot/`
- `Assessment/Claude/`

Use the filename convention:

`[Topic] - [PlatformCode] - Run [NN].md`

Platform codes:

| Platform | Code |
|---|---|
| Claude | `cl` |
| Codex | `cx` |
| GitHub Copilot | `cp` |

Include all available runs for the requested topic unless the user specifies otherwise.

If no topic is specified:
- Identify the topics for which assessment reports are available.
- Ask the user which topic they want to collate.

If reports are missing from one or more platforms:
- Proceed using the available reports.
- Explicitly identify which platforms are missing.
- Do not imply that all platforms were represented.

If no assessment reports can be found, do not attempt to produce a collation.

## 2. Platform identification and output filename

Identify the AI platform performing the collation and use its corresponding platform code:

| Platform | Code |
|---|---|
| Claude | `cl` |
| Codex | `cx` |
| GitHub Copilot | `cp` |

Save the summary using this filename convention:

`[Topic] - [PlatformCode] - Summary.md`

Examples:

- `Electricity - cl - Summary.md`
- `Electricity - cx - Summary.md`
- `Electricity - cp - Summary.md`

If the platform cannot be identified with confidence, ask the user rather than guessing.

Save the report in:

`Assessment/Results/`

Do not overwrite an existing summary without first alerting the user and obtaining permission.

## 3. Examine the estimated PM reading levels

Compare the estimated PM reading levels across all reports.

Consider:
- The range of estimates.
- The most common estimates.
- The degree of agreement within each platform.
- The degree of agreement between platforms.
- Whether assessors identify similar linguistic features as the basis for their estimates.

Do not simply average PM levels and present the result as a definitive reading level.

Where useful, report:
- Minimum and maximum estimates.
- Median estimate.
- The distribution of estimates.
- Any systematic differences between platforms.

Explain what the variation suggests about the reliability of the estimate.

Remember that PM levels are approximate indicators of linguistic reading difficulty, not measures of conceptual understanding or chronological age.

## 4. Examine linguistic accessibility

Compare the linguistic accessibility scores, using the original 1–5 scale.

Consider:
- The distribution of scores across all runs.
- Variation within each platform.
- Differences between platforms.
- The reasons given for higher or lower scores.

Identify whether assessors broadly agree about the difficulty of the vocabulary, sentence structures and overall language.

Where there is disagreement, identify the specific linguistic features that appear to have caused it.

Do not treat a numerical score as more informative than the reasoning supporting it.

## 5. Examine conceptual accessibility

Compare the conceptual accessibility scores, using the original 1–5 scale.

Consider:
- The distribution of scores across all runs.
- Variation within each platform.
- Differences between platforms.
- The reasons given for higher or lower scores.

Pay particular attention to differences in how assessors interpret:
- Concept familiarity.
- Required prerequisite knowledge.
- Abstraction.
- Reasoning complexity.
- Causal relationships.
- Integration of multiple ideas.
- The amount of inference required.
- The effectiveness of explanatory support.

Identify the particular concepts or reasoning steps that repeatedly appear as potential obstacles.

Distinguish between:
- Concepts that most assessors consider challenging.
- Concepts identified as challenging by only some assessors.
- Concepts that appear to be interpreted differently by different assessors.

This distinction is important: disagreement may reflect genuine ambiguity in the passage, differences in assumptions about a child's background knowledge, or differences in assessor judgement.

## 6. Compare prerequisite knowledge and comprehension

Compare the prerequisite knowledge identified by the assessors.

Identify:
- Knowledge consistently considered essential.
- Knowledge frequently identified as helpful but not essential.
- Knowledge requirements identified by only a small number of assessors.

Compare the comprehension questions, paying attention to whether assessors identify similar:
- Explicit information that a child should recall.
- Relationships or explanations that a child should understand.
- Opportunities to apply the ideas to a new situation.

Identify any significant differences in how assessors interpret what a child would need to understand.

## 7. Examine within-platform variation

For each platform, examine how consistent its repeated assessments are.

Consider:
- Whether PM estimates vary between runs.
- Whether linguistic accessibility scores vary.
- Whether conceptual accessibility scores vary.
- Whether the explanations and identified difficulties are consistent.

Identify areas where a platform produces stable judgements and areas where its judgements are variable.

Do not interpret small differences between numerical scores as necessarily meaningful.

The purpose is to understand the repeatability of the platform's assessment, not to rank platforms by performance.

## 8. Examine between-platform variation

Compare the results produced by Codex, Copilot and Claude.

Consider:
- Whether platforms reach similar overall conclusions.
- Whether one platform consistently gives higher or lower estimates.
- Whether platforms differ more in linguistic or conceptual accessibility.
- Whether they identify the same sources of difficulty.
- Whether differences appear to arise from different interpretations of the passage or different assumptions about the intended reader.

Distinguish between genuine differences in assessment and differences that are merely matters of wording or presentation.

Do not assume that a platform producing more detailed explanations is necessarily producing a more accurate assessment.

## 9. Overall interpretation

Provide an overall interpretation of the available assessments.

Address:

1. **Reading level:** What PM reading level or range is most consistently supported?
2. **Linguistic accessibility:** How accessible is the language, and how consistent are the assessments?
3. **Conceptual accessibility:** How accessible are the ideas and reasoning, and how consistent are the assessments?
4. **Main obstacles:** Which concepts, reasoning steps or language features are most likely to challenge a young reader?
5. **Confidence:** How much confidence should be placed in the overall judgement, given the variation observed?

Use the original assessment categories:

- Accessible
- Borderline
- Too demanding

You may distinguish between linguistic and conceptual accessibility when presenting the overall conclusion.

Do not force a consensus where one does not exist.

## 10. Output format

Produce a Markdown report using the following structure:

# [Topic] - Assessment Summary

## 1. Assessment Coverage

Identify:
- Number of reports included.
- Number of runs from each platform.
- Any missing platforms or reports.
- Any other limitations affecting the analysis.

## 2. Estimated PM Reading Level

Summarise the range and distribution of estimates, including within-platform and between-platform variation.

## 3. Linguistic Accessibility

Summarise the scores, degree of agreement and main reasons for the assessments.

## 4. Conceptual Accessibility

Summarise the scores, degree of agreement and main reasons for the assessments.

## 5. Prerequisite Knowledge and Comprehension

Identify the main prerequisite knowledge and any recurring differences in the comprehension assessments.

## 6. Variation Between Assessments

Discuss:
- Within-platform variation.
- Between-platform variation.
- Areas of strong agreement.
- Areas of significant disagreement.

## 7. Overall Interpretation

Provide an overall judgement of the passage's suitability for a child approximately six to eight years old.

Distinguish linguistic accessibility from conceptual accessibility and explain the degree of confidence that can be placed in the conclusion.

## 8. Key Findings

Provide a concise list of the most important findings.

## Reporting style

- Be analytical rather than merely descriptive.
- Use tables where they make comparisons easier.
- Refer to specific assessment findings when explaining conclusions.
- Avoid repeating the same information in multiple sections.
- Be concise, but provide enough detail to make the analysis independently reviewable.
- Use British English.

## Important limitations

These assessments are informed judgements, not validated measurements of an individual child's reading ability or comprehension.

Repeated runs reveal variation in a platform's output; they do not establish the true reading level.

Agreement between platforms does not establish correctness, particularly where the platforms may share underlying models or assumptions.

The collation should make the evidence and its limitations clearer, not create an artificial impression of statistical certainty.