# Electricity - Assessment Summary

## 1. Assessment Coverage

| Platform | Code | Runs found | Files |
|---|---|---|---|
| Codex | `cx` | 3 | `Assessment/Codex/Electricity - cx - Run 01–03.md` |
| GitHub Copilot | `cp` | 3 | `Assessment/Copilot/Electricity - cp - Run 01–03.md` |
| Claude | `cl` | 3 | `Assessment/Claude/Electricity - cl - Run 01–03.md` |

- **Reports included:** 9. All three platforms are represented, with three runs each. No reports were missing or unreadable.
- **Collator:** Claude (`cl`). The same session that launched and saved the three Claude runs also wrote this collation. The collator did not write the content of those runs, but the reader should keep this overlap in mind.

**Limitations:**
- **Passage not reproduced.** None of the reports reproduces the passage. The quotations they use ("A current can only flow when the wires make a full loop…", "The electrons are not used up…", "A fan changes it into movement") are consistent across all nine, which indicates a common text: the 11-sentence passage beginning "Everything around us is made of tiny particles called atoms."
- **Prompt context.** Claude's assessors received only the passage and the methodology. It is not recorded what extra context, if any, the Codex and Copilot assessors saw. One example would be the draft file's name, which labels the passage as PM Level 14. Claude Run 03 refers to "the project's usual four to six sentences", which suggests it read the project instructions.
- **Unequal detail.** The Codex reports are about 2.6–3.1 KB each, the Copilot reports 4.7–5.9 KB and the Claude reports 11.5–12.5 KB. Codex's reasons for its scores are therefore much thinner and harder to compare. More detail should not be read as more accuracy.
- **Counting errors.** Claude Run 02 counts 13 sentences and about 140 words. Claude Runs 01 and 03 count 11 sentences and about 128 words, and the passage has 11 sentences. The miscount is used as supporting evidence in Run 02's PM reasoning but does not appear to drive its conclusion. Codex Run 03 lists *electricity* among the difficult words, but that word does not appear in the passage.

## 2. Estimated PM Reading Level

| Run | Best estimate | Plausible range |
|---|---|---|
| cx 01 | 22 | 20–24 |
| cx 02 | 20 | 18–22 |
| cx 03 | 17 | 15–19 |
| cp 01 | 23 | 22–24 |
| cp 02 | 18–20 | 16–22 |
| cp 03 | 20–21 | 18–22 |
| cl 01 | 17 | 15–19 |
| cl 02 | 18 | 16–20 |
| cl 03 | 17 | 16–19 |

**Distribution** (taking the midpoint where a run gave a span as its best estimate): 17, 17, 17, 18, 19, 20, 20.5, 22, 23.

- **Minimum and maximum:** 17 and 23. The stated plausible ranges cover PM 15–24.
- **Median:** about PM 19.
- **Most common estimate:** PM 17 (three runs: cx 03, cl 01, cl 03).
- **Range shared by every run:** none. cp 01 (22–24) does not overlap with cx 03, cl 01 or cl 03 (upper limits of 19). The span supported by most runs is roughly **PM 17–20**.

**Within platforms:**
- **Claude** is the tightest: best estimates of 17–18 and closely matching ranges.
- **Copilot** varies moderately: from 19 to 23. Its estimates are higher than the other platforms', and none falls below 18.
- **Codex** varies the most: 17, 20 and 22. Its three runs barely overlap. With so little reasoning in the reports, it is not clear what drives the spread.

**Between platforms:** Copilot sits highest (median about 20.5), Claude lowest (17), and Codex spans both. The Claude–Copilot gap is the only systematic difference.

**Shared basis for the estimates:** Every run names the same factors: the bolded technical vocabulary (*electrons, electric charge, electric current, conductor, circuit*), the 21-word "full loop" sentence, and short, mostly direct sentences that keep the level down. The difference lies in how much weight each run gives the stretch vocabulary:
- Claude Runs 02 and 03 say that without the bolded terms the rest of the text sits at about PM 15–17.
- Copilot Run 01 says the "conceptual density and technical vocabulary" place it at PM 22–24. This mixes conceptual load into a linguistic estimate, which the methodology tells assessors to avoid.

**What this suggests:** The estimate is uncertain to within about ±3 levels, and the platforms do not agree on a single level. No run supports the PM 14 in the draft's filename: the lowest stated lower bound is PM 15.

## 3. Linguistic Accessibility

| Platform | Run 01 | Run 02 | Run 03 |
|---|---|---|---|
| Codex | 3 | 3 | 3 |
| Copilot | 3 | 3 | 3 |
| Claude | 3 | 3 | 3 |

**Agreement:** All nine runs give **3 – Moderately challenging**. Claude Run 01 adds that the score is closer to 4 for a 6-year-old and closer to 2–3 for a confident 8-year-old. This is the strongest agreement anywhere in the data set.

**Reasons given in common:**
- **Hard words to decode.** All nine name the multisyllabic technical words as the main barrier. *Circuit* is singled out for its irregular spelling (Claude Runs 01 and 03).
- **What helps.** Most runs credit the "…called X" definitions and the concrete everyday words (wire, lamp, battery, fan).
- **Hardest sentence.** The "full loop" sentence is named as the most demanding in seven runs (all Codex except cx 02, all Copilot, Claude Runs 02 and 03).
- **Vocabulary load.** Several runs say that a new term appears every sentence or two, so remembering which word means what becomes a problem (cx 02, cx 03, cp 01, cp 03, all Claude).

**Raised by only some runs:**
- **The "it" in the last sentence.** "it" in "A fan changes it into movement" could be misread as the lamp or the current rather than energy. All three Claude runs raise this; no other run does.
- **Length and lack of breaks.** One unbroken paragraph adds to the load (all Claude; cx 02 calls the passage "fairly long").
- **Unbolded general words.** Words such as *contain, amount, instead* add difficulty (Claude Run 01, Copilot Run 01).

The scores are identical. The reasons differ only in how many features each report finds, not in direction.

## 4. Conceptual Accessibility

| Platform | Run 01 | Run 02 | Run 03 |
|---|---|---|---|
| Codex | 3 | 4 | 4 |
| Copilot | 4 | 4 | 4 |
| Claude | 4 | 4 | 4 |

**Agreement:** Eight runs give **4 – Difficult**. Codex Run 01 gives 3, but it names the same hard steps as the others, so the gap reflects a different threshold rather than a different reading.

**Obstacles most runs agree on:**

| Obstacle | Runs naming it |
|---|---|
| Telling apart electrons, current and the energy delivered ("not used up… Instead, the current carries energy") | 9/9. It is named as the single biggest obstacle in 8 runs; cp 03 frames it more broadly as integrating several unseen processes. |
| Atoms, electrons and charge cannot be seen | 9/9 |
| A long chain of linked steps to hold in mind | 9/9 (described explicitly by cp 03 and all Claude runs) |
| The complete-loop condition | 8/9 (all except cp 03, which lists it as a step rather than a difficulty) |

**Obstacles named by only some runs:**
- **Electric charge is named but never explained:** all Claude runs, cx 02 ("what charge is") and cp 01.
- **The text never says why a full loop is needed:** cx 01, cl 02, cl 03.
- **The battery's role is never stated:** cl 02, cl 03.
- **Energy is never defined:** all Claude runs and cp 03 ("energy can take different forms").
- **The fan has to be inferred to be in a circuit too:** all Claude runs.

**Interpreted differently:**
- **"The electrons are not used up."** Copilot Runs 01 and 02 read this as usefully correcting a common misconception. Claude Runs 01 and 02 note that it answers a misconception the child may never have formed, so it may raise a puzzle rather than settle one. This is a difference in assumptions about what children already believe, and it may reflect a real ambiguity in how the sentence will land.
- **The flow of charge.** Copilot Run 02 says the child must understand that the current is the flow of charge "rather than electrons themselves being 'the current'". The other runs treat "electrons moving" and "flow of charge" as the same thing to be linked. Copilot Run 02's distinction is finer than the passage itself draws.
- **Explanatory support.** Most runs say the lamp, fan and copper wire are helpful concrete anchors. Copilot Run 03 also says the passage gives no pictures or physical demonstrations. That is a comment on format rather than text, and it partly explains why Copilot Run 03 says independent understanding needs "substantial support".

## 5. Prerequisite Knowledge and Comprehension

### Prerequisite knowledge

| Knowledge | Essential | Helpful | Not mentioned |
|---|---|---|---|
| Everyday familiarity with batteries, wires, lamps and fans | 8 | 1 (cx 01) | 0 |
| Idea of a loop or complete path | 8 | 1 (cx 01) | 0 |
| Things can be too small to see, or made of tiny parts | 4 (cp 02, all Claude) | 4 (cx 02, cx 03, cp 01, cp 03) | 1 (cx 01) |
| Experience of a simple battery-and-bulb circuit | 1 (cp 02, as experience of a broken circuit) | 8 | 0 |
| Some informal sense of energy | 1 (cp 01, the word) | 6 | 2 |
| Copper or metal as a material | 1 (cl 03) | 4 | 4 |
| Electrical sense of the word *charge* | 0 | 3 (cp 02, cl 01, cl 02) | 6 |
| Cause-and-effect language (*because, when, instead*) | 2 (cp 01, cp 02) | 0 | 7 |

The main split is over whether the idea of things too small to see is essential or helpful. Codex Run 01 holds a different view from everyone else: it says no specialist knowledge is essential because the passage defines its own terms.

### Comprehension questions

| Type | What the questions target |
|---|---|
| Recall | Copper (cx 02, cx 03, cp 02, cp 03); electric current (cx 01, cl 02); circuit (cl 01, cl 03); full loop needed (cp 01) |
| Understanding | Why a full loop is needed (cx 01–03, cp 02, cp 03); electrons versus energy (cp 01, cl 01); why a lamp goes out if a wire is not joined (cl 02); why copper is used (cl 03) |
| Application | A broken or disconnected circuit (8/9); whether electrons are used up in a torch (cl 02) |

**The notable mismatch:** Almost every run calls the electrons-versus-energy distinction the hardest idea, but only three runs test it (cp 01, cl 01, cl 02). Most questions test the complete-loop rule twice, once as understanding and once as application. The questions therefore lean towards the idea assessors find easiest to teach, rather than the one they consider the central obstacle.

## 6. Variation Between Assessments

**Within platforms:**
- **Codex:** Linguistic scores are stable. Conceptual scores vary a little (3, 4, 4). PM estimates vary a lot (17–22). Its explanations are consistent in content but too brief to show why its PM estimates move.
- **Copilot:** Scores are fully stable. PM estimates vary moderately (19–23), always at the high end. Run 01 is the outlier, partly because it reasons from conceptual density.
- **Claude:** Scores are fully stable, PM estimates are tight (17–18), and the obstacles named are highly consistent, including small points such as the "it" reference and the battery's unstated role. The consistency may partly reflect identical prompting from one session, not only stable judgement.

**Between platforms:**
- **Overall conclusions** are the same: Borderline, with language easier than concepts.
- **PM level** is where the platforms really differ: Copilot is about 3 levels above Claude. This is a difference in calibration, not in which features each platform notices.
- **Scores:** the platforms differ less on linguistic scores (none) than on conceptual scores (one Codex run).
- **Sources of difficulty** largely match. The Claude-only points (the pronoun, the battery's role, the fan inference, the paragraph length) are extra detail, not contradictions.

**Areas of strong agreement:** the linguistic score of 3; the conceptual score of 4; electrons, current and energy as the main obstacle; the overall Borderline classification; the value of the "…called X" definitions.

**Areas of significant disagreement:** the PM level (17 against 23); whether "not used up" helps or puzzles a young reader; whether familiarity with tiny particles is essential.

## 7. Overall Interpretation

1. **Reading level.** The range best supported is **PM 17–20**, with a median of about 19. The assessments do not support a single level. They consistently place the passage well above PM 14.
2. **Linguistic accessibility: Borderline.** All nine runs agree on "moderately challenging". The passage suits a fluent reader at the upper end of the 6–8 range. Younger readers would need help mainly with the technical words, the "full loop" sentence and the length of the passage.
3. **Conceptual accessibility: Borderline, leaning towards too demanding for the younger end of the range.** Eight of nine runs give 4. The first half (atoms, electrons, moving charge, conductors) is generally judged manageable with support. The second half (circuits, electrons not used up, energy transfer) is judged likely to be decoded without being understood unless an adult explains it or the child sees a demonstration.
4. **Main obstacles.**
   - The distinction between electrons moving round the circuit and energy being delivered to the lamp, which every run names.
   - Charge and energy are named but not defined.
   - The long chain of linked steps.
   - The complete-loop rule, which is stated without a reason.
5. **Confidence.**
   - **High** that the passage is Borderline, with the language easier than the concepts. The categorical judgements are consistent within and across platforms.
   - **Moderate** about the main obstacle. It is unanimous, but the platforms may share underlying assumptions.
   - **Low** about any specific PM level. Estimates spread across six levels, and two platforms show visible variation from run to run.

## 8. Key Findings

- All 9 reports (3 per platform) classify the passage as **Borderline**.
- **Linguistic accessibility:** 3 in all 9 runs. **Conceptual accessibility:** 4 in 8 runs and 3 in 1 (cx 01).
- **PM estimates** range from 17 to 23 (median about 19). Copilot runs about 3 levels above Claude. Codex varies by 5 levels between its own runs. No run supports PM 14.
- **Biggest obstacle (unanimous):** telling apart the electrons, which go round and are not used up, from the energy the current delivers.
- Charge and energy are used but never explained. This is noted by all Claude runs and by some Codex and Copilot runs.
- The comprehension questions mostly test the complete-loop rule. Only 3 of 9 test the electrons-versus-energy distinction that the reports themselves call central.
- Interpretations differ on whether "The electrons are not used up" corrects a misconception or introduces a new puzzle for a child who held none.
- **Limitations:** the Codex reports give little reasoning; Claude Run 02 miscounts the sentences; the platforms may share underlying models; and the Claude runs and this collation came from the same session.
