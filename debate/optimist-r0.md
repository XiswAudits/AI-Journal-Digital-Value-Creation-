# Optimist – Round 0 (independent)

| Field | Value |
|---|---|
| Agent | Optimist (constructive referee) – Appendix D Section II, high end of Section IV ranges |
| Round | 0 – independent; no Critic file was read |
| Date | 2026-12-14 (Europe/Amsterdam) |
| Sources used | Paper full text (printed pages); `literature/references.md`, `literature/synthesis.md`, `literature/course-links.md`; Appendix D form (syllabus) |
| Note | Argument material for Santiago's own review. **Not** review prose. Page numbers = printed pages. Digest entries are mostly **abstract-based** (no full text read) – marked where relied on. |

---

## 1. Candidate strengths, ranked

Format: `ID | claim | evidence: paper + digest | strength | what would falsify it`

### ★ KEY – O1 | Split-sample AI vs BI design with randomized assignment and identical attribute structures isolates the *technology context* as the source of preference differences.
- **Claim line:** O1 | Random assignment to AI or BI scenarios with identical attributes and levels makes the contrast between the two preference structures the paper's core, internally controlled comparison | evidence: pp. 2, 4-6; Kohli & Devaraj (digest, abstract) | strength: medium-high | falsified if: the two arms differ systematically on respondent characteristics (no balance check, p. 15) or if respondents did not perceive AI and BI as different technologies (no manipulation check reported).
- **Paper evidence:**
  - p. 2: "participants were randomly assigned to evaluate either AI or BI investment scenarios with identical attribute structures."
  - p. 4-5: two questionnaire versions; randomization "using Qualtrics' built-in randomization function" (p. 6).
  - p. 6: BI chosen as reference because it is "mature, well-established" and its value, risk and cost are "comparatively more transparent".
  - p. 6: each group got a definition of its technology and was asked whether it was familiar or the definition helped; p. 7: "almost all respondents reported being familiar with the technologies."
- **Why a journal reader values it:**
  - Without a reference technology, a single AI sample could only show which attributes matter, not whether AI is evaluated *differently*. The design makes "different value logic" (p. 12-13) a comparative claim rather than a description.
  - The resulting contrast is large and directionally coherent: cost β = +.148 (p = .019) for AI vs −.285 (p < .001) for BI; success probability β = .585 (p = .097) for AI vs 2.267 (p < .001) for BI (Tables 4-5, pp. 9-10).
  - The BI arm behaves as conventional cost–benefit logic would predict (cost negative, success probability the strongest predictor, p. 10) – a built-in plausibility check that the task elicits meaningful choices.
- **Literature:**
  - Bogodistov & Ostern (2019, references.md, abstract-based): IS precedent for a DCE on digital-project trade-offs, but it studies one technology type; the AI-vs-BI split adds a comparative angle.
  - Kohli & Devaraj (2004, references.md, abstract-based): used by the paper (p. 4) to justify judging AI and BI on "the same generic investment dimensions". The digest notes this support is not obvious; the Optimist only uses it as the paper's own rationale.
- **Make more of it:**
  - Report the missing balance check across arms (acknowledged p. 15) and the familiarity question results; both are cheap and would protect O1.
  - Position the design explicitly against Bogodistov & Ostern (2019) as the closest IS DCE precedent and against Queiroz et al. (2024) as the closest AI-appraisal theory (O3).
  - State the AI-vs-BI difference as the contribution, and be careful that it rests on separate models (p. 15 admits no pooled technology × attribute test).

### ★ KEY – O2 | The discussion treats non-supportive results as informative and proposes a coherent "architecture-first / reversibility" account instead of forcing support for the hypotheses.
- **Claim line:** O2 | Rather than over-claiming, the paper reports H1 as weak and non-conclusive, H2 as partial and H3 as unsupported, and reframes the results as a risk-mitigation (hedging) logic centred on modularity and adaptability | evidence: pp. 11, 13-14 | strength: medium | falsified if: the reversibility/hedging account is presented as a tested finding rather than an interpretation.
- **Paper evidence:**
  - p. 11: H1 interaction "positive and marginally significant (β = 1.428 … p = .075), providing weak, non-conclusive support"; H3 interaction "non-significant and negative (β = -.664 … p = .203), indicating no support".
  - p. 11: expected impact "contradicts Hypothesis 1".
  - p. 13: "An alternative interpretation emerges … because they offer greater control and flexibility under conditions of high technological uncertainty"; "the perceived reversibility that architectural characteristics afford".
  - p. 14: "architectural robustness serves as a hedge against uncertainty rather than as a vehicle for capturing opportunity".
  - p. 13-14 (Theoretical Contributions): the success-probability null is read through ambiguity rather than risk-seeking: "success probability loses statistical significance altogether in the AI model".
  - p. 4: the ambiguity alternative was set up *before* the results, as a competing account for H3 – so the ambiguity reading is not purely post hoc.
- **Why a journal reader values it:**
  - Intellectual honesty about hypothesis outcomes is a quality signal for a referee.
  - The hedge interpretation links a null (impact) and a positive result (modularity/adaptability) into one account; it is a testable proposition for future work.
- **Literature:**
  - Camerer & Weber (1992, references.md, abstract-based): ambiguity aversion = people prefer bets on events they know more about. Supports treating ambiguity as distinct from risk.
  - Raisch & Krakowski (2021, references.md appendix, abstract-based; cited p. 2 but missing from list): autonomy vs augmentation are interdependent – plausible reason autonomy levels did not behave monotonically for AI (Table 4, p. 9).
  - Course link (titles only, course-links.md): Carr (2003) and Barney & Reeves (2024) question strategic advantage from IT/AI itself – a possible lens for why *expected impact* did not drive choices. Not verified against the readings.
- **Make more of it:**
  - Label the hedge account clearly as an interpretation and propose a design that would separate it from alternatives the paper itself lists (cost as commitment signal p. 13-14; AI hype / FOMO p. 15).
  - Move the ambiguity account's limitation into view: the DCE states numeric probabilities, so ambiguity is not manipulated (digest hook, Camerer & Weber / Ellsberg).

### ★ KEY – O3 | The paper brings empirical, trade-off-based evidence to a question that the closest prior AI-appraisal work treats conceptually.
- **Claim line:** O3 | By estimating attribute weights and willingness-to-trade for AI investment choices, the study adds empirical evidence on *which* attributes drive AI investment preferences, a question Queiroz et al. (2024) approach with conceptual propositions | evidence: pp. 2, 11-13, 14; Queiroz 2024, Bogodistov & Ostern 2019 (references.md, abstract-based) | strength: medium | falsified if: Queiroz et al. or other prior work already provides comparable empirical trade-off estimates (not checkable from abstracts).
- **Paper evidence:**
  - p. 2, RQ: "Which investment attributes most influence managerial preferences when allocating resources to AI technologies?"
  - p. 13: Queiroz et al. (2024) "indicate that managerial appraisal of AI investments involves careful evaluation of potential risks and uncertainties".
  - pp. 11-12: willingness-to-trade metric, following Bogodistov & Ostern (2019) and Hiligsmann et al. (2014).
  - p. 14: "we introduce architectural characteristics (modularity and adaptability) as core evaluative criteria".
- **Literature:**
  - Queiroz et al. (2024, references.md, abstract-based): conceptual classification along *action autonomy* and *learning autonomy*, propositions on delegation preferences; sets an agenda for AI investment appraisal. Digest hook: the paper's results could be framed as an empirical test of such propositions.
  - Bogodistov & Ostern (2019, abstract-based): DCE + WTT on digitization projects with indirect costs – methodological precedent in IS.
- **Make more of it:**
  - Bring Queiroz et al. into the literature review and hypothesis development (it appears only on p. 13) and state which of their propositions the data speak to.
  - Map results to Queiroz's action vs learning autonomy: the paper's adaptability attribute is close to "learning", and high adaptability matters only at the top level for AI (Adp3 p = .025, p. 9-10).

### O4 | Transparent reporting of limitations and of weak estimates.
- **Claim line:** O4 | The paper discloses its main design and analysis constraints itself, which supports reviewer trust and gives a clear revision path | evidence: pp. 12, 14-15 | strength: medium | falsified if: disclosure is used to excuse, rather than to qualify, the conclusions.
- **Paper evidence:**
  - p. 12: WTT involving success probability in AI "should be interpreted with caution, as the coefficient for success probability does not reach statistical significance".
  - p. 12: WTT values exceeding design levels "should be interpreted as indicative of relative importance".
  - p. 14: stated vs revealed preferences; suggests combining DCE with field data.
  - p. 15: cost insensitivity "may partly reflect the current AI hype cycle"; no distinction by managerial role; convenience recruitment; binary logit instead of conditional logit, with a "supplementary mixed-model robustness check" reported as consistent; random choice sets; no balance check.
- **Make more of it:** present the supplementary mixed-model results (currently only described) so readers can judge the robustness claim.

### O5 | Threshold (level-specific) pattern: only the top levels of modularity and adaptability matter for AI.
- **Claim line:** O5 | For AI, only the highest levels of modularity (Mod3 β = 1.349, p < .001) and adaptability (Adp3 β = .553, p = .025) are significant, which the paper reads as a threshold-based preference structure | evidence: pp. 9-11, Table 4 | strength: low-medium | falsified if: level 2 vs level 3 differences are not statistically distinguishable.
- **Why it matters:** suggests managers reward *fully* modular/configurable systems, a more specific message than "modularity matters".
- **Limit:** dummy-coded levels; no test of level 2 vs level 3 difference reported.
- **Make more of it:** test pairwise level differences; relate to Henfridsson & Bygstad (2013, abstract-based; abstract does not mention modularity – support by analogy only).

### O6 | Clear, course-relevant research question with an explicit motivation.
- **Claim line:** O6 | The RQ is stated explicitly and follows from a clear gap: whether traditional investment criteria keep their weight for AI | evidence: p. 2 | strength: medium | falsified if: the RQ and the analysis diverge.
- **Course link (titles only, course-links.md):** session 2 "What is meant by the value of IT and how do we measure it?"; session 10 on AI and competitive advantage.

### Proposed Section II set (2-3 key strengths)
1. **O1** – randomized split-sample AI vs BI design (design strength).
2. **O2** – honest handling of unsupported hypotheses + testable "architecture-first / hedge" account (interpretive strength).
3. **O3** – empirical trade-off evidence extending conceptual AI-appraisal work (contribution strength).
- O4 as supporting point (possible Section V mention).

---

## 2. Pre-empting the three most likely criticisms

### P1 – Weak sample (n = 63; 34 AI / 29 BI; LinkedIn and personal networks)
- **Expected criticism:** convenience sample, ~30 per arm, half not in management roles, no balance check → limited generalizability and power.
- **Best honest defence:**
  - Repeated choices: 7 tasks per respondent → 441 decision scenarios (pp. 7-8), so the observation count exceeds the respondent count.
  - Relevance of respondents: 77% "have been involved in IT investment decision-making"; "only 22 respondents report having no prior management experience" (p. 7).
  - The BI arm yields the expected conventional pattern (cost negative, success probability dominant, p. 10), which is hard to reconcile with pure noise across both arms.
  - The authors disclose the sampling limits and propose systematic, role-segmented sampling (p. 15).
- **Limits of the defence:**
  - p. 7 also says "approximately half" occupy management positions; respondent-level controls are significant in the BI model (Table 5: gender p = .029, mgmt experience p = .012, decision experience p = .016), which is odd and unexplained.
  - No power analysis; interaction tests (p. 11) are underpowered-looking (H1 p = .075).
  - Hiligsmann et al. (2014, abstract-based) benchmark: 257 respondents, efficient design, mixed logit panel – the paper is far smaller.
  - **Verdict for the Optimist:** mitigate, do not dismiss. Frame findings as exploratory.

### P2 – Dominance-test results (57% AI, 51% BI chose the dominant alternative)
- **Expected criticism:** 43-49% chose the dominated option, near chance in a forced two-option choice; Tervonen (2018) reports 0-21% choosing the dominated option; the paper's "excluded only below 21%" reading appears inverted.
- **Best honest defence:**
  - Partial: "dominance" presumes a monotonic preference ordering. For AI, the estimated cost coefficient is *positive* (β = .148, p = .019, Table 4), so a lower-cost option is not necessarily "better" for AI respondents; if dominance was defined with lower cost as better, some "dominated" choices may reflect the preference the paper finds.
  - The paper did run internal-validity checks (dominance + "cost-only" / "probability-only" heuristic checks, p. 8).
  - Jonker et al. (2022, abstract-based): dominance tests have sensitivity/specificity that "depend on the response pattern and design" – so a dominance rate is not by itself conclusive about data quality.
  - Tervonen et al. (2018, abstract-based): "no consensus on how to account for dominance-test results".
- **Limits of the defence:**
  - The cost-direction argument applies only to AI, not to BI (cost negative, β = −.285), where 49% chose the dominated option.
  - The paper defines dominance as "strictly better attribute levels on all dimensions" (p. 8) without stating the direction assumed for cost.
  - The paper's explanation ("compensatory decision-making", p. 8) is not convincing: a dominant option is better on every attribute, so compensation cannot justify choosing the other.
  - **Verdict for the Optimist:** this is the weakest point to defend. Concede the reporting problem; argue only that its consequences should be tested (e.g. re-estimate excluding respondents who failed dominance tasks; report RLH), not assumed fatal.

### P3 – Static design vs dynamic AI value (complements, J-curve)
- **Expected criticism:** AI value depends on complements and emerges over time (p. 1-2), but a one-shot stated-choice DCE cannot capture dynamics; complements "not explicitly modeled" (p. 5).
- **Best honest defence:**
  - The RQ is about *ex-ante* preferences at the investment decision (p. 2: "which attributes most influence managerial preferences when allocating resources"), i.e. the moment before outcomes unfold – a static choice task matches that decision point.
  - The authors acknowledge stated vs revealed preferences and propose combining with archival or case data (p. 14).
  - Attributes such as adaptability and modularity are precisely the features that relate to future change, so the design captures expectations about dynamics indirectly.
- **Limits of the defence:**
  - The interpretations that cost signals complementary investment / commitment (pp. 13-14) go beyond what a static DCE measures.
  - Brynjolfsson et al. (2021, abstract-based): J-curve is a dynamic, aggregate argument – cannot be tested here.
  - Kohli & Devaraj (2004, abstract-based): payoff management continues after the investment – DCE covers selection only.
  - Course link (titles only): Sambamurthy & Zmud ch. 5 (value pathways), Peppard & Bastien (2024) (digital investment failures).
  - **Verdict for the Optimist:** defensible for the RQ; concede for the interpretive claims about complements.

---

## 3. Provisional ratings (Appendix D, 1 = worst, 5 = best) – Optimist, round 0

| # | Criterion | Score | One-line reason |
|---|---|---|---|
| 1 | Relevance to course students | 5 | Directly on IT value measurement and AI investment (p. 1-2); matches syllabus sessions 2 and 10 (course-links.md). |
| 2 | Objectives clear | 4 | Explicit RQ (p. 2) and three hypotheses (pp. 3-4); H1 wording vs its test is slightly loose (p. 11 says impact findings "contradict" H1). |
| 3 | Writing | 4 | Readable and mostly clear; some typos and inconsistencies (e.g. "Willigness" in reference, p. 16; cost odds ratio 3.86 vs 3.855). |
| 4 | Organisation | 4 | Standard structure; results, WTT, discussion and limitations follow logically. |
| 5 | Literature review | 3 | Broad IS and DCE base, but closest AI-appraisal work (Queiroz 2024) appears only on p. 13; missing list entries and year/title mismatches (references.md integrity table). |
| 6 | Methodology | 3 | Strong comparative design idea (O1), weakened by small convenience sample, random choice sets, binary logit and dominance results (pp. 6-8, 15). |
| 7 | Evidence | 3 | Clear within-arm patterns (Tables 4-5), but AI-vs-BI differences not formally tested in a pooled model (p. 15) and hypothesis support weak. |
| 8 | Contribution | 3 | Novel empirical angle on AI vs BI evaluation logic; limited by design and sample. |
| 9 | Potential contribution | 4 | Clear revision path already sketched by authors (p. 15): larger sample, conditional logit, pooled interactions, field data. |

**Provisional recommendation (Optimist):** **Major Revisions.** The design idea and the comparative question are worth developing, but the sample, dominance results and untested cross-technology differences need to be addressed before publication. Could move to "Revise" if rebuttals show the dominance and specification concerns are less damaging.
