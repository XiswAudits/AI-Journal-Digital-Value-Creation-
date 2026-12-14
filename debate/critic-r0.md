# Critic – Round 0 (independent)

| Field | Value |
|---|---|
| Agent | Critic |
| Round | 0 – independent; no Optimist output read |
| Paper | Santos Gabriel (2026), *Valuing the Uncertain: Identifying AI Investment Preferences in Organizations*, ICIS 2026 |
| Page numbers | Printed page numbers of the paper |
| Literature | `literature/references.md`, `literature/synthesis.md`, `literature/course-links.md`. No full text of any cited source was available to the digest, so literature support is abstract-, blurb- or teaser-based unless marked otherwise. |
| Status | Debate material, not review text. Santiago decides what to use. |

Form note: the brief for this round asks for 4-6 ranked shortcomings; `agents/critic.md` says 5-8 candidates. This file gives 6 ranked shortcomings plus smaller issues.

Claim format (`agents/critic.md`): `ID | claim | evidence | strength | what would falsify it`.

---

## A. Ranked shortcomings (candidates for Appendix D Section III)

### 1. C1 – Internal-validity check: the dominance result is poor and appears to be misread

- **C1 | In dominant choice tasks respondents picked the dominant option only 57% (AI) and 51% (BI) of the time, which the paper reads as acceptable, although its own cited benchmark points the other way. | evidence: p. 8; Tervonen 2018, Jonker 2022 (references.md) | strength: high | falsified if: the 57%/51% figures count something other than the share of dominant tasks in which the dominant option was chosen, or Tervonen's 0-21% range refers to something other than choosing the dominated option.**
- Evidence (p. 8, Descriptive Analysis):
  - "respondents selected the dominant alternative in 57% of cases" (AI) and "in 51% of cases" (BI).
  - So in 43% (AI) and 49% (BI) of dominant tasks the dominated option was chosen. In a forced two-option task, 50% is what chance gives.
  - The paper's reading: "it does not imply inattentiveness. Rather, it suggests that participants engage in compensatory decision-making".
  - Its justification: "in most cases, respondents' answers were excluded only when dominance levels fell below 21%"; therefore "the observed levels fall within an acceptable range".
- Why the justification doesn't hold:
  - Compensatory trade-offs can't explain a dominated choice. By the paper's own definition the dominant option is "strictly better ... on all dimensions" (p. 8), so there is nothing to trade off.
  - The paper never says how many tasks were dominant, or whether dominance was judged from the analyst's assumed ordering (e.g. lower cost is better; more autonomy is better). If the desirable direction of autonomy or impact is ambiguous, a "violation" might be a genuine preference. This is an open question, not a fact.
- Literature:
  - Tervonen 2018 (references.md; abstract only): across studies the share of subjects choosing the **dominated** option ranged from 0% to 21%, and 46% of studies with the test excluded respondents. 43-49% sits far outside that range. The paper's "fell below 21%" wording appears to flip the meaning of the figure.
  - Jonker 2022 (references.md; abstract only): dominance and repeated-task tests are "unreliable screening tests" and performed worse than the RLH test. The paper cites Jonker as support for using the dominance test (p. 8).
- **Severity: major** (not fatal, because the regression coefficients for BI are directionally coherent, e.g. cost negative and probability positive, which argues against pure random responding).
- **Fix:**
  - Report the number of dominant tasks and the exact dominance rule for each attribute.
  - Re-express the result as the share choosing the dominated option, and compare it with Tervonen correctly.
  - Add an RLH-type consistency check (Jonker 2022) and re-estimate excluding respondents who fail it.
  - Report whether the key AI results (Mod3, Adp3, positive Imp_cost) survive.

### 2. C2 – Model specification and unit of analysis don't match DCE practice, and the estimates show anomalies

- **C2 | The paper estimates two separate binary logistic regressions on alternatives, with respondent-level controls, and its reporting has inconsistencies that make the unit of analysis and coding hard to verify. | evidence: pp. 8-11, 15; Tables 3-5; Hauber 2016, Train 2001, Hensher 2015, Hiligsmann 2014 (references.md) | strength: medium-high | falsified if: the authors show that the binary-logit specification is equivalent to a conditional logit for this design and explain the significant control coefficients and the null-model intercepts.**
- Evidence:
  - p. 9: "two binary logistic regression models were estimated"; "the dependent variable indicated whether an alternative was chosen (1) or not chosen (0)".
  - p. 15, Limitations: the analysis uses separate binary logits "rather than a fully specified conditional logit model", citing sample-size concerns; a "supplementary mixed-model robustness check" is mentioned but not reported.
- Checkable anomalies:
  - **(a) Respondent-level controls are significant in the BI model.** Table 5 (p. 10): Gender β = -.737, p = .029; Mgmt. Experience β = .883, p = .012; Decision Experience β = -.783, p = .016. Every task contributes exactly one chosen and one unchosen alternative (p. 6: forced choice, "could not opt for both ... or neither"). A respondent characteristic is the same for both alternatives, so it should not predict which alternative is chosen, unless the data are stacked in a non-standard way or some rows are missing. The paper doesn't discuss these coefficients.
  - **(b) Null-model intercepts aren't zero.** M₀ intercept: AI -.025 (Table 4, p. 9), BI -.138, p = .165 (Table 5, p. 10). With one chosen and one unchosen alternative per task the base rate should be exactly .5, i.e. an intercept of 0. The BI value suggests the rows aren't balanced.
  - **(c) The "independent variables" description is ambiguous.** p. 8: each independent variable "depicts whether a respondent was given the respective level (1) in their choice set or not (0)". Read literally, that describes the choice set, not the alternative.
  - **(d) Odds ratios aren't reported the same way twice.** p. 10 text: Mod3 "increases the likelihood ... by a factor of 3.86". Table 4 gives OR = 3.855.
  - **(e) p-value typo.** p. 10: "p < .019" for a value reported as p = .019 in Table 4.
  - (a) and (b) together are a reason to ask for the data structure. They are not proof of an error.
- Further specification points:
  - Seven tasks per respondent (p. 7) are treated as independent observations. No respondent clustering or panel structure is mentioned.
  - Cost is entered as continuous although the levels are unevenly spaced (500k, 1, 3, 5 Mio. €, Table 2, p. 6). p. 11 admits cost "levels are not linearly spaced", and Tables 6-7 then interpret WTT in "cost levels". The coding unit (level index or euros) isn't stated.
- Literature:
  - Hauber 2016 (references.md; abstract only): the ISPOR task force presents conditional logit as a common approach and the ESTIMATE checklist for justifying and reporting analyses. The paper uses conditional logit only as a future-research item (p. 15).
  - Train 2001 (blurb only) and Hensher 2015 (blurb only): both cover models for repeated choices and heterogeneity (mixed logit, latent class).
  - Hiligsmann 2014 (abstract only): a benchmark DCE with 257 respondents, an efficient design, an opt-out and panel mixed logit.
  - de Bekker-Grob 2012 (abstract only): the field has moved toward efficient designs and flexible models. The paper uses random-draw choice sets (p. 6) and acknowledges possible inefficiency (p. 15).
- **Severity: major.**
- **Fix:**
  - Report a conditional logit (and a mixed logit with respondent clustering) for each group, and include the mentioned mixed-model robustness check as an appendix.
  - State the data structure explicitly (rows per respondent, how controls enter) and explain the BI control coefficients.
  - State the cost coding, or dummy-code the cost levels.
  - Report the ESTIMATE checklist items.

### 3. C3 – "AI vs BI differ" is inferred from separate models, and the WTT analysis has sign and logic problems

- **C3 | The central claim that AI and BI follow "fundamentally different evaluation logics" rests on comparing which coefficients are significant in two separate models, and the willingness-to-trade values with cost as numeraire are reported with inconsistent signs and use a cost coefficient that is positive. | evidence: pp. 9, 11-13, 15; Tables 6-7 | strength: high | falsified if: a pooled model with technology × attribute interactions is reported, or the sign convention in Tables 6-7 is explained and justified.**
- Evidence:
  - Separate models: p. 9.
  - The paper concedes the gap on p. 15: future research could "formally test technology x attribute-level interactions in a pooled AI-BI sample".
  - Difference claims: p. 11, "managers apply fundamentally different evaluation logics"; p. 12, "fundamentally different evaluation logics"; p. 14, conclusion.
  - Significance in one model and not the other isn't a test of a difference **[standard statistical point; outside knowledge, unverified in the digest]**.
- WTT problems (pp. 11-12):
  - The formula on p. 11 is WTT = − βx / βy.
  - Table 7 (BI, cost coefficient negative): cost-denominated WTTs are negative, e.g. Aut2 -2.242 = -(.639/.285), which follows the formula.
  - Table 6 (AI, cost coefficient positive, +.148): Adp3 3.736 = .553/.148 and Mod3 9.115 = 1.349/.148, without the minus sign. The sign convention differs between the two tables.
  - With a positive cost coefficient, the usual MRS reading ("how much cost a respondent gives up") doesn't apply. A positive cost effect means cost isn't a disutility, so "willing to trade 9.11 cost levels" (p. 12) for Mod3 is hard to interpret.
  - The AI table reports WTT values that involve the non-significant probability coefficient (Adp3 .945, Mod3 2.306, Imp_cost .253; Prob row p = .097), although p. 11 says WTT was calculated "only for levels with statistically significant coefficients". The text does flag these as uncertain (p. 12).
  - WTT values exceed the design range ("9.11 cost levels", but cost has 4 levels). The paper says so itself (p. 12).
- H2 comparison not like-for-like:
  - H2 (p. 4) compares modularity and adaptability with "implementation costs or autonomy".
  - Modularity and adaptability are dummy-coded top levels; cost is a continuous per-level term (p. 9). No formal contrast or Wald test of coefficient differences is reported. H2 is judged from significance patterns (p. 11, "partial support").
- Literature:
  - Bogodistov & Ostern 2019 and Hiligsmann 2014 (references.md; abstract only) are the paper's sources for the WTT metric. Whether they use cost as numeraire when cost has a positive sign can't be checked from abstracts.
  - de Bekker-Grob 2012 (abstract only): the abstract does not state the "WTT only for significant coefficients" rule attributed to it (digest hook; unverified).
- **Severity: major.**
- **Fix:**
  - Estimate a pooled model with technology interactions and report formal tests of AI-BI differences for each attribute.
  - Use one sign convention in both WTT tables, and don't express WTT in cost when the cost coefficient is positive. Use probability as numeraire, or report marginal effects instead.
  - Test H2 with a coefficient-contrast test on comparable scales.

### 4. C4 – Small convenience sample, with respondents who aren't managers, weakens claims about "managerial" preferences

- **C4 | Conclusions about managerial AI investment preferences rest on 63 usable respondents (34 AI, 29 BI) recruited through LinkedIn and personal networks, about half of whom don't currently hold management roles. | evidence: pp. 6-7, 14-15; synthesis.md theme 1 | strength: high | falsified if: the paper reports a power analysis, a balance check and a robustness check restricted to managers that reproduce the main results.**
- Evidence:
  - p. 6: "77 responses, of which 63 were complete and usable"; recruitment "through LinkedIn and the personal and professional networks of the researcher".
  - p. 7: "approximately half of the respondents currently occupy management positions"; "29 respondents were assigned to the BI group, and 34 respondents to the AI group". The RQ (p. 2) asks about "managerial preferences".
  - p. 7: gender: 25% did not indicate gender; Gender coded "1 if respondent indicated being female, 0 otherwise" (Table 3, p. 7), so non-response is pooled with male.
  - p. 14: the paper claims to "provide a broad, empirical sample".
  - p. 15: "a formal balance check across demographic characteristics was not conducted"; role differences not analysed. The BI control coefficients (C2a) hint at such differences.
- Literature:
  - Hiligsmann 2014 (abstract only): n = 257 with an efficient design.
  - de Bekker-Grob 2012 and Louviere 2000 (abstract/blurb only): stated vs revealed preferences; Louviere is listed but not cited (references.md).
  - Course link (course-links.md; titles only): Nolan & McFarlan (2005) and Bendig et al. (2023) concern who decides on IT investments. Relevant to role composition, but the readings were not read by the setup.
- **Severity: major** (generalisability), partly mitigated because the paper acknowledges it (p. 15).
- **Fix:**
  - Report a power or sample-size justification.
  - Report the balance check between arms.
  - Re-estimate on current managers only.
  - Tone down "managerial" and "broad" wording.

### 5. C5 – Discussion explains the results with mechanisms the study never measured

- **C5 | The discussion attributes the AI results to cost as a signal of commitment, reversibility/risk mitigation, ambiguity discounting and hype-cycle fear of missing out, none of which is measured, and some cited support is weak or off-point. | evidence: pp. 3-4, 13-15; synthesis.md themes 6-7 | strength: medium-high | falsified if: the paper adds measures or tests that separate these accounts, or reframes them explicitly as untested conjectures.**
- Evidence:
  - Cost as signal (p. 13): higher AI costs "might implicitly signal that complementary investments are already built into the project scope". p. 14: "cost functions more as a proxy for organizational readiness and commitment to change". Hedged with "might"/"may", but it becomes the cost story.
  - Reversibility (p. 13): "investment behavior in AI appears to be shaped less by anticipated performance gains and more by the perceived reversibility". Reversibility isn't an attribute.
  - Ambiguity (p. 14): "success probability loses statistical significance altogether in the AI model". In Table 4 the AI Prob coefficient is p = .097, which is marginal, not clearly absent. The paper itself calls it non-significant (p. 12).
  - Hype (p. 15): "may be more willing to accept higher costs out of fear of missing out".
  - H1 inconsistency (p. 11): the interaction gives "weak, non-conclusive support for Hypothesis 1", and the same page says the impact finding "contradicts Hypothesis 1".
  - Haefner 2021 is cited for strategic benefit as a heuristic (p. 3) and later for impact as "a baseline expectation" (p. 14), i.e. for opposite purposes (references.md hook).
- Literature:
  - Brynjolfsson et al. 2021 (abstract only): the J-curve is a dynamic, aggregate argument about complements. A one-shot stated-choice DCE can't test it, and complements are "not explicitly modeled" (p. 5).
  - Camerer & Weber 1992 (abstract only): ambiguity aversion means preferring known-probability bets. That predicts a penalty for ambiguous options, not that a stated probability becomes irrelevant. The DCE states numeric probabilities and doesn't vary ambiguity.
  - Ellsberg 1961: only section headings retrieved (references.md).
  - Davenport & Ronanki 2018 (teaser only): the costly AI "moon shot" that was put on hold cuts against reading high cost as a positive commitment signal.
  - Christensen 1997 (publisher description only) and Singla et al. 2025 (not in the reference list; identity unresolved): weak support for cost tolerance for strategic upside (references.md).
  - Course link: Keil et al. (2000), escalation of commitment, is an alternative explanation for cost tolerance (course-links.md; title only).
  - Henfridsson & Bygstad 2013 (abstract only): about infrastructure evolution, not managerial purchase preferences.
  - Van Den Berg 2019 (abstract only): "architecture" there means enterprise-architecture capability, not system modularity.
- **Severity: major** for the contribution claims (criterion 8), less so for the descriptive results.
- **Fix:**
  - Label post-hoc accounts as conjectures.
  - Add follow-up questions or interviews on why respondents chose as they did (the paper proposes interviews on p. 15).
  - Add attributes or manipulations for reversibility and ambiguity.
  - Reconcile the H1 statements.

### 6. C6 – Attribute construction and framing limit what the results can mean

- **C6 | Excluding financial returns, omitting inscrutability, using a single autonomy scale and giving no check that respondents treated AI and BI labels differently weaken the construct validity of the attributes. | evidence: pp. 5-6, 15; Tables 1-2 | strength: medium | falsified if: the paper shows pretests or manipulation checks, or justifies the exclusions with evidence.**
- Evidence:
  - Returns excluded (p. 5): "Potential financial returns were deliberately excluded". Cost therefore can't be read as a cost-benefit trade-off.
  - Complements "not explicitly modeled" (p. 5).
  - Technology definitions given, and respondents asked whether they were familiar or the definition helped (p. 6). No reported check that the AI and BI framings were perceived as different.
  - Autonomy levels run from manual to "Fully autonomous" (Table 2, p. 6), applied identically to BI.
  - p. 15: respondents' interpretations of attributes "such as autonomy may still vary".
- Literature:
  - Berente 2021 (abstract only): autonomy, learning and **inscrutability** are the three facets of managing AI. Inscrutability isn't an attribute.
  - Rai 2020 (partial text): a commentary on explainability. The paper cites it for autonomy and the "control paradox" (pp. 4, 14) and reversibility (p. 13). The word "autonomy" wasn't found in the fetched text (references.md).
  - Queiroz 2024 (abstract only): separates action autonomy and learning autonomy. It appears only in the discussion (p. 13), not in the literature review.
  - Raisch & Krakowski 2021 (abstract only; missing from the reference list): automation-augmentation paradox, relevant to the autonomy levels.
  - Farbey 1992 (abstract only): the abstract doesn't support the claim that returns would make subjects favour high-return projects.
  - Bogodistov & Ostern 2019 (abstract only): models indirect organisational costs explicitly, a precedent for including complements.
  - Price-as-quality-signal: **[outside knowledge, unverified]**.
- **Severity: major to minor.** It bears on interpretation more than on the internal results.
- **Fix:**
  - Include a benefit or return attribute, or justify the exclusion more fully.
  - Add explainability/inscrutability.
  - Split autonomy into action and learning.
  - Report a manipulation check on the AI/BI framing.
  - Pretest attribute comprehension.

### Proposed key challenges for Section III (2-3)
- **C1** (dominance / internal validity): checkable numbers, and the paper's own cited source contradicts its reading.
- **C2 + C3** (specification, comparison and WTT): these underpin every reported result and the AI-vs-BI conclusion. Can be combined into one "analysis" challenge.
- **C5** (post-hoc interpretation): affects the claimed theoretical contribution.
- C4 is a strong supporting point. C6 works well for Section V.

---

## B. Smaller issues (reference list, writing, presentation) – mainly Section V

Reference list (verified against pp. 1-2, 14-17):
- Cited in the text but missing from the list: McAfee (2024) (p. 1); Raisch & Krakowski (2021) (p. 2); Singla et al. (2025) (p. 14).
- Listed but not cited in the text: Chen et al. (2012); Louviere et al. (2000); McKinsey & Company (2025). McKinsey (2025) may be what "Singla et al., 2025" refers to, but this is unresolved (references.md).
- Year: Kohli & Devaraj is cited as 2008 (pp. 3, 4, 14; list p. 16). The AISeL record gives 2004 (references.md).
- Titles: Davenport (1989) and Davenport (2013) titles differ from the source pages (references.md).
- Typo in the list: Bogodistov & Ostern (2019) "Willigness to Trade".

Writing and presentation:
- Figure 2 axis label "Atu1" (should be Aut1) (p. 8).
- "p < .019" (p. 10).
- Mod3 OR "3.86" in the text vs 3.855 in Table 4 (pp. 9-10).
- The Table 3 caption ("Table 3. Variable overview") appears after the table, at the top of p. 8. Minor.
- Wording: "broad, empirical sample" (p. 14) for n = 63.
- "we" is used throughout by a single author. Acceptable, but worth noting.

---

## C. Provisional ratings (Appendix D Section IV; 1 = worst, 5 = best)

| # | Criterion | Score | Reason (one line) |
|---|---|---|---|
| 1 | Relevance to course students | 4 | AI/IT investment value is central to the course (sessions 2, 6, 10; course-links.md). |
| 2 | Objectives clear | 4 | RQ (p. 2) and H1-H3 (pp. 3-4) are clearly stated; H1 wording is muddied by the "contradicts" statement (p. 11). |
| 3 | Writing | 3 | Readable, but typos, inconsistent OR/p reporting and the unclear dominance wording (C1). |
| 4 | Organisation | 4 | Standard structure; the discussion moves between several competing explanations (pp. 13-14). |
| 5 | Literature review | 3 | Relevant IS sources, but stretched attributions (Rai 2020, Christensen 1997, Sting 2024), closest prior work (Queiroz 2024) only in the discussion, and reference-list errors. |
| 6 | Methodology | 2 | Dominance result near chance and misread (C1); binary logit with anomalous control coefficients (C2); n = 63 convenience sample (C4). |
| 7 | Evidence supports arguments | 2 | AI-BI difference not formally tested and WTT sign issues (C3); discussion mechanisms unmeasured (C5). |
| 8 | Contribution | 2 | Interesting pattern (AI: modularity up, cost positive), but rests on C1-C3 and post-hoc interpretation. |
| 9 | Potential contribution | 3 | Fixable with re-analysis (conditional/mixed logit, pooled interactions, validity checks) and a larger sample. |

**Provisional recommendation: Major Revisions.** The question and split-sample design are worthwhile, but the validity, specification and comparison issues need re-analysis before the conclusions can be accepted. Reject would become defensible only if a re-analysis after the C1 exclusions overturned the main AI results. That is unknown.

---

## D. Open questions (suspected, not verified)
- How many choice tasks were dominant, and which attribute ordering defined dominance (especially autonomy and expected impact)?
- How is the data set stacked, and why are BI respondent-level controls significant (Table 5)?
- Is Imp_cost coded as a level index (1-4) or in euros?
- What did the unreported "supplementary mixed-model robustness check" (p. 15) show?
- Were the AI and BI definitions or framings checked for being perceived differently?
