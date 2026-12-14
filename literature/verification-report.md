# Verification report: literature claims checked against full texts

Second-pass check requested on 14 December 2026. In the first pass (see [`references.md`](references.md)) every claim about a source rested on an abstract, a book blurb or a teaser. This report re-tests the claims the debate leans on against **full texts that could be obtained legally** (open-access publisher copies, institutional repositories, author copies, open course material). Nothing was taken from Sci-Hub, LibGen or similar sites. The full texts are **not** in this repository (copyright); only short quotes, links to the source type and page numbers are given.

## Results in numbers

| Basis | Count | References |
|---|---|---|
| Full text checked | **17** of 40 | Tervonen 2018; Jonker 2022; Hauber 2016; Hiligsmann 2014; Benbya 2021; Berente 2021; Rai 2020; Van Den Berg 2019; Sting 2024; Brynjolfsson, Rock & Syverson (working-paper version); Brynjolfsson 1993 (working-paper version); Farbey 1992; Ellsberg 1961; Kahneman & Tversky 1979; Verhoef 2021; Chen 2012; McKinsey 2025 (web article) |
| Book: some chapters checked | 1 | Train 2001 (English chapters 1, 2, 3, 6, 12 of 14) |
| Book: not checked | 7 | Agrawal 2018; Christensen 1997; Hensher 2015; Louviere 2000; McAfee & Brynjolfsson 2014; Parker & Benson 1988; Russell & Norvig 2016 |
| Article: abstract, teaser or short extract only (full text paywalled or not retrievable) | 15 | Queiroz 2024; Bogodistov & Ostern 2019; De Bekker-Grob 2012; Camerer & Weber 1992; Kohli & Devaraj 2004; Henfridsson & Bygstad 2013; Haefner 2021; Mithas & Rust 2016; Wamba-Taguimdje 2020; Bacon 1992; Joshi & Pant 2008 (partial extract); Davenport 1989; Davenport 2013; Davenport & Ronanki 2018; Ransbotham 2018 |
| **Total** | **40** | |

Three of the 17 are not the exact version the paper cites: Brynjolfsson, Rock & Syverson is the September 2018 NBER working paper (not the 2021 AEJ article), Brynjolfsson (1993) is the MIT CCS working-paper version (not the CACM article), and Van Den Berg 2019 was read in an author preprint, not the journal PDF. Berente, Sting, Ellsberg, Kahneman, Farbey, McKinsey were read as extracted text without page numbers. Page numbers below are PDF pages of the copy that was read, and Train's book pages are given where the page header shows them.

## Verdict labels

- **SUPPORTED**: the source says what the debate or the paper says it says.
- **PARTLY SUPPORTED**: the source supports part of the claim, or supports it only in a narrower form.
- **CONTRADICTED**: the source says the opposite. (No claim in this check reached this level; the earlier working note that called the Berente attribution "contradicted" was too strong and is corrected here to PARTLY SUPPORTED.)
- **NOT FOUND IN SOURCE**: an extra label for this report. The source was read in full (or the relevant chapters) and the claim is simply not there. This is weaker than CONTRADICTED: the paper may rely on a passage the search missed, or on another version. Each such row names the version read.
- **UNVERIFIED**: no full text available.

## Claim-by-claim table

| # | Claim | Source (version read) | Verdict | Quote and page | Where the debate used it |
|---|---|---|---|---|---|
| 1 | The share of subjects choosing the *dominated* option ranged from 0% to 21% across studies | Tervonen et al. (2018) | **SUPPORTED (with a scope note)** | Abstract, PDF p. 3: "The proportion of subjects in each study that chose the dominated option ranged from 0% to 21%." Body, p. 7: this holds "[i]n the 14 studies that provided additional data" (28 studies had a dominance test); "only a single study with po > 10%". | C1 (critic-r0, critic-r1, optimist-r0, optimist-r1, judge §5, §6) |
| 2 | "No consensus" on how to handle dominance-test results | Tervonen et al. (2018) | **SUPPORTED** | p. 2: "there is no consensus on how to account for them in data analysis and interpretation." | C1 (critic-r1, optimist-r0) |
| 3 | 46% of studies with a dominance test excluded participants | Tervonen et al. (2018) | **SUPPORTED** | p. 3: "In 46% of studies, the dominance test led to the exclusion of participants." | C1 (critic-r0) |
| 4 | Paper p. 8: respondents were "excluded only when dominance levels fell below 21%" (cited to Tervonen) | Tervonen et al. (2018) | **NOT FOUND IN SOURCE (the Critic's "inverted" reading is SUPPORTED)** | Tervonen names no exclusion threshold. 21% is the highest *observed share choosing the dominated option* (p. 3, 7). The paper turns a maximum failure rate into a minimum pass rate. The paper's own figures (57% and 51% choosing the dominant option) mean 43% and 49% chose the dominated option, against 0-21% in Tervonen. | C1 (critic-r0, critic-r1, optimist-r1 "plausible, not verifiable", judge §6 open question) |
| 5 | 43-49% choosing the dominated option is "far outside" the published range | Tervonen et al. (2018) | **PARTLY SUPPORTED** | Outside the observed 0-21% (p. 7). But Tervonen also shows that the *expected* share choosing the dominated option under random utility ranged "from 0% to 49%" (p. 7) and was 49% for a study with "highly insignificant utility estimates" (p. 8), and "[i]n many cases the number of participants failing the test is lower than what is predicted by random utility theory" (p. 2). So a high rate is not automatically proof of inattention; the paper just never computes the expected rate. Also note unit differences: Tervonen counts participants, the paper counts tasks. | C1 (critic-r0 "far outside"; optimist-r0 "depends on design") |
| 6 | Dominance tests are "unreliable screening tests"; the RLH test is more reliable | Jonker et al. (2022) | **SUPPORTED** | Abstract, p. 2: "Dominant and repeated choice tasks are unreliable screening tests and costly in terms of statistical power. The RLH test ... provides a more reliable alternative." Also p. 2: "In all but one scenario, the performance of the dominant and repeated choice tasks was considerably worse than that of the RLH test." | C1 (critic-r0, critic-r1, optimist-r0, judge §5) |
| 7 | Sensitivity and specificity of dominance tests depend on response pattern and design (so a rate alone is not conclusive) | Jonker et al. (2022) | **SUPPORTED** | p. 2 and p. 6: "specificity and sensitivity depend on the type of incorrect response pattern to be detected and on design characteristics". Table p. 6, one dominant task: heuristic sensitivity 34%, 42%, 52% and 22% in the four case studies shown. | C1 (optimist-r0 expected criticism) |
| 8 | Paper p. 8: the cost-only / probability-only checks (Jonker) show findings are "robust to heuristic-driven responses" | Jonker et al. (2022) | **PARTLY SUPPORTED** | Jonker supports heuristic checks as a concept, but p. 5 says sensitivity for respondents who used a heuristic "is considerably lower than that of detecting random or flatlining behavior ... making heuristics harder to detect". A null result of such a check is therefore weak evidence of robustness. | Not argued by either debater: new point for C1 / criterion 4 (see addendum A2) |
| 9 | Conditional logit is one of the most common approaches for DCE data; the ISPOR task force gives a reporting checklist | Hauber et al. (2016) | **SUPPORTED** | p. 2: DCE analysis "... one of the most common approaches ... conditional logit." p. 3: the report "focuses exclusively on item 8 in the checklist (statistical analysis)"; trade-offs include "money equivalence (willingness to pay)". | C2, C3 (critic-r0, judge §5) |
| 10 | WTP/WTT is the ratio of two coefficients (the paper's WTT metric is a standard construct) | Train (2001), chs. 1, 2, 3, 6, 12 | **SUPPORTED (concept)** | Ch. 3, PDF p. 6: "the ratio of coefficients in this example has economic meaning ... the ratio b2/b1 represents the household's willingness to pay for operating-cost reductions." p. 8: ratios "are not affected by the scale parameter". | C3 (critic-r0) |
| 11 | Paper p. 11: WTT is computed "only for levels with statistically significant coefficients", following de Bekker-Grob et al. (2012) and Train (2001) | Train (2001) and de Bekker-Grob et al. (2012) | **NOT FOUND IN SOURCE (Train, 5 of 14 chapters); UNVERIFIED (de Bekker-Grob, paywalled)** | No rule of this kind appears in Train's chapters 1, 2, 3, 6, 12. Chapters 4, 5, 7-11, 13, 14 were not available to us. The de Bekker-Grob review is paywalled. | C3 (critic-r0 "unverified"; judge §6 open question) |
| 12 | Models for repeated choices (logit with independence, mixed logit panel) exist; the paper's two binary regressions do not use them | Train (2001), ch. 3 and ch. 6 | **SUPPORTED** | Ch. 3, PDF pp. 17-18 (book pp. 50-51): "If the unobserved factors that affect decision makers are independent over the repeated choices, then logit can be used to examine panel data in the same way as purely cross-sectional data." Ch. 6 §6.7 (PDF p. 12): "The specification is easily generalized to allow for repeated choices by each sampled decision maker." | C2 (critic-r0) |
| 13 | Benchmark DCE: 257 respondents, efficient design, mixed logit panel | Hiligsmann et al. (2014) | **SUPPORTED** | Abstract, p. 1: "An efficient experimental design was used ... and a mixed logit panel data model was used ... A total of 257 patients ..." | C4 (critic-r0, optimist-r0) |
| 14 | The J-curve is a dynamic, aggregate argument that a one-shot DCE cannot test | Brynjolfsson, Rock & Syverson (WP 2018 version of the 2021 paper) | **SUPPORTED** | p. 3: "initially dipping while the investment rate in unmeasured capital is larger than ... then rising"; p. 1: GPTs "enable and require significant complementary investments". | C5/C6 (critic-r0, critic-r1, optimist-r0) |
| 15 | Paper p. 1: AI as a GPT is often in a "trapped" state (Brynjolfsson et al., 2021) | Brynjolfsson, Rock & Syverson (WP 2018 version) | **NOT FOUND IN SOURCE (this version)** | No occurrence of "trapped" in the 41-page working paper. The published AEJ version (DOI 10.1257/mac.20180386) could differ; check there. | Not argued in the debate: new minor point |
| 16 | Productivity paradox (benefits below expectations) | Brynjolfsson (1993), CCS working-paper version | **SUPPORTED (heading level)** | Sections "The Productivity Paradox -- A Clash of Expectations and Statistics"; four explanations: measurement errors, lags, redistribution, mismanagement. Different version from the CACM article cited. | Context only (opening of the paper) |
| 17 | Berente: autonomy, learning and inscrutability are the three facets of managing AI; inscrutability is not an attribute in the DCE | Berente et al. (2021) | **SUPPORTED** | Introduction: "three related, interdependent facets of AI--autonomy, learning, and inscrutability". (No page numbers in the extracted text.) | C6 (critic-r0, judge) |
| 18 | Paper Table 1: modularity "Included as AI is a collection of capabilities rather than a single technology (Berente et al., 2021)" | Berente et al. (2021) | **PARTLY SUPPORTED** | Berente: AI "is not a technology or set of technologies, but a continually evolving frontier of emerging computing capabilities" and "not a single, discernable thing". That supports "not a single technology". The word "modular" does not occur, and Berente argues AI is not a discrete set of components, which cuts against reading modularity as an AI attribute. | C6 (critic-r0, optimist-r0 on modularity) |
| 19 | Benbya: AI learns, adapts and makes autonomous decisions | Benbya et al. (2021) | **SUPPORTED** | PDF p. 3: AI is "capable of learning, adjusting their behaviours and making autonomous complex decisions". | C6 (critic-r0; paper Table 1) |
| 20 | Paper p. 4: "increased modularity" as an AI property (Benbya et al., 2021) | Benbya et al. (2021) | **NOT FOUND IN SOURCE** | "Modularization of work" appears (p. 12) but as a way work is reorganised, not as a property of AI. No match for "probabilistic" either. | C6 |
| 21 | Paper: autonomy as a "control paradox", ex-ante difficulty of evaluating AI, and reversibility (Rai, 2020) | Rai (2020) | **NOT FOUND IN SOURCE** | No occurrence of "autonomy", "probabilistic", "reversib" or "flexib" in the full 5-page commentary. It is about inscrutability, trust and explainability (p. 1: "This inscrutability can hamper users' trust in the system"). | C5, C6 (critic-r0, critic-r1; optimist-r1 reliance on Rai for reversibility) |
| 22 | "Architecture" in Van Den Berg et al. means enterprise-architecture capability, not system modularity | Van Den Berg et al. (2019) | **SUPPORTED** | p. 2: survey of 142 participants comparing "the EA maturity, the use of EA artifacts in the preparation of IT investments, and the key insights that EA provides". The word "modular" does not occur. The paper's own p. 14 wording ("enterprise architecture maturity and structured IT evaluation") is accurate; the stretch is using it to support architectural *criteria* such as modularity. (Author preprint, not the journal PDF.) | C6, criterion 5 (critic-r0) |
| 23 | Managers tolerate greater uncertainty in strategically critical or disruptive technologies (Sting et al., 2024) | Sting et al. (2024) | **NOT FOUND IN SOURCE** | No "toleran..." or risk-appetite statement. Closest: "digital disruption is a process fraught with uncertainty". | C5 (critic-r0, judge) |
| 24 | Prospect theory: risk-averse for gains, risk-seeking when high uncertainty and high reward (paper p. 4) | Kahneman & Tversky (1979) | **PARTLY SUPPORTED** | Abstract: certainty effect "contributes to risk aversion in choices involving sure gains and to risk seeking in choices involving sure losses"; "Overweighting of low probabilities may contribute to the attractiveness of both insurance and gambling." The step to "transformative" managerial investments is the paper's extension, not Kahneman & Tversky's claim. | C5 (secondary) |
| 25 | Ambiguity (Ellsberg) is distinct from risk; ambiguity reduces confidence in stated probabilities | Ellsberg (1961) | **SUPPORTED** | Section I: "the ambiguity of this information, a quality depending on the amount, type, reliability and 'unanimity' of information, and giving rise to one's degree of 'confidence' in an estimate of relative likelihoods." (Replaces the earlier "headings only" basis.) Camerer & Weber (1992) is paywalled and still abstract-based. | C5 (critic-r0, critic-r2) |
| 26 | Excluding returns is justified because subjects would favour high-return projects (Farbey et al., 1992) | Farbey, Land & Targett (1992) | **PARTLY SUPPORTED** | Supports only that strategic IT benefits are "intangible and uncertain" (introduction). The sample of 16 decisions were "in the main ... evaluated by a variant on the Return on Investment (ROI) method or not evaluated at all". Nothing about a design effect of showing returns. | C6 (critic-r0, optimist-r1 "argued ... even if abstract does not support") |
| 27 | Singla et al. (2025), cited p. 14 for managers tolerating higher initial costs, is a missing reference | McKinsey (2025) web article | **Reference identity RESOLVED (probable); claim NOT FOUND IN SOURCE** | The McKinsey page lists authors "Alex Singla, Alexander Sukharevsky, Bryce Hall, Lareina Yee, and Michael Chui". So "Singla et al. (2025)" is very probably the McKinsey state-of-AI article listed under the corporate name. The fetched page (about 19 kB) contains no statement on cost tolerance for long-term outcomes. Christensen (1997) is a book (unchecked). | C5 and integrity table (critic-r0, judge §6 "identity of Singla") |
| 28 | Kohli & Devaraj is dated 2008 in the paper | Kohli & Devaraj (2004) | **SUPPORTED (year error confirmed)** | MIT OpenCourseWare reading list: "Kohli, Rajiv, and Sarv Devaraj. 'Realizing the Business Value of Information Technology Investments: An Organizational Process.' MIS Quarterly Executive 3, no. 1 (2004): 53-68." The paper cites 2008 in text (pp. 3, 4, 14) and in the list (p. 16). Content claims still abstract-based. | Integrity (critic-r0 V, judge) |
| 29 | Davenport (1989) title in the list differs from the source | Davenport (1989), hbr.org | **SUPPORTED (mismatch confirmed)** | HBR page: "The Case of the Soft Software Proposal" (May-June 1989). Paper list: "The Case of the Software Proposal". | Integrity (critic-r0 V) |
| 30 | Davenport (2013) title in the list differs from the source | Davenport (2013), hbr.org | **SUPPORTED (page title differs); content UNVERIFIED** | The URL's page is titled "Analytics 3.0"; the paper's title ("In the new era, big data will power consumer products and services") does not appear on the free page. The paper's claim that BI tools handle structured data from data warehouses is not visible in the teaser. Chen et al. (2012, p. 3) does describe BI&A 1.0 as data "mostly structured, collected by companies through various legacy systems", but is not cited at that point. | Integrity; C6 attribute framing |
| 31 | Chen et al. (2012), Louviere et al. (2000) and McKinsey (2025) are listed but not cited; McAfee (2024) and Raisch & Krakowski (2021) are cited but not listed | Paper text vs list | **SUPPORTED** | Re-checked by searching the paper text: no in-text citation of Chen, Louviere; McKinsey appears only in the list; McAfee (2024) is cited on p. 1 and Raisch & Krakowski (2021) on p. 2, with no list entry (only McAfee & Brynjolfsson 2014 is listed). Typo "Willigness" in the Bogodistov & Ostern entry also confirmed (list, paper p. 16). | Integrity (critic-r0 V, optimist-r1, judge §3) |
| 32 | Digital transformation changes the metrics used to calibrate performance | Verhoef et al. (2021) | **SUPPORTED** | Abstract, p. 2: digital transformation "bears consequences for the metrics used to calibrate performance". | Context only |
| 33 | Traditional cost-benefit evaluation applies where use cases are predictable (paper p. 3) | Joshi & Pant (2008) | **PARTLY SUPPORTED (abstract-level)** | Only an abstract-length extract was readable: "Use of strict financial evaluation criteria is suggested for discretionary projects." | Context only |

## Debate claims that stay UNVERIFIED (full text paywalled or not retrievable)

| Source | What the debate says about it | Argument IDs |
|---|---|---|
| Queiroz, Anand & Baird (2024) | Closest AI-appraisal work (action vs learning autonomy; conceptual; positioned only on p. 13) | O3, criterion 5, C6 |
| Bogodistov & Ostern (2019) | DCE + WTT precedent in IS; models indirect organisational costs | O1, O3, C6 |
| De Bekker-Grob et al. (2012) | Source of the "WTT only for significant coefficients" rule; field moving to efficient designs | C3, C4 |
| Camerer & Weber (1992) | Ambiguity aversion (preferring known-probability bets) | C5 |

The complete list to download through the Maastricht University library is in the next section.

## How the checks were done

- Full texts were found through the Unpaywall API, OpenAlex, Semantic Scholar's open-access field, publisher open-access pages and institutional repositories. PDFs were converted with `pdftotext`, and claims were located by searching for key words and reading the surrounding passage.
- "Not found" results were obtained by searching for several word stems (for example "autonom", "modular", "toleran", "trapped"), then reading the sections that could plausibly contain the claim.
- Page numbers: the paper's printed page = its PDF page minus 1 (see `references.md`). For the sources read here, the page is the PDF page of the copy that was read.
- The checks are mine as an AI assistant, not Santiago's. Before relying on any quote in the review, Santiago should re-open the page in the source himself.

## Still to download via the Maastricht University library (most important first)

These items could not be read in full by the assistant. They are ordered by how much the debate leans on them.

1. Queiroz, M., Anand, A., & Baird, A. (2024). Manager appraisal of artificial intelligence investments. *Journal of Management Information Systems, 41*(3), 682-707. DOI 10.1080/07421222.2024.2376383  
   *Why:* closest prior work; the debate's positioning argument (O3, criterion 5) rests on an abstract. Check what it proposes and whether it is conceptual.

2. Bogodistov, Y., & Ostern, N. (2019). Digitization at any cost? Willingness to trade efficiency for organizational, human, and relational costs. *AMCIS 2019*. https://aisel.aisnet.org/amcis2019/org_transformation_is/org_transformation_is/9/ (open access; our fetcher was blocked, so a browser download should work)  
   *Why:* the paper's WTT precedent and closest IS DCE; check its sign conventions and its numeraire.

3. De Bekker-Grob, E. W., Ryan, M., & Gerard, K. (2012). Discrete choice experiments in health economics: A review of the literature. *Health Economics, 21*(2), 145-172. DOI 10.1002/hec.1697  
   *Why:* does it contain the "WTT only for significant coefficients" rule the paper attributes to it (C3)?

4. Camerer, C., & Weber, M. (1992). Recent developments in modeling preferences: Uncertainty and ambiguity. *Journal of Risk and Uncertainty, 5*(4), 325-370. DOI 10.1007/BF00122575  
   *Why:* the ambiguity account (C5); whether ambiguity predicts discounting of a stated probability.

5. Kohli, R., & Devaraj, S. (2004). Realizing the business value of information technology investments: An organizational process. *MIS Quarterly Executive, 3*(1), 53-68. https://aisel.aisnet.org/misqe/vol3/iss1/6/ (open access; blocked for our fetcher)  
   *Why:* does it support judging AI and BI "on the same generic dimensions" (paper p. 4)? The year error (2008 vs 2004) is already confirmed.

6. Brynjolfsson, E., Rock, D., & Syverson, C. (2021). The productivity J-curve: How intangibles complement general purpose technologies. *American Economic Journal: Macroeconomics, 13*(1), 333-372. DOI 10.1257/mac.20180386  
   *Why:* published version, to check for the word "trapped" (paper p. 1); we only read the 2018 working paper.

7. Brynjolfsson, E. (1993). The productivity paradox of information technology. *Communications of the ACM, 36*(12), 66-77. DOI 10.1145/163298.163309 (Unpaywall lists the ACM PDF as open; blocked for our fetcher)  
   *Why:* we read the working-paper version only.

8. Train, K. E. (2001). *Discrete choice methods with simulation* (2nd ed.), chapters 4, 5, 7-11, 13, 14. DOI 10.1017/CBO9780511805271. The author's site eml.berkeley.edu/books/choice2nd/ has chapter PDFs.  
   *Why:* we read chapters 1, 2, 3, 6, 12 only; check any rule on significance of coefficients when computing willingness to pay.

9. Haefner, N., Wincent, J., Parida, V., & Gassmann, O. (2021). Artificial intelligence and innovation management: A review, framework, and research agenda. *Technological Forecasting and Social Change, 162*, 120392. DOI 10.1016/j.techfore.2020.120392 (open access per Unpaywall)  
   *Why:* the paper cites it both for a strategic-benefit heuristic (p. 3) and as a baseline for impact (p. 14).

10. Henfridsson, O., & Bygstad, B. (2013). The generative mechanisms of digital infrastructure evolution. *MIS Quarterly, 37*(3), 907-931. DOI 10.25300/MISQ/2013/37.3.11  
   *Why:* the paper uses it for modularity-style scaling (p. 14); the abstract does not mention modularity.

11. Mithas, S., & Rust, R. T. (2016). How information technology strategy and investments influence firm performance: Conjecture and empirical evidence. *MIS Quarterly, 40*(1), 223-245. https://www.jstor.org/stable/26628391  
   *Why:* used for strategy over purely financial criteria (p. 3).

12. Wamba-Taguimdje, S.-L., Fosso Wamba, S., Kala Kamdjoug, J. R., & Tchatchouang Wanko, C. E. (2020). Influence of artificial intelligence (AI) on firm performance: The business value of AI-based transformation projects. *Business Process Management Journal, 26*(7), 1893-1924. DOI 10.1108/BPMJ-10-2019-0411  
   *Why:* cited with Haefner for investments under uncertainty (p. 3).

13. Bacon, C. J. (1992). The use of decision criteria in selecting information systems/technology investments. *MIS Quarterly, 16*(3), 335-353. DOI 10.2307/249532  
   *Why:* source of the cost / impact / probability attribute logic (Table 1).

14. Joshi, K., & Pant, S. (2008). Development of a framework to assess and guide IT investments: An analysis based on a discretionary-mandatory classification. *International Journal of Information Management, 28*(3), 181-193. DOI 10.1016/j.ijinfomgt.2007.09.002  
   *Why:* we only read an abstract-length extract.

15. Davenport, T. H. (2013). Analytics 3.0. *Harvard Business Review* (December 2013). https://hbr.org/2013/12/analytics-30; Davenport, T. H., & Ronanki, R. (2018). Artificial intelligence for the real world. *Harvard Business Review* (January-February 2018). https://hbr.org/2018/01/artificial-intelligence-for-the-real-world; Davenport, T. H. (1989). The case of the soft software proposal. *Harvard Business Review* (May-June 1989). https://hbr.org/1989/05/the-case-of-the-soft-software-proposal; Ransbotham, S., et al. (2018). Artificial intelligence in business gets real. *MIT Sloan Management Review* (free registration).  
   *Why:* only teasers read; check the claims on BI vs AI and on the autonomy attribute.

16. Books, if the library has them: Louviere, J. J., Hensher, D. A., Swait, J. D., & Adamowicz, W. (2000), *Stated choice methods*, DOI 10.1017/CBO9780511753831 (listed but not cited in the paper); Hensher, D. A., Rose, J. M., & Greene, W. H. (2015), *Applied choice analysis*, DOI 10.1017/CBO9781316136232; Agrawal, Gans & Goldfarb (2018), *Prediction machines*; Christensen (1997), *The innovator's dilemma*; McAfee & Brynjolfsson (2014), *The second machine age*; Parker & Benson (1988), *Information economics*; Russell & Norvig (2016), *AI: A modern approach*  
   *Why:* lowest priority: they are background for the paper's framing, and no debate argument depends on a specific page.
