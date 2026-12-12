# Electricity - Assessment Summary

## 1. Assessment Coverage

| Platform | Code | Runs found | Files |
|---|---|---|---|
| Codex | `cx` | 3 | `Assessment/Codex/Electricity - cx - Run 01–03.md` |
| GitHub Copilot | `cp` | 3 | `Assessment/Copilot/Electricity - cp - Run 01–03.md` |
| Claude | `cl` | 3 | `Assessment/Claude/Electricity - cl - Run 01–03.md` |

- **Reports included:** 9. All three platforms are represented, with three runs each. No reports were missing or unreadable.
- **Collator:** Claude (`cl`). The same platform also produced and saved the three Claude runs. The collator did not write the content of those runs, but the reader should keep this overlap in mind.

**Limitations:**
- **Passage not reproduced.** The reports do not include the passage, so it cannot be confirmed that every platform assessed exactly the same text under the same conditions. The features each report quotes are consistent across platforms. All nine mention "this movement of charge", "a fan turns using movement" or the final charge/energy sentence, which suggests a common passage.
- **Prompt context.** Claude's assessors received only the passage and the methodology. It is not recorded whether the Codex or Copilot assessors saw any extra context. One example would be the draft file's name, which labels the passage as PM Level 14.
- **Formatting.** Reports differ in format. The Codex reports have no document title and are much shorter. Copilot uses top-level headings. These differences affect how much reasoning can be compared, not the scores.
- **Counting.** Counts differ a little: Claude Run 03 counts 8 sentences, other runs count 7, and word counts range from about 110 to 115. None of these differences changes a conclusion.

## 2. Estimated PM Reading Level

| Run | Best estimate | Plausible range |
|---|---|---|
| cx 01 | 13 | 12–14 |
| cx 02 | 13 | 12–14 |
| cx 03 | 13–14 | 12–15 |
| cp 01 | 23 (stated as 22–24) | 22–24 |
| cp 02 | 20–22 | 18–24 |
| cp 03 | 24–26 | 22–28 |
| cl 01 | 24 | 22–27 |
| cl 02 | 24 | 22–27 |
| cl 03 | 24 | 22–27 |

**Distribution of best estimates:**
- Using range midpoints, the estimates are 13, 13, 13.5, 21, 23, 24, 24, 24 and 25.
- The minimum is 13 and the maximum is 25. Across all stated ranges, the span is PM 12–28.
- The median is 23. It is **not a meaningful summary**, because the distribution is **bimodal**:
  - **Codex** clusters tightly at PM 13–14.
  - **Copilot and Claude** cluster at PM 20–26. These six runs overlap substantially.
  - No run falls between PM 15 and PM 18, and no plausible ranges from the two clusters overlap.

**The basis for the estimates is largely shared.** All three platforms cite the same features:
- the semicolon (S2) and colon (S5), which Codex and Claude cite explicitly;
- multi-clause sentences joined by "because … so" and "while";
- multisyllabic technical vocabulary (*electricity, electrons, conductor, circuit, transfers*).

**The platforms disagree on how heavily to weight these features.**
- Codex treats them as raising an otherwise clear passage to about PM 13. It also says that the short length helps.
- Claude treats the punctuation, reduced relative clauses ("effects caused by…", "the energy transferred by the current") and abstract nouns as typical of upper-level PM texts.
- Copilot describes the sentences as "mostly short and direct" and attributes its high estimate chiefly to vocabulary. It does not mention the semicolon or the colon.

**Interpretation.** The disagreement is about **calibrating the PM scale** for dense expository text, not about what is in the passage. Several assessors note this themselves: cl 03 says "PM levels are not designed for dense expository science text", and cp 02 notes "the lack of a formal text-level measure". The PM estimate is the least reliable result in this collation.

## 3. Linguistic Accessibility

| Platform | Run 01 | Run 02 | Run 03 |
|---|---|---|---|
| Codex | 4 | 4 | 4 |
| Copilot | 3 | 4 | 3 |
| Claude | 4 | 4 | 4 |

**Distribution:** seven runs gave 4 (Difficult) and two gave 3 (Moderately challenging). No run scored 1, 2 or 5.

**Points of agreement:**
- **Vocabulary.** Technical and abstract vocabulary is the main barrier (9/9). Commonly cited words are *electricity, electrons, conductor, circuit, transfers, material, device*.
- **Related terms.** Keeping *charge, current, electrical energy* and *energy* apart across the passage is demanding (9/9). The final sentence is singled out repeatedly.
- **Examples.** The concrete examples (lamp, fan, copper wire, appliances) help (9/9).

**Source of the disagreement (3 vs 4).**
- The two runs that scored 3 (cp 01 and cp 03) judge the **sentence structures** to be "generally straightforward" or "mostly short and direct".
- The runs that scored 4 treat several features as significant barriers in themselves:
  - the semicolon and colon (cx 01, cx 02, cx 03, cl 01, cl 02, cl 03);
  - reduced and passive constructions (cl 01, cl 02, cl 03);
  - the meta-linguistic opening "Electricity describes effects…" (cl 01, cl 02, cl 03).
- The disagreement therefore comes down to whether sentence structure adds to the difficulty or only the vocabulary does.

**Phrasing flagged as unclear.** Four runs (cx 03, cl 01, cl 02, cl 03) flag "a fan turns using movement" as unclear or open to misreading. No Copilot run raises it.

**A tension within platforms.** The relationship between PM estimate and linguistic score is not consistent within each platform.
- Codex pairs its low PM estimate (13) with "Difficult" in every run.
- Copilot pairs high PM estimates (20–26) with "Moderately challenging" in two runs.
- The two measures are therefore not being applied in a coordinated way, which further weakens confidence in the PM figures.

## 4. Conceptual Accessibility

| Platform | Run 01 | Run 02 | Run 03 |
|---|---|---|---|
| Codex | 4 | 4 | 4 |
| Copilot | 4 | 4 | 4 |
| Claude | 4 | 4 | 4 |

**All nine runs scored 4 (Difficult).** This is the strongest agreement in the collation. The reasons given are also closely aligned:
- **Abstraction:** charge, electrons and energy are invisible (9/9).
- **Integration:** about six to nine linked concepts are introduced in one short paragraph.
- **Explanatory support:** everyday examples illustrate outcomes, such as light and movement, but not the mechanism. No analogy or model is offered for charge or energy (cx 03, cp 01, cl 01, cl 02, cl 03 explicitly).

**Concepts most assessors consider challenging**

| Concept or step | Runs identifying it |
|---|---|
| Distinguishing charge (carried by the wire) from energy (transferred to the device) | 9/9 |
| *Electric charge* is used but never explained | cx 02, cx 03, cl 01, cl 02, cl 03; cp 01 and cp 03 by implication |
| Energy changing into "other forms" | cx 01, cx 02, cl 01, cl 02, cl 03, cp 01, cp 03 |

**Concepts identified by only some assessors**

| Concept or step | Runs identifying it |
|---|---|
| The abstract opening definition "Electricity describes effects caused by electric charge" | cl 01, cl 02, cl 03 only |
| Electrons are named but not described as particles or parts of atoms | cl 01, cl 02, cl 03, cp 03 |
| Electrons moving *inside* a solid wire runs against everyday intuition | cl 02 only |
| "Some electrons" hints at an unexplained distinction | cl 01 only |
| The reader must infer that electrons do not themselves become light or motion | cp 03 only |

**Concepts interpreted differently**
- **"When a circuit is complete".**
  - All Claude runs say "circuit" and "complete" are **not explained** and must be inferred.
  - cx 01 states that these ideas "are explained" but may need a diagram.
  - Copilot lists "a circuit is a complete path" as **essential prior knowledge** rather than something the passage teaches.
  - The passage is evidently ambiguous about whether it defines a circuit or assumes the reader knows what one is.
- **How explicit the causal chain is.**
  - cp 02 describes it as "mainly explicit".
  - cl 01 and cl 03 describe the links as "compressed".
  - Several runs say that the electrons-to-charge link in S2 must be inferred.

## 5. Prerequisite Knowledge and Comprehension

### Prerequisite knowledge

| Knowledge | Essential | Helpful only |
|---|---|---|
| Everyday experience of wires and appliances (lamps, fans, fridges) | 9/9 | — |
| A circuit as a complete or closed path | cx 01, cx 02, cp 01, cp 02, cp 03 | cl 02, cl 03, cx 03 (cl 01 lists it as essential) |
| That matter contains tiny particles; what electrons are | cl 01, cl 02, cl 03 | cx 01, cx 02, cx 03, cp 01, cp 03 (not raised by cp 02) |
| What electric charge is | cl 01 | cl 02, cl 03, cx 03, cp 01, cp 03 |
| An everyday sense of energy, or energy changing form | cl 02, cp 01 | most other runs |
| Conductors and insulators; switches | — | widely cited as helpful |

**A systematic platform difference:**
- **Claude** consistently treats **knowledge of particles and electrons as essential**.
- **Codex** consistently treats it as **helpful but not essential**, and **Copilot** mostly does the same.
- **Copilot** places more weight on **prior circuit knowledge** as essential.

These differences appear to feed directly into the overall classifications (see Section 7).

### Comprehension questions

| Level | Common focus | Runs |
|---|---|---|
| Recall | Definition of electric current ("movement of charge") | cx 01, cx 02, cx 03, cl 01 |
| | Why copper is used, or which metal is used | cp 01, cp 02, cl 02, cl 03 |
| | What happens when a circuit is complete | cp 03 |
| Understanding | Why copper is a good conductor (the causal link) | cx 01, cx 02, cl 01, cl 03 |
| | Difference between charge and energy | cx 03, cp 02, cl 02 |
| | How a lamp or fan uses electrical energy | cp 01, cp 03 |
| Application | A new appliance producing heat (heater, toaster, kettle) or movement (toy motor) | cl 01, cl 02, cl 03, cp 03, cx 01 |
| | An incomplete circuit or a closed switch | cx 02, cx 03, cp 02 |
| | A material that blocks electrons | cp 01 |

**Observations:**
- **Recall content.** Assessors largely agree on what should be recalled: the definition of current and the copper/conductor fact.
- **Question levels.** They classify the same question at different levels. "Why is copper used for wires?" appears as **Recall** in three runs (cp 01, cp 02, cl 02) and as **Understanding** in three (cx 01, cx 02, cl 01). The passage states the reason explicitly, so whether this counts as recall or understanding is a matter of interpretation.
- **Application focus.** Application questions split between **energy transfer** (Claude, cp 03, cx 01) and **circuit completeness** (cx 02, cx 03, cp 02). The two groups regard different ideas as the passage's transferable core.
- **What the child must understand.** There is no significant disagreement. Every run treats the charge/energy relationship as the deepest point of understanding.

## 6. Variation Between Assessments

### Within-platform variation

| Platform | PM estimate | Linguistic | Conceptual | Classification | Reasoning |
|---|---|---|---|---|---|
| Codex | Very stable (13–14) | Stable (4) | Stable (4) | Stable (Borderline) | Consistent, but brief |
| Copilot | Variable (centres 21–25; ranges 18–28) | Variable (3, 4, 3) | Stable (4) | Stable (Borderline) | Consistent main obstacle; inconsistent emphasis on sentence structure |
| Claude | Identical (24; 22–27) | Stable (4) | Stable (4) | Stable (Too demanding) | Highly consistent, with near-identical lists of difficulties |

**Interpreting stability.**
- High repeatability from Codex and Claude shows that each platform's judgement is stable for this prompt. It does not show that the judgement is accurate.
- The three Claude runs used the same model and identical prompts. Their near-identical results should be read as **one judgement repeated three times**, not as three independent opinions.
- Copilot's variation in PM estimate (about five levels between centres) is the largest within-platform spread.

### Between-platform variation

**Areas of strong agreement:**
- Conceptual accessibility is Difficult (9/9).
- The main obstacle is the charge/energy distinction (9/9).
- Technical vocabulary is the main linguistic barrier.
- The everyday examples are helpful but do not explain the mechanism.
- The passage is not Accessible (0/9 runs chose that category).

**Areas of significant disagreement:**
1. **PM level.** Codex (13–14) is about ten levels below Copilot and Claude (20–26). This is the largest disagreement and is systematic by platform.
2. **Overall classification.** Codex and Copilot classify the passage as **Borderline** (6/9 runs). Claude classifies it as **Too demanding** (3/9 runs). This is also systematic by platform.
3. **Weight of sentence structure.** Copilot gives less weight to sentence structure as a linguistic barrier than Codex or Claude do.

**Genuine differences versus wording.**
- The classification split is **not** caused by different perceptions of difficulty: every run scored conceptual difficulty at 4. It arises from different **assumptions about the reader and the level of support implied**:
  - Claude assumes the reader lacks prior teaching on particles and electrons, and judges against independent reading.
  - Codex and Copilot accept that the passage could be understood with adult explanation. They therefore place it at the "requires explanation" boundary.
- Claude runs 01 and 03 themselves describe the conceptual dimension as "between borderline and too demanding" and "at the edge of too demanding". The gap between the two groups is therefore narrower than the category labels suggest.
- These platforms may share underlying models or training influences. Their agreement on the main obstacle should not be treated as fully independent confirmation.

## 7. Overall Interpretation

1. **Reading level.**
   - No single PM level is consistently supported.
   - Six of nine runs, from two platforms, place the passage at roughly **PM 20–26**. Codex places it at **PM 12–15**.
   - The assessors observed the same linguistic features but calibrated them very differently, so the estimate should be treated as highly uncertain.
   - The most that can be said is this: most runs judge the language to be well above early-level PM text, and one platform disagrees sharply.

2. **Linguistic accessibility.**
   - The assessments agree on **Difficult (4)**, with a minority view of **Moderately challenging (3)** from Copilot.
   - Agreement is moderately strong. The minority view rests on a different reading of how demanding the sentence structures are, not on a different view of the vocabulary.

3. **Conceptual accessibility.**
   - The assessments agree unanimously on **Difficult (4)**, with closely matching reasons.
   - Confidence is highest on this dimension.

4. **Main obstacles.**
   - The **distinction between charge and energy** is the main obstacle (all runs), especially in the final sentence.
   - Further obstacles:
     - *electric charge* and *electrons* are never defined;
     - the meaning of "complete circuit" is not explained;
     - energy changing into "other forms" is abstract;
     - the language combines technical vocabulary, semicolon and colon structures, and several near-synonymous terms.

5. **Classification and confidence.**

| Dimension | Collated view | Confidence |
|---|---|---|
| Linguistic | Not accessible for independent reading by most six- to eight-year-olds; Borderline to Too demanding | Moderate |
| Conceptual | Difficult; Borderline with adult explanation and prior exposure to electrons and charge, Too demanding without it | Moderate–high on difficulty; moderate on category |
| Overall | **Borderline to Too demanding.** The split is systematic by platform (6 Borderline, 3 Too demanding), and no consensus is forced here. | Moderate |

The judgement that the passage is **not Accessible** without assistance is well supported (9/9). Whether it is Borderline or Too demanding depends mainly on assumptions about the reader's prior knowledge of particles and charge, and on how much adult support is expected. The passage does not settle these questions, so neither do the assessments.

## 8. Key Findings

- **Coverage.** All nine reports were available: three platforms with three runs each.
- **Conceptual difficulty.** All nine runs rate conceptual accessibility 4 (Difficult). This is the most robust result.
- **Main obstacle.** All nine runs identify the charge/energy distinction as the main obstacle. The final sentence ("The wire carries charge, while the energy transferred by the current helps the device work") is the focal point.
- **Linguistic difficulty.** Linguistic accessibility is mostly 4 (Difficult) (7/9). Copilot gives 3 in two runs because it treats the sentence structures as straightforward.
- **PM level.** PM estimates are bimodal and unreliable: Codex gives PM 13–14, while Copilot and Claude give PM 20–26. The platforms cite the same features but calibrate them differently.
- **Classification.** The classification splits by platform: Codex and Copilot say Borderline, Claude says Too demanding. The difference comes from assumptions about essential prior knowledge (electrons and charge) and expected support, not from perceived difficulty.
- **Not Accessible.** No run classifies the passage as Accessible.
- **Repeated features.** Recurring passage-specific concerns are:
  - *charge* is never defined (most runs);
  - "complete circuit" is unexplained, and runs disagree on whether the passage explains it;
  - "a fan turns using movement" may be misread (four runs).
- **Repeatability.** Claude and Codex are highly repeatable, and Copilot is the most variable on PM level and linguistic score. Repeatability within a platform reflects consistency, not accuracy.
