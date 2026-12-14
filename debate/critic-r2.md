# Critic – Rebuttal round 2 (final)

| Field | Value |
|---|---|
| Agent | Critic |
| Round | Rebuttal 2 (final) – responds to [`optimist-r1.md`](optimist-r1.md) (commit 8001897) |
| Page numbers | Printed page numbers of the paper; tables checked against the PDF layout |
| Literature | `literature/references.md`; digest entries are abstract-based unless marked otherwise |
| Status | Debate material, not review text. Santiago decides what to use. |

---

## (a) Optimist's two fact-check corrections

### Correction 1 – BI null-model intercept −.138 is not significant → **accept**
- Table 5 (p. 10): M₀ intercept −.138, SE .099, p = .165. Correct.
- In critic-r0, C2(b), I already called (a) and (b) together "a reason to ask for the data structure. They are not proof of an error." But listing the intercept as an "anomaly" overstated it.
- **Change:** drop the intercept from the C2 evidence. C2 now rests on the significant BI respondent-level controls (Table 5: Gender p = .029, Mgmt. Experience p = .012, Decision Experience p = .016), which the Optimist confirms, plus the unreported mixed-model check (p. 15).

### Correction 2 – Table 7 uses −βx/|βcost|, not the signed formula → **accept the correction; refine it**
- My r0 said Table 7 "follows the formula" WTT = −βx/βy (p. 11). That was wrong. With signed βcost = −.285, −βx/βcost gives **+**2.242 for Aut2, but Table 7 shows −2.242.
- A simpler reading fits both tables: every WTT entry equals the plain ratio **βx / βy**, without the minus sign.
  - Table 6 (AI): Adp3 .553/.148 = 3.736; Mod3 1.349/.148 = 9.115; Prob-denominated Adp3 .553/.585 = .945.
  - Table 7 (BI), cost column: Aut2 .639/−.285 = −2.242; Prob 2.267/−.285 = −7.954.
  - Table 7, probability column: Aut2 .639/2.267 = .282; Imp_cost −.285/2.267 = −.126.
- The Optimist's −βx/|βcost| gives the same numbers as βx/βcost when βcost is negative, so the two descriptions agree for Table 7.
- **What changes:**
  - The "different sign conventions between tables" claim is withdrawn. The tables are consistent with each other.
  - What remains: the tables don't match the formula printed on p. 11 (which has a minus sign). This is a presentation issue, minor.
- **What still holds in C3:**
  - With a positive AI cost coefficient, WTT "in cost levels" (Table 6: Mod3 9.115) lacks the usual "cost given up" meaning. The Optimist concedes this.
  - Table 6 reports probability-denominated WTTs that involve the non-significant AI Prob coefficient, although p. 11 says WTT was computed "only for levels with statistically significant coefficients".
  - The AI-vs-BI difference is inferred from separate models, with no pooled test (p. 15).

---

## (b) Hedged discussion and the pre-stated ambiguity account

### Hedging ("might/may", pp. 13-14) → **partially accept**
- **Accept:** the explanations are worded as possibilities.
  - p. 13: "One possible explanation ... might implicitly signal".
  - p. 14: "managers may interpret a more expensive AI project as indicative of comprehensive transformative effort".
  - p. 15: cost insensitivity "may partly reflect the current AI hype cycle".
  - So they aren't presented as tested findings.
- **Hold, narrowed:**
  - Some interpretive sentences are less hedged. p. 13: "investment behavior in AI appears to be shaped less by anticipated performance gains and more by the perceived reversibility". p. 14: "this pattern suggests that managers prioritize technical attributes ... because they mitigate the perceived risk".
  - The contribution statement isn't hedged: "we introduce architectural characteristics (modularity and adaptability) as core evaluative criteria" (p. 14).
  - Hedging doesn't supply evidence. The mechanisms (reversibility, cost as commitment, hype) are still unmeasured, and nothing separates them.
- **Net:** C5 becomes a point about interpretation and contribution framing, not about misreported results. Severity: major → **moderate**.

### Ambiguity account set up beforehand (p. 4) → **accept** (already conceded in critic-r1)
- p. 4: "an alternative theoretical account, grounded in the distinction between risk and ambiguity (Camerer & Weber, 1992; Ellsberg, 1961)". The account is not purely post hoc.
- **Remaining limit:** the DCE states numeric probabilities (25/50/75%, Table 2, p. 6) and doesn't vary ambiguity. So a non-significant AI probability coefficient (p = .097, Table 4) can't distinguish ambiguity discounting from low power or noise.
  - Camerer & Weber 1992 (references.md; abstract only): ambiguity aversion means preferring known-probability bets.

---

## (c) Final Critic position

### Section III key challenges (final)
| # | Challenge | One-line fix | Needs |
|---|---|---|---|
| 1 | **C1** – Dominance check: the dominant option was chosen in only 57% (AI) and 51% (BI) of dominant tasks, and the result is read as acceptable via "compensatory decision-making" (p. 8). | Report the dominance rule and number of dominant tasks, re-estimate excluding dominance failures, add an RLH-type check, and show whether AI Mod3, Adp3 and positive cost survive. | Reanalysis only (existing data) |
| 2 | **C2 + C3** – Analysis and comparison: separate binary logits with significant BI respondent-level controls (Table 5); AI-vs-BI difference not formally tested (p. 15); WTT tables don't match the printed formula, and cost-denominated WTT is hard to interpret for AI. | Report the data structure and the mixed-model check, estimate conditional/mixed logit and a pooled model with technology interactions, and reconcile the WTT formula and tables. | Reanalysis only; a larger sample would help model stability (p. 15) but isn't required to run the tests |
| 3 | **C5** – Interpretive claims (reversibility, cost as commitment, hype) and the "architectural criteria" contribution rest on unmeasured mechanisms (pp. 13-15). | Label these accounts as conjectures, reconcile the H1 wording (p. 11), and propose tests that separate them. | Relabelling: reanalysis/rewriting only. Testing them: new data (e.g. interviews, p. 15) |

- C4 (sample) and C6 (attributes) go to Section V as supporting points.
- If the C1 re-estimation overturns the AI results, Reject becomes arguable. The outcome is unknown.

### Final ratings (Appendix D Section IV)

| # | Criterion | r0 | r1 | r2 (final) | Reason |
|---|---|---|---|---|---|
| 1 | Relevance | 4 | 4 | 4 | Central topic; Optimist gives 5, a judgement difference. |
| 2 | Objectives | 4 | 4 | 4 | Clear RQ (p. 2); H1 wording muddle (p. 11). |
| 3 | Writing | 3 | 3 | 3 | Typos and inconsistencies; WTT formula/table mismatch added. |
| 4 | Organisation | 4 | 4 | 4 | Standard structure. |
| 5 | Literature review | 3 | 3 | 3 | Reference-list gaps; Queiroz et al. only on p. 13. |
| 6 | Methodology | 2 | 2 | 2 | C1 and C2 unresolved; intercept dropped, controls issue stands. |
| 7 | Evidence | 2 | 2 | 2 | Untested AI-BI difference; WTT interpretation issues. |
| 8 | Contribution | 2 | 2 | 2 | Depends on C1-C3 and on interpretive framing (C5). |
| 9 | Potential contribution | 3 | 3 | 3 | Most issues fixable by reanalysis; C1 outcome unknown. |

**Final recommendation: Major Revisions** (unchanged).

### Agreement vs disagreement with the Optimist

**Agree:**
- C1 substance conceded by the Optimist; both want consequence tests (exclusion re-estimation, RLH).
- BI respondent-level controls significant and unexplained (C2); mixed-model check not shown.
- AI-vs-BI difference not formally tested (C3); WTT issues partly conceded by the Optimist.
- Sample limits real but mitigated (C4); findings framed as exploratory.
- Reversibility, cost-as-signal and hype unmeasured (C5); ambiguity account anticipated on p. 4.
- Ratings for criteria 2-7 and 9 match the Optimist's r1 (4/3/4/3/2/2 and 3).
- Recommendation: Major Revisions (both).

**Still disagree or differ:**
- Criterion 1 (relevance): Critic 4, Optimist 5. Judgement only.
- Criterion 8 (contribution): Critic 2, Optimist 3 ("2-3 defensible").
- Weight of hedging: the Optimist treats hedging as reducing C5; I accept it partly but note unhedged interpretive and contribution sentences (pp. 13-14).
- Tervonen 2018 reading: the Optimist says "likely misread, per abstract". I agree it rests on the abstract only (references.md), so it should be presented that way.
- WTT: resolved. Both tables follow βx/βy; the mismatch is with the printed formula.

## Open questions for the Judge
- Direction assumed for cost and autonomy in the dominance definition (p. 8), and number of dominant tasks.
- Why the BI respondent-level controls are significant (Table 5).
- Result of the unreported mixed-model check (p. 15).
