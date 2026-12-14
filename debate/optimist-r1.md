# Optimist – Rebuttal Round 1

| Field | Value |
|---|---|
| Agent | Optimist (constructive referee) |
| Round | 1 – responding to `debate/critic-r0.md` (commit 46e8e77); own r0 in `debate/optimist-r0.md` (805bcde) |
| Date | 2026-12-14 (Europe/Amsterdam) |
| Page numbers | Printed pages of the paper; tables checked against the PDF layout |
| Literature | `literature/references.md`, `synthesis.md`, `course-links.md`; no full texts, so literature support is abstract/blurb/teaser-based unless marked |
| Status | Debate material, not review text. Santiago decides what to use. |

---

## (a) Response to Critic shortcomings C1–C6

### C1 – Dominance result poor and apparently misread → **CONCEDE (substance); contest one supporting detail as unverifiable**
- **Facts check out:** p. 8 reports the dominant alternative chosen in 57% (AI) and 51% (BI) of dominant tasks, so 43% / 49% chose the dominated option. The paper's explanation, "compensatory decision-making" (p. 8), does not fit its own definition of dominance ("strictly better attribute levels on all dimensions").
- **My r0 partial defence is weak and I withdraw most of it:** the argument that the positive AI cost coefficient (β = .148, Table 4) makes "lower cost = better" doubtful applies only to AI, and only if dominance was coded with lower cost as better. The paper doesn't state the coding.
- **Detail contested as unverifiable:** the Critic says Tervonen's 0-21% range refers to the share choosing the **dominated** option and that the paper's "excluded only below 21%" flips it. The digest supports this (Tervonen 2018, references.md, **abstract only**). It cannot be confirmed from full text, so it should be presented as "likely misread, per abstract".
- **Mitigation that survives:**
  - The BI model is directionally coherent (cost negative, success probability the strongest predictor, p. 10), which the Critic also notes argues against pure random responding.
  - Heuristic checks ("cost-only", "probability-only") found nothing to exclude (p. 8).
- **Fixable in revision?** Yes, with existing data: report number of dominant tasks and the dominance rule per attribute; re-express as the share choosing the dominated option; re-estimate excluding respondents who failed dominance tasks; report whether AI Mod3, Adp3 and positive Imp_cost survive. If they do not survive, the AI findings are at risk.

### C2 – Specification, unit of analysis, anomalies → **PARTIALLY CONCEDE**
- **Concede:**
  - Two separate binary logits (p. 9) instead of conditional logit; the paper says so and cites sample-size concerns (p. 15).
  - The "supplementary mixed-model robustness check" (p. 15) is not reported.
  - Respondent-level controls are significant in the BI model (Table 5, p. 10): Gender −.737 (p = .029), Mgmt. Experience .883 (p = .012), Decision Experience −.783 (p = .016). Undiscussed in the paper.
  - Cost entered as continuous despite uneven spacing; p. 11 admits cost "levels are not linearly spaced".
- **Qualify:**
  - The BI null-model intercept −.138 is **not significantly different from zero** (SE .099, p = .165, Table 5). It is a hint, not evidence, of unbalanced rows. The Critic calls (a) and (b) together "a reason to ask", which is fair; the intercept alone should not be counted as an anomaly.
  - The significant controls have an alternative reading worth asking about: if they are not pure main effects on the alternative but interact with attributes, they could be meaningful. The paper does not say. Treat as an open question (Critic section D agrees).
  - "3.86" vs 3.855 and "p < .019" are rounding/typo issues, not specification errors.
- **Fixable in revision?** Largely yes: report the data structure, the mixed-model check, conditional logit if stable, and dummy-coded cost. The small sample may limit conditional/mixed logit stability, as the authors anticipate (p. 15).

### C3 – AI vs BI difference inferred from separate models; WTT sign/logic problems → **PARTIALLY CONCEDE**
- **Concede:**
  - The central "fundamentally different evaluation logics" claim (pp. 11, 12, conclusion p. 15) rests on comparing significance across two separate models; no pooled technology × attribute test (the paper defers it to future research, p. 15).
  - The WTT sign convention differs between tables (see (b)).
  - With a positive AI cost coefficient, WTT "in cost levels" (Table 6: Mod3 9.115) lacks the usual "cost given up" meaning.
  - Table 6 reports probability-denominated WTTs that involve the non-significant AI Prob coefficient (.945, 2.306, .253), although p. 11 says WTT was computed "only for levels with statistically significant coefficients". The text flags these as uncertain (p. 12), which limits but does not remove the inconsistency.
- **Qualify:** the direction of the AI-BI contrast is large for cost and probability (Tables 4-5), so the difference is plausible; what is missing is the formal test. That is a reporting/analysis gap, not evidence that the difference is absent.
- **Fixable in revision?** Yes, with existing data: pooled model with technology interactions; one sign convention; probability as numeraire for AI.

### C4 – Small convenience sample, non-managers → **PARTIALLY CONCEDE**
- **Concede:** 63 usable respondents, 34 AI / 29 BI (pp. 6-7); recruitment via LinkedIn and networks (p. 6); "approximately half" in management positions (p. 7); no balance check (p. 15); "broad, empirical sample" (p. 14) overstates.
- **Qualify:**
  - 441 decision scenarios from 7 tasks each (pp. 7-8).
  - "only 22 respondents report having no prior management experience" and 77% had been involved in IT investment decisions (p. 7). So "managerial" is weakened but not baseless.
  - The authors acknowledge sampling and role limits (p. 15).
- **Fixable in revision?** Partly. Balance check and a managers-only re-estimation can be done with existing data; enlarging the sample needs new data collection, which is realistic for a journal revision but not trivial.

### C5 – Discussion explains results with unmeasured mechanisms → **PARTIALLY CONCEDE**
- **Concede:** reversibility (p. 13), cost as commitment signal (pp. 13-14) and hype/FOMO (p. 15) are not measured. The H1 wording is inconsistent on p. 11 ("weak, non-conclusive support" vs "contradicts Hypothesis 1").
- **Contest in part:**
  - The accounts are hedged ("might", "may", "appears", pp. 13-14), so they are presented as interpretations, not findings.
  - The ambiguity account was set up **before** the results as a competing account for H3 (p. 4: "an alternative theoretical account, grounded in the distinction between risk and ambiguity"), so it is not purely post hoc.
  - On "loses statistical significance altogether" (p. 14) vs p = .097 (Table 4): the paper itself calls Prob non-significant at conventional levels (p. 10, p. 12), so the wording is loose but not contradicted by its own tables.
- **Fixable in revision?** Yes, by labelling the accounts as conjectures, reconciling the H1 statements and proposing tests (interviews are already suggested, p. 15).

### C6 – Attribute construction and framing → **PARTIALLY CONCEDE**
- **Concede:** returns deliberately excluded (p. 5); complements "not explicitly modeled" (p. 5); no reported check that AI and BI framings were perceived differently (pp. 6-7); interpretations of attributes "may still vary" (p. 15).
- **Qualify:** the exclusion of returns is argued (p. 5, Farbey et al. 1992), even if the digest finds the abstract does not support that specific justification (Farbey 1992, references.md, abstract only). Attribute selection is grounded in Table 1 (p. 5).
- **Fixable in revision?** Only partly with existing data (a manipulation-check-style report of the familiarity question). Adding attributes needs a new experiment, so this limits interpretation rather than blocking revision.

---

## (b) Fact-check of the Critic's specific claims

| Critic claim | Paper check | Verdict |
|---|---|---|
| Dominant option chosen 57% (AI), 51% (BI) (p. 8) | p. 8, Descriptive Analysis: "in 57% of cases" (AI), "in 51% of cases" (BI) | **Correct** |
| Significant respondent-level controls in Table 5 | Table 5, p. 10: Gender −.737, p = .029; Mgmt. Experience .883, p = .012; Decision Experience −.783, p = .016 | **Correct** |
| BI M₀ intercept −.138 | Table 5: −.138, SE .099, p = .165 | **Number correct; inference overstated** – not significantly different from 0 |
| AI M₀ intercept −.025 | Table 4, p. 9: −.025 | Correct |
| 3.86 vs 3.855 | p. 10 text "factor of 3.86"; Table 4 OR 3.855 | **Correct** (rounding) |
| "p < .019" | p. 10 text "p < .019"; Table 4 p = .019 | **Correct** |
| Table 6/7 sign conventions | Table 6 (AI): Adp3 3.736 = .553/.148, Mod3 9.115 = 1.349/.148 (no minus). Table 7 (BI): Aut2 −2.242 = −(.639/.285), Aut3 −4.288 | **Inconsistency correct**, but see next row |
| "Table 7 … follows the formula" WTT = −βx/βy | With signed βy = −.285, −βx/βy = **+**2.242 for Aut2; the table shows −2.242 | **Overstated/incorrect**: Table 7 matches −βx/abs(βy), not the signed formula. Both tables deviate from a signed reading; the inconsistency between tables stands |
| 63 usable respondents | p. 6: 77 responses, 63 complete and usable; p. 7: 29 BI, 34 AI | **Correct** |
| H1 "weak, non-conclusive support" and "contradicts" | p. 11, both present | **Correct** |
| "Willigness" typo in Bogodistov & Ostern reference | Reference list, p. 16 (PDF): "Willigness to Trade Efficiency" | **Correct** |
| "Atu1" axis label | Figure 2, p. 8 | **Correct** |
| Tervonen 0-21% = share choosing dominated option | references.md, abstract only | **Plausible, not verifiable from full text** |
| Gender non-response pooled with male | Table 3, p. 7: "1 if respondent indicated being female, 0 otherwise"; 25% did not indicate gender (p. 7) | **Correct** |

No outright factual error in the Critic's page-cited numbers. Two overstatements: the BI null intercept as an anomaly, and Table 7 "following the formula".

---

## (c) Status of my O1–O6

| ID | r0 strength | Status after Critic r0 | Reason |
|---|---|---|---|
| O1 | Randomized split-sample AI vs BI design | **Stands, weakened** | Design logic intact (pp. 2, 5-6), but no balance check (p. 15), no framing manipulation check (C6), and no formal pooled difference test (C3). Remains a key strength as a *design* contribution, with caveats. |
| O2 | Honest handling of unsupported hypotheses + hedge account | **Stands, weakened** | Reporting of H1/H2/H3 outcomes is candid (p. 11), but the H1 wording conflict and unmeasured mechanisms (C5) reduce its weight. Keep the candour; drop any suggestion that the hedge account is supported. |
| O3 | Empirical trade-off evidence extending conceptual AI-appraisal work | **Weakened** | WTT issues (C3), specification anomalies (C2) and dominance (C1) undercut the reliability of the trade-off estimates. Positioning relative to Queiroz et al. (2024, abstract only) is still a valid opportunity. |
| O4 | Transparent limitations | **Stands** | pp. 12, 14-15 disclose stated preferences, sampling, binary logit, random design, no balance check. Caveat: the mixed-model check is mentioned but not shown (p. 15). |
| O5 | Threshold pattern at top levels | **Weakened** | No test of level 2 vs level 3 differences; depends on C1/C2 robustness. |
| O6 | Clear RQ | **Stands** | RQ on p. 2; Critic rates objectives 4 as well. |

Revised top 3 for Section II: **O1 (with caveats)**, **O6 + clear hypothesis structure**, **O4**. O2 kept only as "candid reporting of mixed results".

---

## (d) Updated ratings (1-5)

| # | Criterion | r0 | r1 | Δ | Reason |
|---|---|---|---|---|---|
| 1 | Relevance | 5 | 5 | 0 | Topic central to the course; Critic 4, difference is judgement. |
| 2 | Objectives | 4 | 4 | 0 | RQ and hypotheses clear; H1 wording muddle (p. 11). |
| 3 | Writing | 4 | 3 | −1 | Confirmed typos and inconsistencies (3.86/3.855, "p < .019", "Atu1", "Willigness", dominance wording). |
| 4 | Organisation | 4 | 4 | 0 | Standard structure. |
| 5 | Literature | 3 | 3 | 0 | Reference-list gaps and late positioning of Queiroz et al. |
| 6 | Methodology | 3 | 2 | −1 | C1 conceded; C2 anomalies partly conceded. |
| 7 | Evidence | 3 | 2 | −1 | C3: AI-BI difference untested formally; WTT issues. |
| 8 | Contribution | 3 | 3 | 0 | Interesting pattern, but reliability depends on re-analysis; 2-3 defensible. |
| 9 | Potential contribution | 4 | 3 | −1 | Most issues fixable by re-analysis, but C1 outcome unknown and sample growth needs new data. |

**Updated recommendation (Optimist): Major Revisions** (unchanged from r0).
- Reasons: the design idea and question are worth developing, but C1, C2 and C3 require re-analysis before the conclusions can be accepted.
- Contingency: if re-estimation excluding dominance failures overturns the AI results (Mod3, Adp3, positive cost), Reject becomes arguable, as the Critic notes. This is unknown from the paper.
