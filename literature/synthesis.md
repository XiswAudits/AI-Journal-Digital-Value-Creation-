# Synthesis: cross-cutting themes for the debate agents

Eight themes that recur across the digest ([references.md](references.md)) and the course material ([course-links.md](course-links.md)). Each is a *line of argument to test against the paper*, not a settled verdict. Page numbers are the paper's printed pages. Items marked "check" are reviewer observations from reading the paper that must be verified before use.

## 1. Stated preferences, small convenience sample, split groups
- 63 usable respondents (34 AI, 29 BI), recruited via LinkedIn and the author's network (p. 6-7); 7 choice tasks each (441 total).
- Digest links: Hiligsmann (2014, n = 257 with efficient design), de Bekker-Grob (2012), Louviere (2000; stated vs. revealed), the paper's own limitation (p. 14).
- Argue: how far can group-level conclusions about "AI vs BI logic" go with ~30 per arm and no balance check (p. 15)?

## 2. Internal-validity checks look weak and are partly mis-read
- Dominant alternative chosen in 57% (AI) and 51% (BI) of dominant tasks (p. 8): that means 43-49% chose the dominated option in a forced choice.
- Tervonen (2018) reports 0-21% choosing the dominated option; Jonker (2022) says dominance tests are unreliable and recommends the RLH test.
- Argue: attention/noise problem vs. the paper's "compensatory decision-making" explanation.

## 3. Specification versus DCE good practice
- Binary logistic regressions run separately for AI and BI (p. 9) instead of conditional/mixed logit on choice sets; no opt-out; random-draw design (p. 6).
- Digest links: Hauber (2016, ESTIMATE checklist), Train (2001), Hensher (2015), Hiligsmann (2014), de Bekker-Grob (2012).
- Check: the unit of analysis (alternatives vs. tasks) is unclear; respondent-level controls (gender, role, experience) should not have identifiable effects when each task contributes one chosen and one unchosen alternative, yet some are significant in the BI model (Table 5).
- Check: the AI-vs-BI difference is argued from which coefficients are significant in each model; no pooled model with technology interactions is tested (p. 15 admits this). Comparing a dummy-coded top level (Mod3) with a per-level continuous cost term (Imp_cost) for H2 is also not like-for-like.

## 4. Construct validity of attributes and what is missing
- Attributes: autonomy, adaptability, modularity, cost, expected impact, success probability. Financial *returns* are excluded (p. 5), so cost cannot be read as a trade-off against benefit; respondents may infer returns from cost (check: price-as-signal).
- Berente (2021) names autonomy, learning and inscrutability; *inscrutability/explainability* (Rai 2020) is not an attribute. Queiroz (2024) separates action and learning autonomy.
- "Fully autonomous BI" may be an unrealistic scenario; there is no manipulation check that respondents saw AI and BI as different.

## 5. Theory-to-citation fit
- Several sources seem to be stretched: Rai (2020) for autonomy and reversibility; Van Den Berg (2019) enterprise architecture used for system modularity; Sting (2024) for uncertainty tolerance; Christensen (1997) for cost tolerance; Kahneman and Tversky for risk-seeking under transformative rewards.
- Reference-list integrity problems (uncited entries, missing entries, year/title mismatches) are listed in references.md.
- Argue both ways: is this carelessness, or reasonable use of general theory? Cite digest entries, not hunches.

## 6. Complementarity, J-curve and the productivity paradox
- The theory (Brynjolfsson et al. 2021; Kohli & Devaraj; McKinsey 2025 on workflow redesign) says AI value arises from complements and over time, but the DCE is static and complements are "not explicitly modeled" (p. 5).
- Course link: Oz (2005), Sambamurthy & Zmud ch. 5, Peppard & Bastien (2024) on why digital investments fail.
- Argue: does the cost-as-commitment story (pp. 13-14) follow from the data, or is it unsupported speculation? Compare with Davenport & Ronanki (2018, a costly AI moonshot that failed) and Keil et al. (2000, escalation of commitment).

## 7. Hypotheses, results and interpretive flexibility
- H1 gets "weak, non-conclusive support" (p. 11, interaction p = .075) but the same page says impact findings "contradict" H1; H2 partial; H3 unsupported.
- The discussion then builds explanations not measured in the study: risk mitigation through reversibility, ambiguity discounting, cost as readiness signal, hype-cycle fear of missing out (pp. 13-15). These are mutually hard to distinguish with the data.
- Argue: is the "architecture-first, reversibility" account a sound theoretical contribution or post-hoc storytelling? What study would separate the accounts?

## 8. Contribution, positioning and potential
- Closest prior work: Queiroz et al. (2024) conceptual propositions, Bogodistov & Ostern (2019) DCE on digitization trade-offs, Raisch & Krakowski (2021) automation-augmentation paradox (not in the reference list). Positioning relative to these is thin.
- Strengths to credit: clear RQ, randomized split-sample AI vs BI comparison, candid limitations section, interaction tests, honest handling of WTT with a non-significant denominator.
- Appendix D criteria 8-9 (contribution and potential contribution): what would raise it – larger and more systematic sample, conditional or mixed logit, pooled interaction tests, field data, explicit modelling of complements.
