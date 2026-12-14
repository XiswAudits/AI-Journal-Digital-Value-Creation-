# Critic – Rebuttal round 1

| Field | Value |
|---|---|
| Agent | Critic |
| Round | Rebuttal 1 – responds to [`optimist-r0.md`](optimist-r0.md) (commit 805bcde); builds on [`critic-r0.md`](critic-r0.md) |
| Page numbers | Printed page numbers of the paper |
| Literature | `literature/references.md`, `literature/synthesis.md`, `literature/course-links.md`. Digest entries are abstract-, blurb- or teaser-based unless marked otherwise. |
| Status | Debate material, not review text. Santiago decides what to use. |

---

## (a) Optimist strengths O1–O6

### O1 – Split-sample AI vs BI design with randomized assignment → **partially concede**
- **Concede:**
  - The comparative design is a genuine idea. p. 2: "participants were randomly assigned to evaluate either AI or BI investment scenarios with identical attribute structures." p. 6: randomization "using Qualtrics' built-in randomization function".
  - A reference technology lets the paper ask whether AI is evaluated *differently*, not only which attributes matter.
  - The BI arm's conventional pattern (cost β = −.285, p < .001; probability β = 2.267, p < .001; Table 5, p. 10) is a useful plausibility check that the task elicits meaningful choices.
- **Limit 1: the design isolates technology context only if the arms are comparable and the labels were perceived as intended.**
  - No balance check across arms (p. 15).
  - No reported check that respondents perceived AI and BI scenarios as different technologies. The familiarity question (pp. 6-7) asks whether respondents knew the technology, not whether the framing changed how they evaluated it.
- **Limit 2: the analysis doesn't use the design's comparative strength.**
  - The AI-vs-BI contrast comes from two separate models (p. 9). The paper itself lists a pooled technology × attribute test as future work (p. 15). See C3.
  - So O1 is a strength of the *design*, not yet of the *evidence* for "different evaluation logics" (pp. 11-12).
- **What the paper would need for O1 to hold fully:** the balance table, a manipulation or perception check on the AI/BI framing, and a pooled model with technology interactions.

### O2 – Honest handling of unsupported hypotheses + "architecture-first / reversibility" account → **partially concede**
- **Concede:**
  - The paper reports hypothesis outcomes candidly: H1 "weak, non-conclusive support" (p = .075), H3 "no support" (p = .203), H2 partial (p. 11).
  - The ambiguity alternative was set up before the results, as a competing account for H3 (p. 4: "an alternative theoretical account, grounded in the distinction between risk and ambiguity"). So the ambiguity reading is not purely post hoc. This narrows C5.
- **Contest: the interpretations go beyond what was measured.**
  - Reversibility: "investment behavior in AI appears to be shaped ... by the perceived reversibility that architectural characteristics afford" (p. 13). Reversibility isn't an attribute (Table 2, p. 6).
  - The account competes with others the paper itself offers: cost as commitment signal (pp. 13-14) and hype/FOMO (p. 15). Nothing in the data separates them.
  - Internal tension: p. 11 says the impact finding "contradicts Hypothesis 1", right after calling H1 "weak, non-conclusive".
  - "success probability loses statistical significance altogether in the AI model" (p. 14), but Table 4 shows Prob p = .097.
  - The hedging reading rests on Rai (2020) (p. 13). Rai 2020 (references.md; partial text) is a commentary on explainability, and "autonomy" wasn't found in the fetched text.
- **Literature:** Camerer & Weber 1992 (abstract only): ambiguity aversion means preferring known-probability bets. The DCE states numeric probabilities and doesn't vary ambiguity, so "discounting" of the probability attribute isn't a direct ambiguity test.
- **What the paper would need:** to label the hedge account as an interpretation, and follow-up data (e.g. the interviews proposed on p. 15) or added attributes that separate hedging from opportunity-seeking, cost-as-signal and hype.

### O3 – Empirical trade-off evidence beyond conceptual AI-appraisal work → **partially concede**
- **Concede:** estimating attribute weights for AI investment choices is a reasonable empirical step. Queiroz et al. 2024 (references.md; abstract only) is described as conceptual, with propositions on AI appraisal.
- **Limit 1:** the WTT estimates the Optimist relies on have problems (C3):
  - Different sign conventions in Tables 6 and 7 (pp. 11-12).
  - WTT in cost terms although the AI cost coefficient is positive.
  - WTT values involving the non-significant AI probability coefficient, although p. 11 says WTT was computed only for significant coefficients.
- **Limit 2:** the positioning is thin. Queiroz et al. appears only in the discussion (p. 13), not in the literature review or hypotheses. Bogodistov & Ostern 2019 (abstract only) is cited only for the WTT metric (p. 11).
- **Limit 3:** the Optimist's own falsifier ("not checkable from abstracts") applies. Whether prior work already gives comparable estimates can't be settled from the digest.
- **What the paper would need:** corrected WTT reporting, and explicit positioning against Queiroz et al. and Bogodistov & Ostern, stating what is new.

### O4 – Transparent reporting of limitations and weak estimates → **concede, with one qualification**
- **Concede:** the limitations section is candid: stated vs revealed preferences (p. 14); hype, roles, convenience sampling, binary logit, random choice sets, no balance check (p. 15). The WTT caution on p. 12 is also candid.
- **Qualification:** disclosure isn't consistent across the paper.
  - The dominance result is disclosed but explained away as "compensatory decision-making" and "within an acceptable range" (p. 8).
  - The "supplementary mixed-model robustness check" (p. 15) is described as consistent but not shown.
  - The significant BI control coefficients (Table 5) aren't discussed.
- **Use:** O4 supports criterion 9 (potential) more than it offsets C1-C3.

### O5 – Threshold pattern: only top levels of modularity/adaptability matter for AI → **partially concede**
- **Concede:** the estimates are as stated. Table 4 (p. 9): Mod3 β = 1.349, p < .001; Mod2 p = .427; Adp3 β = .553, p = .025; Adp2 p = .323.
- **Limit:** a non-significant level 2 and a significant level 3 don't show that level 2 and level 3 differ from each other. No pairwise test is reported; the Optimist notes this too. With 34 AI respondents, level-specific differences are imprecise.
- **What the paper would need:** Wald or contrast tests of level 2 vs level 3 for Mod and Adp in the AI model.

### O6 – Clear, course-relevant research question → **concede**
- p. 2 states the RQ explicitly and derives it from a gap: "it remains unclear whether traditional investment criteria retain the same relevance in the context of AI".
- Course link (course-links.md; titles only): sessions 2 and 10.
- Minor caveat: about half the respondents don't currently hold management roles (p. 7), while the RQ asks about "managerial preferences" (C4).

---

## (b) Response to the Optimist's defences (P1–P3)

### P1 – Sample (defence of / against C4)
- **Accept in part:**
  - 441 decision scenarios from 7 tasks per respondent (pp. 7-8) give more observations than respondents.
  - 77% had been involved in IT investment decisions, and "only 22 respondents report having no prior management experience" (p. 7). This softens the "not managers" point.
  - The BI arm's coherent pattern argues against pure noise.
  - The limits are disclosed (p. 15).
- **Hold:**
  - Repeated tasks from the same respondent aren't independent observations. The models don't report clustering by respondent (p. 9), so 441 overstates the effective information **[standard statistical point; outside knowledge, unverified in the digest]**.
  - Per arm there are 34 and 29 respondents (p. 7). The interaction tests are imprecise (H1 interaction SE = .802, p = .075; p. 11).
  - No power analysis is reported.
  - Hiligsmann 2014 (abstract only): benchmark of 257 respondents with an efficient design and panel mixed logit.
- **Net:** C4 stays **major** for generalisability, but is downgraded from a key challenge to a supporting point. I agree with the Optimist's "mitigate, do not dismiss" and "exploratory" framing.

### P2 – Dominance test (defence of / against C1)
- **The Optimist largely concedes C1:** "this is the weakest point to defend"; the compensatory explanation "is not convincing"; BI cost is negative, so the cost-direction argument doesn't rescue BI.
- **The cost-direction point deserves a partial concession for AI:**
  - The AI cost coefficient is positive (β = .148, p = .019; Table 4). If dominance was defined with lower cost as "better", some AI "violations" could reflect a preference for higher cost.
  - But: a dominated option is worse on *all* dimensions (p. 8). Preferring higher cost could justify choosing it only if the respondent trades cost against the other attributes, which is exactly what "strictly better on all dimensions" rules out, unless the other attributes' directions are also ambiguous.
  - The direction assumed for cost isn't stated (p. 8). So this is an open question, not a rebuttal.
- **Jonker 2022 and Tervonen 2018 (both abstract only):**
  - That dominance tests are imperfect screening tools (Jonker) doesn't make a near-chance rate reassuring.
  - That there is "no consensus" on handling results (Tervonen) doesn't support calling 43-49% "within an acceptable range" (p. 8).
- **Net:** C1 **holds as major**. It is sharpened by adding the Optimist's suggested consequence test: re-estimate excluding respondents who failed dominance tasks, and report an RLH-type check.

### P3 – Static design (defence against a criticism I didn't rank)
- Static design wasn't one of my C1-C6. My related point, C5, is about the interpretations that go beyond the design.
- **Accept:** the RQ concerns ex-ante preferences at the investment decision (p. 2), so a static choice task fits the RQ.
- **Hold:** claims that cost "implicitly signal[s] that complementary investments are already built into the project scope" (p. 13) or is "a proxy for organizational readiness and commitment" (p. 14) concern complements and dynamics the DCE doesn't measure ("not explicitly modeled", p. 5).
  - Brynjolfsson et al. 2021 (abstract only): the J-curve is dynamic and aggregate.
  - Kohli & Devaraj 2004 (abstract only): payoff management continues after the investment.
- **Net:** consistent with the Optimist's verdict: defensible for the RQ, conceded for the complement interpretations. This supports C5.

---

## (c) Status of my C1–C6 after round 1

| ID | r0 severity | r1 status | Reason |
|---|---|---|---|
| C1 Dominance / internal validity | major | **Hold, sharpened** | Optimist concedes the reporting problem (P2). Add the AI cost-direction caveat as an open question. Fix now includes re-estimation excluding dominance failures plus an RLH check. |
| C2 Specification / unit of analysis | major | **Hold, sharpened** | Optimist P1 itself flags the unexplained BI control coefficients (Table 5). O4 notes the mixed-model check isn't shown. |
| C3 AI-BI comparison + WTT | major | **Hold** | O1 and O3 both rely on the AI-vs-BI contrast and the WTT values; the Optimist acknowledges the separate models (O1). |
| C4 Sample | major | **Weaken (major → moderate supporting point)** | Accept repeated tasks, 77% decision involvement, 22 without management experience, BI plausibility check (P1). Still no power analysis, ~30 per arm, no clustering reported. |
| C5 Post-hoc interpretations | major | **Hold, slightly narrowed** | Concede the ambiguity account was anticipated on p. 4. Reversibility, cost-as-signal and hype remain unmeasured (pp. 13-15); P3 supports this. |
| C6 Attribute construction | major to minor | **Hold (minor-major)** | O1's own falsifier names the missing manipulation check; O2 relies on Rai 2020 for reversibility. |

**Proposed Section III key challenges after round 1:** C1; C2+C3 (analysis and comparison); C5.

---

## (d) Updated ratings (Appendix D Section IV)

| # | Criterion | r0 | r1 | Δ | Reason |
|---|---|---|---|---|---|
| 1 | Relevance | 4 | 4 | 0 | O6 conceded, but relevance was already high in r0; no new evidence for 5. |
| 2 | Objectives | 4 | 4 | 0 | Clear RQ (O6); H1 "weak" vs "contradicts" tension (p. 11). |
| 3 | Writing | 3 | 3 | 0 | Typos and inconsistencies listed in r0 stand. |
| 4 | Organisation | 4 | 4 | 0 | Standard structure; competing explanations in the discussion. |
| 5 | Literature review | 3 | 3 | 0 | O3 confirms Queiroz et al. appears only on p. 13; reference-list errors remain. |
| 6 | Methodology | 2 | 2 | 0 | O1 design strength acknowledged, but C1 and C2 unresolved; O4 transparency doesn't repair them. |
| 7 | Evidence | 2 | 2 | 0 | C3 untested AI-BI difference and WTT issues; BI plausibility check noted but doesn't test the contrast. |
| 8 | Contribution | 2 | 2 | 0 | O3 partially conceded, but contribution depends on C1-C3 and C5. |
| 9 | Potential contribution | 3 | 3 | 0 | Revision path is clear (p. 15; O4), but potential depends on re-analysis. |

**Recommendation: Major Revisions (unchanged).** Both agents independently reached Major Revisions in round 0. Nothing in round 1 removes the need to re-analyse validity (C1), specification (C2) and the cross-technology comparison (C3).

---

## Open questions carried forward
- Which direction was assumed for cost (and autonomy) when defining dominance (p. 8), and how many tasks were dominant?
- Why are BI respondent-level controls significant (Table 5), and what did the unreported mixed-model check show (p. 15)?
- Were respondents' perceptions of the AI vs BI framing checked?
