# Judge memo – argument map of the Critic / Optimist debate

| Field | Value |
|---|---|
| Agent | Judge (debate mapper, **not an author**) |
| Inputs | `debate/critic-r0.md` (46e8e77), `critic-r1.md` (15b8ac2), `critic-r2.md` (64094a4), `optimist-r0.md` (805bcde), `optimist-r1.md` (8001897), `optimist-r2.md` (b4e5a12); `literature/references.md`, `literature/synthesis.md`, `literature/course-links.md`; Appendix D form |
| Verification source | Paper full text and PDF layout (printed page numbers). The paper is not stored in this repo. |
| Date | 2026-12-14 (Europe/Amsterdam) |
| Status | Debate material, not review text. Tables, bullets and short notes only. Santiago decides scores, recommendation and wording himself. |

Page numbers below are the paper's **printed** pages (PDF page = printed page + 1). "Abstract-based" marks literature claims that rest on an abstract, blurb or teaser only.

---

## 1. Debate trajectory

Status codes: **held** / **held, sharpened** / **narrowed** / **weakened** / **dropped**. Final status: **survived** / **narrowed** / **dropped**.

| ID | Side | Claim (short) | Round 0 | Round 1 | Round 2 (final) | Final status | Decisive evidence |
|---|---|---|---|---|---|---|---|
| C1 | Critic | Dominance check poor: dominant option chosen in 57% (AI) / 51% (BI); paper reads it as "acceptable" and explains it as "compensatory decision-making" | major | held, sharpened (Optimist concedes substance) | held, major | **survived** | p. 8; Tervonen 2018 and Jonker 2022 (abstract-based) |
| C2 | Critic | Two separate binary logits on alternatives; significant BI respondent-level controls; unreported mixed-model check; cost entered as continuous | major | held, sharpened | held; null-intercept point dropped | **narrowed** (core survives; intercept anomaly dropped; cost-coding point weak, see §2) | p. 9; Table 5, p. 10; p. 15 |
| C3 | Critic | AI-vs-BI "different evaluation logics" inferred from separate models; WTT sign/logic problems | major | held | held; "different sign conventions between tables" withdrawn | **narrowed** (core survives: no pooled test; cost-denominated AI WTT hard to read; probability-denominated WTT uses non-significant Prob) | pp. 9, 11-12, 15; Tables 6-7 (p. 12) |
| C4 | Critic | n = 63 convenience sample (34 AI / 29 BI), about half not current managers | major | weakened to moderate supporting point | Section V supporting point | **narrowed** | pp. 6-7, 14-15 |
| C5 | Critic | Discussion explains results with unmeasured mechanisms (reversibility, cost as commitment, ambiguity, hype) | major | held, slightly narrowed (ambiguity account pre-stated, p. 4) | narrowed to moderate (hedging partly accepted) | **narrowed** (survives as interpretation/framing point) | pp. 4, 11, 13-15 |
| C6 | Critic | Attribute construction: returns excluded, inscrutability omitted, single autonomy scale, no framing check | major to minor | held | Section V supporting point | **narrowed** | pp. 5-7, 15; Tables 1-2 |
| O1 | Optimist | Randomized split-sample AI vs BI design with identical attributes | key strength | stands, weakened | kept as *design* strength with caveats | **survived (narrowed to design idea)** | pp. 2, 5-6; BI pattern Table 5, p. 10 |
| O2 | Optimist | Honest handling of unsupported hypotheses + "architecture-first / reversibility" account | key strength | stands, weakened | split: candour kept, hedge account = untested interpretation | **narrowed** (candour only) | p. 11; pp. 13-14 |
| O3 | Optimist | Empirical trade-off evidence beyond conceptual AI-appraisal work | key strength | weakened | downgraded to *potential*, conditional on corrected WTT and positioning | **narrowed** (not a Section II strength as is) | pp. 11-13; Queiroz 2024 (abstract-based) |
| O4 | Optimist | Transparent reporting of limitations and weak estimates | supporting | stands | promoted to Section II #3 (with O2 candour) | **survived, with qualifications** (dominance explained away p. 8; mixed-model check not shown p. 15) | pp. 12, 14-15 |
| O5 | Optimist | Threshold pattern: only top levels of modularity/adaptability matter for AI | low-medium | weakened | **dropped** | **dropped** | Table 4, p. 9: level 2 vs level 3 not tested |
| O6 | Optimist | Clear, course-relevant research question | medium | stands | Section II #2 | **survived** | p. 2; Critic conceded |

### 1b. Argument map in the `agents/judge.md` format

| ID | Side | Claim | Evidence (paper + digest) | Status after rebuttals | Verified against paper? |
|---|---|---|---|---|---|
| C1 | Critic | Dominance result near chance and misread as acceptable | p. 8; Tervonen 2018, Jonker 2022 (abstract-based) | survived | yes (numbers); Tervonen reading: abstract only |
| C2 | Critic | Specification / unit of analysis unclear; BI controls significant | p. 9, Table 5 p. 10, p. 15 | weakened (intercept dropped) | yes for controls; intercept not significant |
| C3 | Critic | AI-BI difference untested; WTT issues | pp. 9, 11-12, 15; Tables 6-7 | weakened (sign-convention claim withdrawn) | yes |
| C4 | Critic | Small convenience sample, non-managers | pp. 6-7, 14-15 | weakened | yes |
| C5 | Critic | Unmeasured mechanisms in discussion | pp. 4, 13-15 | weakened (moderate) | yes |
| C6 | Critic | Attribute construction / framing | pp. 5-7, 15 | weakened (minor, Section V) | yes |
| O1 | Optimist | Split-sample design | pp. 2, 5-6 | survived as design strength | yes |
| O2 | Optimist | Candour + hedge account | p. 11, pp. 13-14 | weakened (candour only) | yes |
| O3 | Optimist | Empirical trade-off evidence | pp. 11-13 | weakened (potential only) | partly (WTT issues) |
| O4 | Optimist | Transparent limitations | pp. 12, 14-15 | survived with qualifications | yes |
| O5 | Optimist | Threshold pattern | Table 4, p. 9 | conceded / dropped | yes |
| O6 | Optimist | Clear RQ | p. 2 | survived | yes |

### 1c. Surviving arguments, ranked

**Strengths (Section II pool)**
1. O1 – randomized split-sample AI vs BI design (design idea; caveats: no balance check p. 15, no framing check, contrast from separate models p. 9).
2. O6 – clear RQ derived from a gap (p. 2); H1-H3 stated (pp. 3-4).
3. O4 + candour from O2 – limitations disclosed (pp. 14-15); hypothesis outcomes reported as weak / partial / none (p. 11); WTT caution (p. 12). Qualifications listed above.

**Shortcomings (Section III pool) with best fix**
1. C1 – dominance / internal validity. Fix: state the dominance rule per attribute and number of dominant tasks; re-express as share choosing the dominated option; re-estimate excluding dominance failures; add RLH-type check (Jonker 2022, abstract-based); report whether AI Mod3, Adp3 and positive cost survive. Reanalysis only.
2. C2 + C3 – analysis, comparison and WTT. Fix: state data structure (rows per respondent, how controls enter); show the mixed-model check; conditional/mixed logit; pooled model with technology × attribute interactions; one consistent WTT presentation matching the formula; avoid cost as numeraire for AI or justify it; test H2 with coefficient contrasts. Reanalysis only (larger sample helps stability, p. 15).
3. C5 – interpretive claims and contribution framing rest on unmeasured mechanisms. Fix: label accounts as conjectures, reconcile H1 wording (p. 11). Relabelling only; testing mechanisms needs new data (e.g. interviews, p. 15).

**Other comments (Section V pool)**: C4, C6, reference-list errors, typos (see §3e).

---

## 2. Judge's own verification against the paper

| Item | Debaters' use | Paper check | Verdict |
|---|---|---|---|
| Dominance 57% (AI) / 51% (BI) | C1 | p. 8: "respondents selected the dominant alternative in 57% of cases" (AI); "in 51% of cases" (BI). Dominance defined as "strictly better attribute levels on all dimensions". | **confirmed** |
| Paper's reading of dominance | C1 | p. 8: "compensatory decision-making"; "excluded only when dominance levels fell below 21%"; "within an acceptable range". Number of dominant tasks and direction assumed per attribute: not stated. | **confirmed**; Tervonen inversion rests on abstract only |
| Table 4 (AI) coefficients | O1, O5, C3 | p. 9: Mod3 1.349 (p < .001); Mod2 p = .427; Adp3 .553 (p = .025); Adp2 p = .323; Imp_cost .148 (p = .019); Prob .585 (p = .097); Aut2 p = .236; Aut3 p = .122; M₀ intercept −.025 (p = .783). All AI controls n.s. | **confirmed** |
| Table 5 (BI) coefficients | O1 | p. 10: Imp_cost −.285 (p < .001); Prob 2.267 (p < .001); Aut2 .639 (p = .026); Aut3 1.222 (p < .001); Mod3 .723 (p = .012); Exp2 −.580 (p = .037) | **confirmed** |
| BI controls | C2a | Table 5, p. 10: Gender −.737 (p = .029); Mgmt. Experience .883 (p = .012); Decision Experience −.783 (p = .016); Role −.676 (p = .071) | **confirmed** significant and undiscussed; *why* is unresolved |
| BI null intercept −.138 | C2b (r0) | Table 5: SE .099, p = .165 | **confirmed not significant**; Critic's r0 listing as anomaly was an overstatement, withdrawn in r2 |
| n = 63, split 34 AI / 29 BI | C4 | p. 6: 77 responses, 63 complete and usable; p. 7: 29 BI, 34 AI; 441 decision scenarios (pp. 7-8) | **confirmed** |
| Sample composition | C4 | p. 6-7: "approximately half" in management positions; "only 22 respondents report having no prior management experience"; 77% involved in IT investment decisions; 25% did not indicate gender | **confirmed** |
| WTT formula p. 11 vs Tables 6-7 | C3 | p. 11 formula: WTT = − βx / βy. Table 6 (p. 12): 3.736 = .553/.148; 9.115 = 1.349/.148; .945 = .553/.585; 3.953 = .585/.148; .253 = .148/.585. Table 7 (p. 12): −2.242 = .639/−.285; −4.288 = 1.222/−.285; −7.954 = 2.267/−.285; 2.035 = −.580/−.285; .282 = .639/2.267; −.126 = −.285/2.267 | **confirmed**: every entry in both tables = βx / βy (no minus). Neither table follows the printed minus-signed formula. Critic r2 correct; Critic r0 ("Table 7 follows the formula") wrong |
| "Different sign conventions between tables" | C3 r0-r1, Optimist r2 | Both tables use the same rule (βx / βy). Signs differ only because BI cost is negative | **issue in debate wording**: tables are mutually consistent; mismatch is with the formula on p. 11 |
| Probability-denominated WTT for AI | C3 | p. 11: WTT "only for levels with statistically significant coefficients"; Table 6 reports .945, 2.306, .253 using Prob (p = .097). Text flags caution on p. 12 | **confirmed** inconsistency, mitigated by the caution |
| H1 wording | C5, O2 | p. 11: interaction "providing weak, non-conclusive support for Hypothesis 1" and later "This finding contradicts Hypothesis 1" | **confirmed** both statements on p. 11 |
| Interaction results | O2 | p. 11: H1 interaction β = 1.428, SE = .802, p = .075; H3 β = −.664, SE = .521, p = .203. Interaction model not shown in any table | **confirmed**; no table for interaction estimates |
| Separate models / pooled test | C3 | p. 9: "two binary logistic regression models"; p. 15: pooled technology × attribute interactions as future research | **confirmed** |
| "p < .019", "3.86" vs 3.855 | Critic V | p. 10 text; Table 4 p. 9 | **confirmed** |
| "Atu1" | Critic V | Figure 2, p. 8 | **confirmed** |
| "Willigness" | Critic V | Reference list, p. 16 | **confirmed** |
| Reference list | Critic V, digest | McAfee (2024) p. 1, Raisch & Krakowski (2021) p. 2, Singla et al. (2025) p. 14 cited, not listed. Chen et al. (2012), Louviere et al. (2000), McKinsey (2025) listed, not cited. Kohli & Devaraj cited as 2008 (pp. 3, 4, 14; list p. 16); list gives MISQE 3(1) | **confirmed** from paper for missing/uncited/2008 label; 2004 vs 2008 and Davenport title mismatches depend on digest sources |
| Cost coding "continuous despite uneven spacing" | C2 | p. 9: cost and probability "specified as continuous variables"; p. 11: WTT of 1.0 = "one cost level"; 1.0 probability = 25 pp. Ratios are scale-free | **issue (minor)**: evidence points to level-index coding, so the uneven euro spacing matters less than C2 implies. Coding not stated explicitly |
| Page cites for limitations | both | Mixed-model check, pooled test, balance check are on **p. 15**; Limitations heading starts p. 14 | confirmed |

### Where debaters were wrong or the Judge disagrees

- **Critic r0, C2(b):** BI null intercept as anomaly – overstated (p = .165). Corrected by Optimist r1, accepted by Critic r2.
- **Critic r0, C3:** "Table 7 follows the formula" – wrong. Corrected by Optimist r1, accepted by Critic r2.
- **Critic r0 and Optimist r0/r1/r2:** "different sign conventions between Tables 6 and 7" – not accurate as a description of the tables; both follow βx / βy (Critic r2 resolved this). **Optimist r2 still repeats** "WTT sign conventions differ between Tables 6 and 7" in (a) O3, although its own r1 check had found the −βx/|βy| reading. Treat as outdated.
- **Optimist r0:** writing note says "cost odds ratio 3.86 vs 3.855" – 3.86 is the **Mod3** odds ratio (p. 10), not cost.
- **Optimist r0, P2:** cost-direction defence of the dominance result – withdrawn by Optimist r2; correctly left as open question.
- **O3 in Optimist r2:** the downgrade cites the sign-convention point; the downgrade itself still stands on the other WTT issues (positive AI cost coefficient; non-significant Prob denominator) and weak positioning.
- **Judge disagreement with both on emphasis (not a new argument):** C2's cost-coding point is weaker than presented (see table). Neither side checked how cost was coded.

---

## 3. Appendix D mapping (material only)

### 3a. Section II – candidate strengths (2-3)

| Rank | Candidate | Evidence pointers | Caveat to keep with it |
|---|---|---|---|
| 1 | O1 – randomized split-sample AI vs BI design with identical attribute structures (design strength) | pp. 2, 5-6; BI plausibility pattern Table 5, p. 10 | no balance check (p. 15); no framing check (pp. 6-7); contrast from separate models (p. 9) |
| 2 | O6 – clear RQ derived from an explicit gap | p. 2; H1-H3 pp. 3-4 | "managerial" wording vs about half not current managers (p. 7) |
| 3 | O4 + O2 candour – transparent limitations and candid hypothesis outcomes | p. 11 (H1 weak, H2 partial, H3 none); p. 12 (WTT caution); pp. 14-15 (limitations) | dominance explained away (p. 8); mixed-model check not shown (p. 15); BI controls undiscussed (Table 5) |

Alternatives if Santiago prefers: O2 hedge account only as a *testable proposition*; O3 only as *potential*.

### 3b. Section III – candidate challenges (2-3) with fixes

| Rank | Candidate | Fix | Needs |
|---|---|---|---|
| 1 | C1 – dominance check: 57% / 51% chose the dominant option; read as acceptable (p. 8) | report dominance rule and count of dominant tasks; re-estimate excluding dominance failures; RLH-type check; show AI Mod3, Adp3, positive cost survive | reanalysis (existing data) |
| 2 | C2 + C3 – binary logits with significant BI controls (Table 5); AI-BI difference not formally tested (p. 15); WTT tables ≠ printed formula (p. 11 vs Tables 6-7); cost-denominated WTT for AI hard to read | state data structure; show mixed-model check; conditional/mixed logit; pooled interaction model; align WTT presentation; H2 contrast tests | reanalysis; larger sample helps stability (p. 15) but not required to run tests |
| 3 | C5 – reversibility, cost-as-commitment, hype accounts and "architectural criteria" contribution rest on unmeasured mechanisms (pp. 13-15); H1 wording conflict (p. 11) | label as conjectures; reconcile H1 statements; propose tests separating accounts | relabelling: rewriting; testing: new data (interviews, p. 15) |

Both debaters' final lists agree on these three. C4 and C6 → Section V.

### 3c. Section IV – nine criteria

| # | Criterion | Critic final | Optimist final | Suggested range | One-line reason |
|---|---|---|---|---|---|
| 1 | Relevance | 4 | 5 | **4-5** | Topic central to sessions 2, 6, 10 (course-links.md, titles only); O6. Difference is judgement. |
| 2 | Objectives | 4 | 4 | **4** | RQ and H1-H3 clear (pp. 2-4); H1 "weak" vs "contradicts" (p. 11). |
| 3 | Writing | 3 | 3 | **3** | Readable, but "p < .019", 3.86/3.855, "Atu1", "Willigness", WTT formula/table mismatch. |
| 4 | Organisation | 4 | 4 | **4** | Standard structure; discussion moves between competing explanations (pp. 13-14). |
| 5 | Literature review | 3 | 3 | **3** | Reference-list gaps; Queiroz et al. only on p. 13; stretched attributions (Rai 2020, partial text). |
| 6 | Methodology | 2 | 2 | **2** | C1 conceded by both; C2 controls issue stands; O1 is a design strength only. |
| 7 | Evidence | 2 | 2 | **2** | C3: AI-BI difference untested formally; WTT issues; H1-H3 weak/partial/none. |
| 8 | Contribution | 2 | 2 | **2** (2-3 if re-analysis holds) | Depends on C1-C3 and interpretive framing (C5); O3 downgraded. |
| 9 | Potential contribution | 3 | 3 | **3** | Clear revision path (p. 15; O4), but C1 outcome unknown. |

### 3d. Recommendation range

- **Most defensible: Major Revisions** – both debaters in all rounds.
- **Reject**: arguable only if re-estimation excluding dominance failures overturns AI Mod3, Adp3 and positive cost (C1). Unknown from the paper.
- **Revise**: weakly defensible only if C1-C3 are judged reporting issues rather than threats to the conclusions. Neither debater held this after round 1.
- Deciding IDs: C1, C2, C3 (downside); O1, O4, O6 (why not Reject outright).

### 3e. Section V – candidate minor comments

- C4 sample: n = 63, 34/29, LinkedIn/network recruitment, "broad, empirical sample" (p. 14); no balance check (p. 15).
- C6 attributes: returns excluded (p. 5); complements "not explicitly modeled" (p. 5); inscrutability not an attribute (Berente 2021, abstract-based); no framing check.
- Reference list: McAfee (2024), Raisch & Krakowski (2021), Singla et al. (2025) cited but not listed; Chen et al. (2012), Louviere et al. (2000), McKinsey & Company (2025) listed but not cited (Singla et al. may = McKinsey 2025, unresolved).
- Kohli & Devaraj dated 2008 in paper vs 2004 at source (digest).
- Davenport (1989) and Davenport (2013) titles differ from source pages (digest, teaser-based).
- Typos/labels: "Willigness" (p. 16); "Atu1" (Figure 2, p. 8); "p < .019" (p. 10); Mod3 OR 3.86 vs 3.855 (pp. 9-10); Table 3 caption placed after table (top of p. 8).
- WTT tables follow βx/βy, formula on p. 11 has a minus sign (presentation).
- Gender non-response (25%) pooled with "0 otherwise" (Table 3, p. 7).
- Interaction models for H1/H3 not shown in a table (p. 11).
- "we" used by a single author (Critic r0; trivial).

---

## 4. Section I (summary) – fact skeleton only

Santiago writes the summary himself. Facts with page pointers:

- **Topic / gap**: whether traditional investment criteria keep their relevance for AI decision-support investments (pp. 1-2).
- **RQ**: "Which investment attributes most influence managerial preferences when allocating resources to AI technologies?" (p. 2).
- **Theory**: IT productivity paradox and complements (pp. 2-3); cost / risk / value criteria (p. 3); prospect theory and risk–ambiguity alternative (p. 4).
- **Hypotheses**: H1 cost–impact trade-off (p. 3); H2 adaptability and modularity more influential than cost or autonomy (p. 4); H3 accept lower success probability for high strategic value (p. 4).
- **Design**: DCE, forced choice between two projects, six attributes (implementation cost, expected impact, success probability, autonomy, adaptability, modularity), Table 2 (pp. 5-6); random-draw choice sets (p. 6); split sample AI vs BI, randomized (pp. 5-6); seven tasks per respondent (p. 7).
- **Sample**: 77 responses, 63 usable; 34 AI / 29 BI; LinkedIn and personal networks; about half current managers; 441 scenarios (pp. 6-8).
- **Method**: dominance and heuristic checks (p. 8); two binary logistic regressions (p. 9); interaction terms for H1 and H3 (p. 11); WTT (pp. 11-12).
- **Key results**: AI – Mod3 1.349 (p < .001), Adp3 .553 (p = .025), cost +.148 (p = .019), Prob n.s. (p = .097), autonomy n.s. (Table 4, p. 9); BI – cost −.285, Prob 2.267, autonomy positive (Table 5, p. 10). H1 weak (p = .075), H2 partial, H3 none (p = .203) (p. 11).
- **Claimed conclusion**: "fundamentally different evaluation logic" (pp. 11-12, 15); architectural robustness as hedge (pp. 13-14).
- **Limitations stated**: stated preferences, attribute scope, hype, roles, binary logit, random design, no balance check (pp. 14-15).

---

## 5. Literature leverage (cited works most useful for the review)

| Work | Use | Basis | Argument IDs |
|---|---|---|---|
| Tervonen et al. (2018) | Paper's own benchmark for dominance; 0-21% choosing dominated option; "no consensus" on handling | **abstract-based** | C1 |
| Jonker et al. (2022) | Paper cites it for dominance tests; abstract calls them unreliable screening tests, RLH better | **abstract-based** | C1 |
| Hauber et al. (2016) | ISPOR task force: conditional logit as common approach; ESTIMATE reporting checklist | **abstract-based** | C2, C3 |
| Queiroz et al. (2024) | Closest prior AI-appraisal work; conceptual; action vs learning autonomy; appears only p. 13 | **abstract-based** | O3, criterion 5, C6 |
| Bogodistov & Ostern (2019) | IS DCE + WTT precedent; models indirect organisational costs explicitly | **abstract-based** | O1, O3, C6 |

Secondary: Hiligsmann et al. (2014, abstract-based; n = 257 benchmark, C4); Camerer & Weber (1992, abstract-based; ambiguity, C5); Raisch & Krakowski (2021, abstract-based, missing from list; autonomy, C6).

### Integrity notes (`agents/judge.md` §6)
- No full text of any cited source was available to the digest. Every literature-based claim in the debate is abstract-, blurb- or teaser-based.
- Tervonen "inversion" is the main literature-dependent claim: present as "likely misread, per abstract".
- "Significance in one model ≠ difference" and "repeated tasks not independent" were labelled outside knowledge by the debaters; standard statistical points, not from the digest.
- Course readings were not read by the setup (titles only).

---

## 6. Open questions for Santiago to decide

- Which Section II set: O1, O6, O4 (+candour) as debaters propose, or include O2/O3?
- Should C2 and C3 be one combined "analysis" challenge (both debaters) or split?
- Weight of C5: moderate interpretation issue (Critic r2) vs key challenge.
- Relevance 4 or 5; contribution 2 or 2-3.
- Recommendation: Major Revisions, or keep Reject as a stated contingency.
- Check in paper / ask authors: dominance rule per attribute and number of dominant tasks (p. 8); why BI controls are significant (Table 5); result of unreported mixed-model check (p. 15); cost coding (level index vs euros); framing perception of AI vs BI.
- Check sources: Tervonen 2018 full text for the 0-21% wording; de Bekker-Grob 2012 for the "WTT only for significant coefficients" rule; identity of Singla et al. (2025).
- Whether the ICIS 2026 "Completed Research Paper" counts as a working paper for the assignment (earlier open point).
- Gap noted by Judge, not argued by either side: neither side examined the BI Exp2 negative effect (Table 5, p. 10) or the interaction-model specification (p. 11) in depth. Listed only as a question.


---

## Post-verification addendum (14 December 2026, after the full-text check)

Added after the sections above were written; earlier sections are unchanged. The Judge memo's integrity note ("no full text of any cited source was available") applied when it was written. A second pass has since checked 17 of the 40 references against full texts; the evidence is in [../literature/verification-report.md](../literature/verification-report.md). Below are only the arguments whose literature support changed. No score range or recommendation is changed here; those stay Santiago's decision.

| # | Argument | What changed | Source and basis now |
|---|---|---|---|
| A1 | C1 (dominance) | The Critic's "inversion" reading of Tervonen is **confirmed by the full text**, no longer "likely, per abstract". Tervonen's 0-21% is the highest observed share of subjects choosing the *dominated* option (14 studies with data), and it names no exclusion threshold; the paper's "excluded only when dominance levels fell below 21%" has no support in the source. | Tervonen 2018, PDF pp. 3, 7: SUPPORTED / NOT FOUND (paper's wording) |
| A2 | C1 ("far outside the published range") | **Narrowed.** Tervonen also reports *expected* probabilities of choosing the dominated option from 0% to 49% under random utility theory, high when utilities are weak (pp. 7-8), and counts participants, not tasks. The paper does not compute the expected rate for its own design. So 43-49% is outside the observed range but not by itself proof of inattention; the stronger form of the argument is the unreported dominance rule and expected rate. | Tervonen 2018, pp. 2, 7, 8: PARTLY SUPPORTED |
| A3 | C1 / criterion 4 (new point, not raised by either debater) | Jonker 2022 says heuristic users are "harder to detect than random or flatlining behavior" (p. 5; one dominant task detects heuristics with 22-52% sensitivity in the case studies on p. 6). The paper's claim that its cost-only / probability-only checks show robustness "to heuristic-driven responses" (p. 8) therefore rests on a low-sensitivity test. | Jonker 2022: PARTLY SUPPORTED (new) |
| A4 | C3 (WTT) | The rule "WTT only for significant coefficients" attributed to Train (2001) is **not in the five English chapters read** (1, 2, 3, 6, 12). De Bekker-Grob (2012) is still unverified (paywalled). Train does support WTP as a ratio of coefficients, unaffected by scale (ch. 3). | Train 2001: NOT FOUND (partial); de Bekker-Grob: UNVERIFIED |
| A5 | C2 (repeated choices) | Strengthened: Train (book pp. 50-51; ch. 6 section 6.7) says logit can be used on repeated choices only if unobserved factors are independent over choices and gives the mixed-logit panel treatment. The Critic's data-structure request stands on a source now read. | Train 2001: SUPPORTED |
| A6 | C5 / C6 / criterion 5 (attributions) | Strengthened for the Critic: Rai 2020 (full text, 5 pp.) has no "autonomy", "probabilistic", "reversib" or "flexib"; Sting 2024 has no statement that managers tolerate more uncertainty for strategic technologies; Benbya 2021 has no "increased modularity" attribute; Berente 2021 says AI is "not a technology or set of technologies" (partly consistent with the paper, but not a modularity claim); Van Den Berg 2019 is about enterprise-architecture maturity (no "modular"); Farbey 1992 supports only "intangible and uncertain" benefits, not the design argument; the Brynjolfsson et al. working paper has no "trapped". The Optimist's reliance on Rai for reversibility is weakened. These are attribution gaps, not proof the paper's own argument fails. | Rai, Sting, Benbya, Berente, Van Den Berg, Farbey, Brynjolfsson: NOT FOUND / PARTLY SUPPORTED |
| A7 | Reference-list integrity | **Singla et al. (2025)** is very probably the McKinsey (2025) state-of-AI article (first author Alex Singla); the McKinsey page has no statement on cost tolerance. **Kohli & Devaraj** year confirmed as 2004 (MIT OCW list). **Davenport (1989)** title mismatch confirmed ("The Case of the Soft Software Proposal"). Davenport (2013) page title is "Analytics 3.0" (content unverified). Louviere, Chen, McAfee (2024), Raisch & Krakowski confirmed as listed-not-cited / cited-not-listed. | Several; see report |
| A8 | Unchanged | No full text for Queiroz 2024, Bogodistov & Ostern 2019, De Bekker-Grob 2012 or Camerer & Weber 1992. Arguments O3 and C5 (ambiguity) that lean on them remain abstract-based. | UNVERIFIED |

Open questions in section 6 that this answers: Tervonen wording (answered, see A1-A2); identity of Singla (probable, see A7). Still open: de Bekker-Grob's WTT rule.


---

## Post-verification addendum 2 (14 December 2026, after the library PDFs)

Appended after the first addendum; earlier sections and the first addendum are unchanged. Santiago downloaded four papers through the library: Queiroz et al. (2024), De Bekker-Grob et al. (2012), Camerer & Weber (1992) and the published Brynjolfsson, Rock & Syverson (2021). Two of the five files were the same Camerer & Weber PDF. Full text is now checked for 20 of 40 references. Evidence: [../literature/verification-report.md](../literature/verification-report.md), "Update 2". Only arguments whose literature support changed are listed. Scores and the recommendation are not changed here.

| # | Argument | What changed | Source and basis now |
|---|---|---|---|
| B1 | O3 / criterion 5 (Queiroz as closest prior work) | **Confirmed, with a limit.** Queiroz is conceptual: an AI typology on action autonomy and learning autonomy plus propositions on how managers' delegation preferences shape AI appraisal (print p. 682, 690); it says it "does not empirically test our typology or propositions" (p. 697). It is the closest prior work on managers' appraisal of AI investments and focuses on the pre-adoption stage (p. 697). It does not estimate attribute weights, use a DCE, or compare AI with BI, and it has no modularity or probability attribute. So the paper's empirical angle is not anticipated by Queiroz, but the paper does not say what it adds to Queiroz's theory (cited once, p. 13). | Queiroz 2024 full text: SUPPORTED (conceptual; closest prior work) |
| B2 | The paper's novelty claim ("novel insights", p. 15; "extend current research", p. 16) | **Partly narrowed, not removed.** The novelty is empirical (which attributes drive AI vs BI choices), and Queiroz leaves that open. The positioning gap stays: Queiroz splits autonomy into action and learning, the paper uses one three-level autonomy attribute, and its adaptability attribute is close to Queiroz's learning autonomy ("dynamic adaptability", p. 693). A reviewer can ask the authors to map their attributes onto Queiroz's two dimensions. | Queiroz 2024 full text |
| B3 | Paper p. 13 wording on Queiroz | **New minor point.** "Indicate" suggests findings, but Queiroz is theoretical. "Strategic value" does not occur in Queiroz; the supported parts are "risks and uncertainties" and "delegation preferences" (p. 682, 687). | PARTLY SUPPORTED |
| B4 | C3 (WTT only for significant coefficients) | **Resolved against the paper's attribution.** The rule is not in the full text of De Bekker-Grob et al. (no occurrence of "significan") and was not in the Train chapters read. Neither cited source supports it. | De Bekker-Grob 2012 full text: NOT FOUND IN SOURCE |
| B5 | C4 (sample size) | **No change.** De Bekker-Grob states no sample-size norm; the only mention is one study with n = 57 described as "relatively small" for mixed logit (p. 150). C4 stays based on the paper's own numbers. | NOT FOUND IN SOURCE |
| B6 | C1 (dominance / exclusion) | **New context, cuts both ways.** De Bekker-Grob reports that deleting respondents who fail rationality tests "may be inappropriate" and may cause selection bias (p. 152). This supports not excluding, which is what the paper did, but does not address the paper's reading of its 57% / 51% rates. | SUPPORTED (context) |
| B7 | C5 (ambiguity account) | **Critic's reading confirmed.** Camerer & Weber: ambiguity aversion means preferring bets on events one knows more about (p. 325) and paying to avoid ambiguous bets (ambiguity premium, p. 335). The paper's idea that managers "discount the informational weight" of stated success probabilities (p. 4, p. 14) is not in the source. Nuance: ambiguity preference occurs too, mostly at low probabilities and for losses (p. 334-335). Source credibility is a kind of ambiguity (p. 330), which fits the paper's "less verifiable" wording. | Camerer & Weber 1992 full text |
| B8 | "Trapped" state (paper p. 1) | **Confirmed absent in the published version.** No "trap" in the AEJ 2021 article. The J-curve and complementary-investment claims are supported (p. 333-334). | BRS 2021 published: NOT FOUND ("trapped"); SUPPORTED (J-curve) |
| B9 | Still unverified | Bogodistov & Ostern 2019 (the WTT precedent) remains unchecked. | UNVERIFIED |
