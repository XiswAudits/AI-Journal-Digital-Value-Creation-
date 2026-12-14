# Literature digest: every reference in the paper's list

Paper under review: Santos Gabriel, V. S. (2026). *Valuing the Uncertain: Identifying AI Investment Preferences in Organizations.* ICIS 2026 Proceedings. https://aisel.aisnet.org/icis2026/orgstrategy/orgstrategy/3

**Purpose.** Shared background knowledge for the Critic, Optimist and Judge agents (see [`../agents/`](../agents/)). For each of the **40 entries** in the paper's reference list: where and how the paper uses it, what the source says (paraphrased from the abstract or open material, never invented), and 1-2 *debate hooks*.

**Honesty rules used while building this file**
- Every finding is paraphrased from the material named in *Source basis*. Where only a book blurb, table of contents or teaser was available, the entry says so and does not claim more.
- "Debate hooks" are *prompts for arguments to be checked against the paper and the source*, not verified faults. A hook that says "verify" means the abstract could not confirm the paper's attribution.
- Page numbers are the paper's **printed** page numbers (PDF page = printed page + 1). They were located by searching the paper's text for the in-text citation.
- The paper PDF and syllabus are **not** in this repository (copyright); only short quotes are used.

## Source-basis summary

| Basis | Entries |
|---|---|
| Book blurb / TOC / description only | 8 |
| Abstract only | 25 |
| Partial text | 3 |
| Landing-page teaser only | 3 |
| Abstract limited to headings | 1 |
| **Not found at all** | 0 |

**Update, 14 December 2026 (second pass).** The table and the sentence above describe the *first pass*, which had no full texts. In the second pass, 17 of the 40 references were checked against a full text (20 of 40 after the library PDFs, see verification-report.md, Update 2) (plus 5 of 14 English chapters of Train 2001); 8 books and 15 articles remained unchecked or abstract-only (12 articles after the library PDFs). Each entry below now ends with a **Verification** line, and every checked claim is in [verification-report.md](verification-report.md). Where a Verification line disagrees with the earlier *Core argument*, *Flag* or *Debate hooks* text, the Verification line is the newer and better-grounded one. The first-pass text is left as it was so the journal stays honest about what was known when.

## Reference-list integrity checks (found while matching in-text citations to the list)

| Issue | Detail |
|---|---|
| Listed but never cited in the text | Chen et al. (2012); Louviere et al. (2000); McKinsey & Company (2025) under that name |
| Cited in text but not in the list | McAfee (2024) (p. 1); Raisch & Krakowski (2021) (p. 2); Singla et al. (2025) (p. 14) – see appendix |
| Second-pass note on Singla et al. (2025) | The McKinsey page names Alex Singla as first author, so this citation is very probably the McKinsey (2025) entry listed under the corporate name; the two integrity rows then describe one mismatch, not two. |
| Year mismatch | Kohli & Devaraj is cited as 2008 in text and list; the AISeL record (MIS Quarterly Executive vol. 3, iss. 1) is 2004 |
| Title mismatch | Davenport (1989) is titled "The Case of the *Soft* Software Proposal" on hbr.org; Davenport (2013) at the given URL is titled "Analytics 3.0" |

## Entries (alphabetical, as in the paper's list)

### Agrawal, A., Gans, J., & Goldfarb, A. (2018)

- **Full citation:** Agrawal, A., Gans, J., & Goldfarb, A. (2018). *Prediction machines: The simple economics of artificial intelligence*. Harvard Business Review Press.
- **Where / how the paper uses it:** p. 4 (H3 rationale: AI lowers the cost of prediction but not the risk of wrong predictions); p. 5 (justifies the impact vs. success-probability trade-off).
- **Core argument or finding:** Only the table of contents could be retrieved (chapters such as "The value of judgment", "Fully automated decision-making", "Managing AI risk"). The book's thesis is the economics of cheap prediction; that thesis is *not* verified here beyond the chapter titles.
- **Source basis:** Blurb/table of contents only
- **Debate hooks:**
  1. Support: AI as a prediction technology fits the paper's framing of success probability as a key AI risk parameter.
  2. Challenge: the book's chapter structure puts *judgment* and workflow redesign at the centre of value; the paper's attribute set has no judgment/human-oversight attribute beyond a three-level autonomy item.
- **Verification (14 Dec 2026, second pass):** Book, not checked. No legal full text; the attribution (AI lowers the cost of prediction, not the risk of a wrong prediction) stays unverified.

### Bacon, C. J. (1992)

- **Full citation:** Bacon, C. J. (1992). The use of decision criteria in selecting information systems/technology investments. *MIS Quarterly, 16*(3), 335. https://doi.org/10.2307/249532
- **Where / how the paper uses it:** pp. 1, 2, 5 (financial vs. strategic criteria; Table 1 grounds *implementation costs* and *probability of success*).
- **Core argument or finding:** A survey of 80 organisations: senior executives said which of 15 criteria they use to choose among competing IS/IT projects and ranked them. Support for explicit business objectives and response to competitive systems were important; financial criteria were used by most, but the extent of analysis "leaves room for improvement".
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: classic grounding for combining financial and strategic criteria.
  2. Challenge: Bacon had 15 criteria and stated (self-reported) use in 1992 for general IS/IT; the paper picks three and treats them as complete for AI. Also a 33-year-old source carries most of the criteria argument.
- **Verification (14 Dec 2026, second pass):** Abstract only, full text paywalled (JSTOR; DOI 10.2307/249532; Unpaywall: closed). Listed in `verification-report.md` for library download.

### Benbya, H., Pachidi, S., & Jarvenpaa, S. L. (2021)

- **Full citation:** Benbya, H., Pachidi, S., & Jarvenpaa, S. L. (2021). Special issue editorial: Artificial intelligence in organizations: Implications for information systems research. *Journal of the Association for Information Systems, 22*(2), 281–303. https://doi.org/10.17705/1jais.00662
- **Where / how the paper uses it:** pp. 1–5 (AI is probabilistic/adaptive; modularity, autonomy, adaptability; Table 1 grounds *adaptability*).
- **Core argument or finding:** Editorial arguing that AI technologies differ from other digital technologies, raising tensions and research opportunities along four capabilities: automation, engagement, insight/decision making and innovation.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: legitimate IS anchor for "AI is different from traditional IT".
  2. Challenge: the abstract does not mention modularity, autonomy or adaptability as managerial-evaluation attributes; the paper leans on this editorial for several distinct claims (pp. 1–5). Check the full text before accepting those attributions. An editorial is also agenda-setting, not evidence.
- **Verification (14 Dec 2026, second pass):** Full text checked (Cambridge repository, submitted version). SUPPORTED: AI is "capable of learning, adjusting their behaviours and making autonomous complex decisions" (PDF p. 3). NOT FOUND: "increased modularity" as a property of AI ("modularization of work", p. 12, is about work).

### Berente, N., Gu, B., Recker, J., & Santhanam, R. (2021)

- **Full citation:** Berente, N., Gu, B., Recker, J., & Santhanam, R. (2021). Managing artificial intelligence. *MIS Quarterly, 45*(3), 1433–1450. https://doi.org/10.25300/MISQ/2021/16274
- **Where / how the paper uses it:** pp. 2–5 (socio-technical framing; Table 1 grounds *modularity*).
- **Core argument or finding:** Special-issue introduction: managing AI means managing three interdependent facets – autonomy, learning and inscrutability – at an ever-moving frontier of computational advances; the authors show how the frontier shifted over time and place the issue's studies within it.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: autonomy and learning map to the paper's *autonomy* and *adaptability* attributes.
  2. Challenge: *inscrutability* (explainability/opacity) is one of Berente's three facets but is not an attribute in the DCE – a possible omitted attribute. The abstract does not mention *modularity*, yet Table 1 cites Berente for it; verify in the full text.
- **Verification (14 Dec 2026, second pass):** Full text checked (open-access MISQ special-issue introduction; extracted text, no page numbers). SUPPORTED: three facets autonomy, learning, inscrutability. PARTLY SUPPORTED for "collection of capabilities, not a single technology" (Berente: "not a technology or set of technologies, but a continually evolving frontier of emerging computing capabilities"); "modularity" as an AI attribute is not in the source.

### Bogodistov, Y., & Ostern, N. (2019)

- **Full citation:** Bogodistov, Y., & Ostern, N. (2019). Digitization at any cost? Willingness to trade efficiency for organizational, human, and relational costs. *Americas Conference on Information Systems*, Cancún. https://aisel.aisnet.org/amcis2019/org_transformation_is/org_transformation_is/9/
- **Where / how the paper uses it:** p. 11 (willingness-to-trade metric).
- **Core argument or finding:** Uses a discrete choice experiment in which participants trade off digitization projects that combine efficiency gains with indirect (organizational, human, relational) costs; the aim is to show how companies weigh efficiency against typically overlooked indirect costs.
- **Source basis:** Abstract only (OpenAlex / AISeL)
- **Debate hooks:**
  1. Support: direct IS precedent for a DCE and a willingness-to-trade metric on digital projects.
  2. Challenge: it models indirect/organizational costs explicitly, whereas the paper says complementary organizational costs are "not explicitly modeled" (p. 5). The paper could have used the precedent to include them. Also not positioned as prior DCE work in the IS investment literature (literature-review gap).
- **Verification (14 Dec 2026, second pass):** Abstract only. The AISeL record is open access but was blocked for our fetcher; download in a browser or via the library.

### Brynjolfsson, E. (1993)

- **Full citation:** Brynjolfsson, E. (1993). The productivity paradox of information technology. *Communications of the ACM, 36*(12), 66–77. https://doi.org/10.1145/163298.163309
- **Where / how the paper uses it:** p. 2 (IT productivity paradox; value of AI contingent on complements).
- **Core argument or finding:** IT and productivity are widely discussed but little understood: computing power rose by more than two orders of magnitude since 1970 while productivity, especially in services, seemed to stagnate. The article cautions that "a shortfall of evidence is not necessarily evidence of a shortfall" and aims to summarise what is and is not known.
- **Source basis:** Partial text (introduction of the MIT CCS working-paper version, read via web)
- **Debate hooks:**
  1. Support: the paradox is the course's starting point (Solow) and motivates why ex-ante value is hard to see.
  2. Challenge: the article is about *measured* productivity; the paper converts it into a claim that the paradox "persists because benefits are contingent on adaptation" (p. 2) without evidence of its own. Only the introduction was read here; the article's full list of explanations was not verified.
- **Verification (14 Dec 2026, second pass):** Full text checked, **other version**: MIT CCS working paper "The Productivity Paradox of Information Technology: Review and Assessment" (HTML), not the CACM article. SUPPORTED at heading level (paradox as a clash of expectations and statistics; four explanations).

### Brynjolfsson, E., Rock, D., & Syverson, C. (2021)

- **Full citation:** Brynjolfsson, E., Rock, D., & Syverson, C. (2021). The productivity J-curve: How intangibles complement general purpose technologies. *American Economic Journal: Macroeconomics, 13*(1), 333–372. https://doi.org/10.1257/mac.20180386
- **Where / how the paper uses it:** pp. 1–3, 5, 13, 14 (complementary investments; AI as GPT; the "trapped" state; cost as a signal of commitment).
- **Core argument or finding:** General-purpose technologies like AI require significant, often intangible and poorly measured complementary investments. A model shows productivity growth is under-estimated in a GPT's early years and over-estimated later (the productivity J-curve); adjusting for computer-related intangibles raises US TFP by 15.9% by the end of 2017.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: strongest theoretical anchor for why managers might not treat cost as a pure disutility.
  2. Challenge: the J-curve is a dynamic, aggregate-productivity argument; a one-shot stated-choice experiment cannot test it. The paper's explanation that higher cost "signals" complementary investment (pp. 13, 14) is speculation not tested by any variable. The quoted word "trapped" does not appear in the abstract – verify wording and page.
- **Verification (14 Dec 2026, library PDF):** Full text checked, **published AEJ version** (40 pp.). SUPPORTED: GPTs like AI "enable and require significant complementary investments" (print p. 333); J-curve as measurement error in TFP growth (p. 334). NOT FOUND: "trapped" (0 occurrences), as in the working paper.

### Camerer, C., & Weber, M. (1992)

- **Full citation:** Camerer, C., & Weber, M. (1992). Recent developments in modeling preferences: Uncertainty and ambiguity. *Journal of Risk and Uncertainty, 5*(4), 325–370. https://doi.org/10.1007/BF00122575
- **Where / how the paper uses it:** p. 4 (risk vs. ambiguity as an alternative to prospect theory for H3).
- **Core argument or finding:** Reviews evidence and theories on ambiguity in subjective expected utility. People prefer to bet on events they know more about even with beliefs held constant, i.e. they are averse to ambiguity (uncertainty about probability).
- **Source basis:** Abstract only (publisher page, Springer)
- **Debate hooks:**
  1. Support: legitimate alternative account for why stated success probabilities may matter less for a novel technology.
  2. Challenge: ambiguity *aversion* predicts that ambiguous options are penalised, not that the attribute is ignored; a non-significant coefficient (p = .097, n = 34 AI respondents) is weak evidence for "discounting the informational weight". The DCE states numeric probabilities, so there is no manipulated ambiguity.
- **Verification (14 Dec 2026, library PDF):** Full text checked (published version, 46 pp.). SUPPORTED: ambiguity aversion = preferring bets on events one knows more about (abstract, print p. 325); ambiguity can come from source credibility (p. 6 / print p. 330). NOT FOUND: the paper's idea that ambiguity makes managers "discount the informational weight" of a stated probability; the reviewed evidence is about preferring or paying to avoid ambiguous bets.

### Chen, H., Chiang, R. H. L., & Storey, V. C. (2012)

- **Full citation:** Chen, H., Chiang, R. H. L., & Storey, V. C. (2012). Business intelligence and analytics: From big data to big impact. *MIS Quarterly, 36*(4), 1165. https://doi.org/10.2307/41703503
- **Where / how the paper uses it:** Listed in the reference list but **no in-text citation was found** in the paper.
- **Core argument or finding:** Introduces a framework for the evolution, applications and research areas of business intelligence and analytics, defining BI&A 1.0, 2.0 and 3.0 by characteristics and capabilities, plus a bibliometric study and a map of challenges.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: could ground the claim that BI is a mature reference technology.
  2. Challenge: Chen et al. describe BI&A as an evolving family (1.0–3.0), so "BI = descriptive reporting" (p. 4) is a simplification; and the uncited entry is a reference-list hygiene point.
- **Verification (14 Dec 2026, second pass):** Full text checked (author copy, eller.arizona.edu, 25 pp.). BI&A 1.0 = mostly structured data from legacy systems, data warehousing as foundation (PDF p. 3). Listed in the paper but never cited: confirmed.

### Christensen, C. M. (1997)

- **Full citation:** Christensen, C. M. (1997). *The innovator's dilemma: When new technologies cause great firms to fail*. Harvard Business Review Press.
- **Where / how the paper uses it:** p. 3 (H1 rationale), p. 14 ("previous work argues managers may tolerate higher initial costs").
- **Core argument or finding:** Per the publisher's chapter description, the book explains why well-managed firms that listen to customers and invest aggressively still lose market dominance, and introduces sustaining vs. disruptive technologies. It is about incumbent failure, not about willingness to pay for strategic upside.
- **Source basis:** Publisher description of the introduction chapter only
- **Debate hooks:**
  1. Support: general backing for why firms must invest in uncertain disruptive technologies.
  2. Challenge: the description does not support the specific claim that managers accept higher implementation costs for strategic impact; it may even be an argument for *resisting* such investments when customers do not demand them. Weak support for H1.
- **Verification (14 Dec 2026, second pass):** Book, not checked. The "tolerate higher initial costs" attribution stays unverified.

### Davenport, T. (1989)

- **Full citation:** Davenport, T. (1989). The case of the software proposal. *Harvard Business Review, 67*(3), 12–24.
- **Where / how the paper uses it:** p. 2 (debate on whether ROI/NPV suffice for IT projects).
- **Core argument or finding:** The HBR page title is "The Case of the **Soft** Software Proposal" (May–June 1989): a fictional case in which a CIO at an insurance company is about to request $1 million for an expert system and the approval looks uncertain.
- **Source basis:** Landing-page teaser only (hbr.org)
- **Flag:** Title in the paper's list ("Software Proposal") differs from the HBR title ("Soft Software Proposal").
- **Debate hooks:**
  1. Support: shows that appraisal controversies around "intelligent" systems are decades old.
  2. Challenge: a discussion case, not empirical evidence; title in the reference list differs from the HBR title, and an expert-system precedent undercuts the paper's claim that AI investment appraisal is a *new* problem.
- **Verification (14 Dec 2026, second pass):** Landing-page teaser only (HBR paywalled). Title mismatch CONFIRMED on hbr.org: "The Case of the Soft Software Proposal" (May-June 1989).

### Davenport, T. H. (2013)

- **Full citation:** Davenport, T. H. (2013). In the new era, big data will power consumer products and services. *Harvard Business Review*. https://hbr.org/2013/12/analytics-30
- **Where / how the paper uses it:** p. 3 (BI tools extract, query and report structured data from warehouses).
- **Core argument or finding:** The URL leads to the HBR article "Analytics 3.0" (December 2013), which describes eras of analytics: before big data (1.0), after big data (2.0), and a newer era. Only the teaser text was read.
- **Source basis:** Landing-page teaser only (hbr.org)
- **Flag:** The title in the reference list does not match the page title "Analytics 3.0"; check the intended source.
- **Debate hooks:**
  1. Support: a practitioner source for BI as the earlier analytics era.
  2. Challenge: the article's own framing is of analytics eras that keep evolving; a trade-magazine piece is a thin basis for the claim that BI is "mature, transparent" in cost, risk and value (p. 2).
- **Verification (14 Dec 2026, second pass):** Landing-page teaser only (HBR paywalled). Page title is "Analytics 3.0"; the paper's title does not appear on the free page; the "structured data from data warehouses" claim is not visible in the teaser.

### Davenport, T. H., & Ronanki, R. (2018)

- **Full citation:** Davenport, T. H., & Ronanki, R. (2018). Artificial intelligence for the real world. *Harvard Business Review*. https://hbr.org/2018/01/artificial-intelligence-for-the-real-world
- **Where / how the paper uses it:** p. 5, Table 1 (grounds *autonomy*: "AI enables autonomous decision-making").
- **Core argument or finding:** Practitioner article (HBR, Jan–Feb 2018) recounting MD Anderson's "moon shot" of using IBM Watson for cancer treatment advice, put on hold in 2017 after costs topped $62 million with no patient use, while smaller cognitive projects succeeded. Its subtitle advises not to start with moon shots.
- **Source basis:** Landing-page teaser only (hbr.org)
- **Debate hooks:**
  1. Support: autonomy and risk are real concerns in AI projects.
  2. Challenge: the article's cautionary example is an expensive, ambitious AI project that failed – directly at odds with reading high cost as a positive signal of commitment (pp. 13–14). Also a practitioner piece used to ground a theoretical attribute.
- **Verification (14 Dec 2026, second pass):** Teaser only (HBR paywalled). Not checked beyond the teaser.

### De Bekker-Grob, E. W., Ryan, M., & Gerard, K. (2012)

- **Full citation:** De Bekker-Grob, E. W., Ryan, M., & Gerard, K. (2012). Discrete choice experiments in health economics: A review of the literature. *Health Economics, 21*(2), 145–172. https://doi.org/10.1002/hec.1697
- **Where / how the paper uses it:** p. 11 (calculate willingness-to-trade only for significant coefficients).
- **Core argument or finding:** Updates a review of health DCEs to cover 2001–2008 (114 studies). Trends: fewer attributes, more choice sets, move to statistically efficient designs and flexible econometric models; reporting by odds ratios and probabilities increases; interactions, risk explanations and external validity remain research needs.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: legitimises DCE practice and odds-ratio reporting.
  2. Challenge: the review highlights efficient designs and flexible econometric models as the direction of the field; the paper uses random-draw choice sets (p. 6) and binary logistic regressions (p. 9). The abstract does not state the "WTT only for significant coefficients" rule that the paper attributes to it – verify.
- **Verification (14 Dec 2026, library PDF):** Full text checked (published version, 28 pp.). NOT FOUND: the "WTT only for significant coefficients" rule (no occurrence of "significan") and any DCE sample-size norm. SUPPORTED: shift toward efficient designs and flexible models (PDF p. 1 / print p. 145). Also: deleting respondents who fail rationality tests "may be inappropriate" (p. 8 / print p. 152).

### Ellsberg, D. (1961)

- **Full citation:** Ellsberg, D. (1961). Risk, ambiguity, and the Savage axioms. *The Quarterly Journal of Economics, 75*(4), 643. https://doi.org/10.2307/1884324
- **Where / how the paper uses it:** pp. 4, 14 (ambiguity as explanation for the non-significant success-probability effect).
- **Core argument or finding:** The retrievable abstract is only the section headings ("Are there uncertainties that are not risks?", etc.). The paper's well-known thesis – people treat ambiguous uncertainty differently from risk – is consistent with the Camerer & Weber abstract but was not read from Ellsberg's text here.
- **Source basis:** Abstract limited to section headings (source thesis taken from Camerer & Weber abstract)
- **Debate hooks:**
  1. Support: classic reference for ambiguity.
  2. Challenge: Ellsberg's evidence concerns choices among bets with unknown vs. known probabilities; it predicts avoidance of the ambiguous option, not irrelevance of a stated probability. The experiment never varies ambiguity.
- **Verification (14 Dec 2026, second pass):** Full text checked (JSTOR scan on dklevine.com; extracted text, printed pp. 643-669). SUPPORTED: ambiguity as "a quality depending on the amount, type, reliability and 'unanimity' of information". Replaces the earlier "headings only" basis.

### Farbey, B., Land, F., & Targett, D. (1992)

- **Full citation:** Farbey, B., Land, F., & Targett, D. (1992). Evaluating investments in IT. *Journal of Information Technology, 7*(2), 109–122. https://doi.org/10.1177/026839629200700207
- **Where / how the paper uses it:** p. 5 (reason for excluding financial returns from the design).
- **Core argument or finding:** Looks at how organisations appraise IT investments: the different roles of evaluation, what is done in practice, and what might be done given the range of techniques; proposes a speculative heuristic for matching an evaluation method to the situation.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: evaluation methods depend on the situation, which supports studying preference structure per technology.
  2. Challenge: the abstract does not say that including returns "would lead subjects to consistently favor" high-return projects. Excluding returns removes the central term of an investment decision, so the cost coefficient cannot be read as a cost/benefit trade-off.
- **Verification (14 Dec 2026, second pass):** Full text checked (AISeL repository, submitted version). PARTLY SUPPORTED: strategic IT has "intangible and uncertain" benefits; 16 decisions mostly appraised by ROI variants or not at all. It does not make the paper's argument about showing returns in a DCE.

### Haefner, N., Wincent, J., Parida, V., & Gassmann, O. (2021)

- **Full citation:** Haefner, N., Wincent, J., Parida, V., & Gassmann, O. (2021). Artificial intelligence and innovation management: A review, framework, and research agenda. *Technological Forecasting and Social Change, 162*, 120392. https://doi.org/10.1016/j.techfore.2020.120392
- **Where / how the paper uses it:** p. 3 (strategic benefits as heuristics under uncertainty), p. 14 (impact as a baseline expectation).
- **Core argument or finding:** Draws on the Carnegie School and behavioural theory of the firm to review implications of AI/ML for innovation management, outlines a framework for the extent to which AI can replace humans in the innovation process, and sets a research agenda.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: a respectable AI-and-management review.
  2. Challenge: the paper cites it twice for opposite purposes – strategic benefit as a heuristic (H1 rationale, p. 3) and impact as "a baseline expectation" that explains why impact is *not* significant (p. 14). The abstract supports neither claim directly.
- **Verification (14 Dec 2026, second pass):** Abstract only. Open access per Unpaywall, but both copies were blocked for our fetcher; download in a browser.

### Hauber, A. B., González, J. M., Groothuis-Oudshoorn, C. G. M., Prior, T., Marshall, D. A., Cunningham, C., IJzerman, M. J., & Bridges, J. F. P. (2016)

- **Full citation:** Hauber, A. B., González, J. M., Groothuis-Oudshoorn, C. G. M., Prior, T., Marshall, D. A., Cunningham, C., IJzerman, M. J., & Bridges, J. F. P. (2016). Statistical methods for the analysis of discrete choice experiments: A report of the ISPOR conjoint analysis good research practices task force. *Value in Health, 19*(4), 300–315. https://doi.org/10.1016/j.jval.2016.04.004
- **Where / how the paper uses it:** p. 11 (using success probability as the denominator for willingness-to-trade).
- **Core argument or finding:** Task-force report that helps researchers choose among methods for analysing DCE data: it walks through a simple method and conditional logit (a common approach), describes alternatives with strengths and weaknesses, and presents the ESTIMATE checklist for justifying, describing and interpreting the analysis.
- **Source basis:** Abstract only (ISPOR page)
- **Debate hooks:**
  1. Support: authoritative methods guidance the paper itself invokes.
  2. Challenge: the report's baseline is conditional logit, whereas the paper uses binary logistic regressions (p. 9) and says it could not estimate the standard model (p. 15). The ESTIMATE checklist offers a ready test of the paper's reporting; the unit of analysis (alternatives vs. choice tasks) is unclear in the paper.
- **Verification (14 Dec 2026, second pass):** Full text checked (pure.eur.nl). SUPPORTED: conditional logit "one of the most common approaches" (PDF p. 2); report covers checklist item 8 (statistical analysis) and trade-offs such as willingness to pay (p. 3).

### Henfridsson, O., & Bygstad, B. (2013)

- **Full citation:** Henfridsson, O., & Bygstad, B. (2013). The generative mechanisms of digital infrastructure evolution. *MIS Quarterly, 37*(3), 907–931. https://doi.org/10.25300/MISQ/2013/37.3.11
- **Where / how the paper uses it:** p. 14 (modular, loosely coupled architectures increase generativity).
- **Core argument or finding:** A critical-realist, multi-method study (an in-depth case at a Scandinavian airline plus a case survey of 41 digital infrastructure cases) identifying three generative mechanisms of infrastructure evolution – adoption, innovation, scaling – and the configurations that lead to successful evolution.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: a high-status IS paper on how digital architectures evolve.
  2. Challenge: the abstract does not mention modularity or loose coupling and is about what happens inside infrastructures, not about what managers *prefer* when buying. It supports the paper only by analogy.
- **Verification (14 Dec 2026, second pass):** Abstract only. The Warwick repository record offered no accessible PDF; check via the library.

### Hensher, D. A., Rose, J. M., & Greene, W. H. (2015)

- **Full citation:** Hensher, D. A., Rose, J. M., & Greene, W. H. (2015). *Applied choice analysis* (2nd ed.). Cambridge University Press. https://doi.org/10.1017/CBO9781316136232
- **Where / how the paper uses it:** p. 5 (attribute and level development per accepted DCE practice).
- **Core argument or finding:** Textbook on modelling and forecasting choices; the 2nd edition adds ordered choice, scaled MNL, generalized mixed logit, latent class models, group decision making, heuristics and attribute-processing strategies, expected utility and prospect-theoretic applications.
- **Source basis:** Publisher blurb only
- **Debate hooks:**
  1. Support: standard reference for DCE design and estimation.
  2. Challenge: the blurb lists heterogeneity-aware models (mixed logit, latent class) and attribute-processing strategies – tools that the small, heterogeneous sample (n = 63) would need; the paper uses neither. Prospect-theoretic choice modelling is covered, relevant for H3.
- **Verification (14 Dec 2026, second pass):** Book, not checked.

### Hiligsmann, M., Dellaert, B. G., Dirksen, C. D., Van Der Weijden, T., Goemaere, S., Reginster, J.-Y., Watson, V., & Boonen, A. (2014)

- **Full citation:** Hiligsmann, M., Dellaert, B. G., Dirksen, C. D., Van Der Weijden, T., Goemaere, S., Reginster, J.-Y., Watson, V., & Boonen, A. (2014). Patients' preferences for osteoporosis drug treatment: A discrete-choice experiment. *Arthritis Research & Therapy, 16*(1), R36. https://doi.org/10.1186/ar4465
- **Where / how the paper uses it:** p. 11 (willingness-to-trade metric).
- **Core argument or finding:** A DCE with 257 patients choosing between two hypothetical unlabelled drug treatments (plus opt-out) across five attributes, built with an efficient design and analysed with a mixed logit panel model; patients preferred higher effectiveness and lower cost and were willing to trade efficacy for better levels of other attributes; preferences varied significantly across patients.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: demonstrates trade-off reporting in a published DCE.
  2. Challenge: a useful benchmark – 257 respondents, efficient design, opt-out, panel mixed logit and explicit heterogeneity vs. 63 respondents, random design, forced choice, binary logit and no heterogeneity analysis.
- **Verification (14 Dec 2026, second pass):** Full text checked (BMC open access). SUPPORTED: efficient design, mixed logit panel model, 257 patients (abstract, p. 1).

### Jonker, M. F., Roudijk, B., & Maas, M. (2022)

- **Full citation:** Jonker, M. F., Roudijk, B., & Maas, M. (2022). The sensitivity and specificity of repeated and dominant choice tasks in discrete choice experiments. *Value in Health, 25*(8), 1381–1389. https://doi.org/10.1016/j.jval.2022.01.015
- **Where / how the paper uses it:** p. 8 (dominance test and heuristic checks as internal-validity tools).
- **Core argument or finding:** Reviews the most used internal-validity tests in DCEs (dominant and repeated choice tasks) and tests them in four new data collections against a mixed logit benchmark. Their sensitivity and specificity depend on the response pattern and design; in all but one scenario they performed considerably worse than the root-likelihood (RLH) test, so the authors call them unreliable screening tests that cost statistical power.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: confirms dominance tests are commonly used.
  2. Challenge: the cited source *warns against relying on* dominance tests and recommends the RLH test. The paper's observed dominance rates (57% AI, 51% BI) are near chance and are explained away rather than diagnosed.
- **Verification (14 Dec 2026, second pass):** Full text checked (pure.eur.nl). SUPPORTED: "Dominant and repeated choice tasks are unreliable screening tests ... The RLH test ... provides a more reliable alternative" (PDF p. 2). Heuristic users are "harder to detect than random or flatlining behavior" (p. 5), which weakens the paper's heuristic-check claim.

### Joshi, K., & Pant, S. (2008)

- **Full citation:** Joshi, K., & Pant, S. (2008). Development of a framework to assess and guide IT investments: An analysis based on a discretionary–mandatory classification. *International Journal of Information Management, 28*(3), 181–193. https://doi.org/10.1016/j.ijinfomgt.2007.09.002
- **Where / how the paper uses it:** p. 2 (cost–benefit frameworks suit predictable use cases).
- **Core argument or finding:** Proposes classifying IT projects along a discretionary–mandatory dimension (four types) and matching evaluation methods to type. Strict financial criteria are suggested for discretionary projects, financial risk analysis is needed, and riskier non-mandatory projects should face higher acceptance standards.
- **Source basis:** Abstract only (academia.edu copy)
- **Debate hooks:**
  1. Support: grounds the traditional cost-benefit logic that BI choices follow.
  2. Challenge: a normative framework that says riskier discretionary projects need *higher* standards sits at odds with the AI result that cost and success probability do not matter. The paper never says whether its scenarios are discretionary or mandatory.
- **Verification (14 Dec 2026, second pass):** Partial text only (abstract-length extract). "Use of strict financial evaluation criteria is suggested for discretionary projects." Full text paywalled.

### Kahneman, D., & Tversky, A. (1979)

- **Full citation:** Kahneman, D., & Tversky, A. (1979). Prospect theory: An analysis of decision under risk. *Econometrica, 47*(2), 263. https://doi.org/10.2307/1914185
- **Where / how the paper uses it:** pp. 4, 13 (managers risk-averse for operational gains, risk-seeking for transformative upside).
- **Core argument or finding:** Critiques expected utility theory and develops prospect theory: value is assigned to gains and losses rather than final assets, the value function is concave for gains and convex for losses (steeper for losses), probabilities are replaced by decision weights, people show a certainty effect and overweight low probabilities.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: the standard behavioural frame for choices under risk.
  2. Challenge: prospect theory ties risk-seeking to *losses* and to overweighted *low* probabilities; "risk-seeking when rewards are transformative" is not its core prediction. The theory was built on individuals' choices among risky prospects, not on IT managers' investment decisions (p. 13 presents it as prior research on IT investment).
- **Verification (14 Dec 2026, second pass):** Full text checked (dklevine.com copy; extracted text, no page numbers). PARTLY SUPPORTED: risk aversion for gains, risk seeking for losses, overweighting of low probabilities; the step to managerial "transformative" investments is the paper's own extension.

### Kohli, R., & Devaraj, S. (2004)

- **Full citation:** Kohli, R., & Devaraj, S. (2004). Realizing the business value of information technology investments: An organizational process. *MIS Quarterly Executive, 3*(1), 6. https://aisel.aisnet.org/misqe/vol3/iss1/6/
- **Where / how the paper uses it:** pp. 3, 4, 14 (complementary assets; generic investment dimensions for AI and BI).
- **Core argument or finding:** Presents the AIAC framework (Alignment, Involvement, Analysis, Communication) for planning, implementing, evaluating and institutionalising IT payoffs. Central themes: payoffs are the whole organisation's responsibility, management of payoffs starts before the investment and continues after, and payoffs depend on creating and exploiting complementary assets.
- **Source basis:** Abstract only (AISeL page)
- **Flag:** Year mismatch: paper says 2008; AISeL record (vol. 3, iss. 1) is 2004.
- **Debate hooks:**
  1. Support: backs the complementary-asset argument and the need to think beyond selection.
  2. Challenge: the paper cites it as 2008 in text and list, but the AISeL record gives 2004 (vol. 3, iss. 1). A framework for post-investment payoff management does not obviously show that AI and BI can be judged on "the same generic dimensions" (p. 4). A DCE captures only the selection stage.
- **Verification (14 Dec 2026, second pass):** **Year confirmed 2004** (MIT OpenCourseWare reading list: MIS Quarterly Executive 3, no. 1, pp. 53-68). Full text not retrieved (open access on AISeL; blocked for our fetcher). Content claims remain abstract-based.

### Louviere, J. J., Hensher, D. A., Swait, J. D., & Adamowicz, W. (2000)

- **Full citation:** Louviere, J. J., Hensher, D. A., Swait, J. D., & Adamowicz, W. (2000). *Stated choice methods: Analysis and applications* (1st ed.). Cambridge University Press. https://doi.org/10.1017/CBO9780511753831
- **Where / how the paper uses it:** Listed in the reference list but **no in-text citation was found**.
- **Core argument or finding:** Graduate/practitioner guide to stated preference methods: controlled experiments with hypothetical choices rather than revealed market choices, from experimental design to econometric modelling, including combining revealed and stated data.
- **Source basis:** Publisher blurb only
- **Debate hooks:**
  1. Support: the standard source for stated-choice methods.
  2. Challenge: uncited in the text; its guidance on experimental design and on combining stated and revealed data speaks directly to the paper's stated-preference limitation (p. 14).
- **Verification (14 Dec 2026, second pass):** Book, not checked. Listed but never cited in the paper: confirmed.

### McAfee, A., & Brynjolfsson, E. (2014)

- **Full citation:** McAfee, A., & Brynjolfsson, E. (2014). *The second machine age: Work, progress, and prosperity in a time of brilliant technologies*. W.W. Norton & Company.
- **Where / how the paper uses it:** p. 2 (paradox amplified because value depends on learning capacity, adaptability and complementary change).
- **Core argument or finding:** Trade book on digital technologies reinventing life and the economy; the publisher blurb stresses large "bounty" alongside disruption. The specific claim the paper attributes to it was not verified.
- **Source basis:** Publisher blurb only
- **Debate hooks:**
  1. Support: popular framing of the digital transformation context.
  2. Challenge: a trade book offers no test of managerial appraisal; a weak anchor for the claim about AI value depending on learning capacity and complements.
- **Verification (14 Dec 2026, second pass):** Book, not checked.

### McKinsey & Company. (2025)

- **Full citation:** McKinsey & Company. (2025). The state of AI in 2025: Agents, innovation, and transformation. https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai
- **Where / how the paper uses it:** Listed in the reference list but **no in-text citation by this name** – the text cites "Singla et al., 2025" (p. 14), which is probably this report (see appendix below).
- **Core argument or finding:** Global survey summary (5 Nov 2025): most organisations are still experimenting or piloting (nearly two-thirds have not begun scaling AI enterprise-wide); 62% at least experiment with AI agents; 64% say AI enables innovation but only 39% report enterprise-level EBIT impact; high performers set growth/innovation objectives in addition to efficiency, and many redesign workflows.
- **Source basis:** Partial text (McKinsey summary page read via web)
- **Debate hooks:**
  1. Support: contemporary evidence that value comes from redesigning workflows rather than from tools alone.
  2. Challenge: high performers set growth or innovation objectives – i.e. the impact attribute *does* matter in practice, contrary to the null result for expected impact. The survey also gives base rates to compare with the paper's sample (collected Oct 2025–Feb 2026).
- **Verification (14 Dec 2026, second pass):** Full text of the web article checked (about 19 kB of extracted text, no page numbers). Authors: Alex Singla, Alexander Sukharevsky, Bryce Hall, Lareina Yee, Michael Chui, so "Singla et al. (2025)" is very probably this article. NOT FOUND: any statement that managers tolerate higher initial costs for long-term outcomes.

### Mithas, S., & Rust, R. T. (2016)

- **Full citation:** Mithas, S., & Rust, R. T. (2016). How information technology strategy and investments influence firm performance: Conjecture and empirical evidence. *MIS Quarterly, 40*(1), 223–245. https://www.jstor.org/stable/26628391
- **Where / how the paper uses it:** p. 2 (IT strategy and investments positively affect performance, "particularly when aligned with strategy").
- **Core argument or finding:** With data from 300+ US firms, IT strategic emphasis (revenue expansion, cost reduction, or a dual emphasis) moderates the link between IT investment and firm performance. At mean IT investment, dual-emphasis firms have higher Tobin's Q but similar profitability; dual-emphasis firms show stronger IT–performance links, and ambidexterity pays off more at higher investment levels.
- **Source basis:** Abstract only (MISQ page)
- **Debate hooks:**
  1. Support: archival evidence that strategic emphasis moderates IT value.
  2. Challenge: the paper compresses this into "strategy over purely financial criteria"; the finding is about *dual* revenue-and-cost emphasis. The paper could use such firm-level evidence to triangulate its stated-preference results.
- **Verification (14 Dec 2026, second pass):** Abstract only, full text paywalled (JSTOR/MISQ).

### Parker, M. M., & Benson, R. J. (1988)

- **Full citation:** Parker, M. M., & Benson, R. J. (1988). *Information economics: Linking business performance to information technology* (3rd ed.). Prentice-Hall.
- **Where / how the paper uses it:** pp. 1, 2, 3, 5, Table 1 (strategic criteria; grounds *expected impact*).
- **Core argument or finding:** Table of contents only: chapters on cost-benefit analysis, information economics tools, value linking and acceleration, business-domain values and risks, technology-domain values and risks, and applying the approach in a corporate decision process. The book's actual arguments were not read.
- **Source basis:** Table of contents only (OpenAlex)
- **Debate hooks:**
  1. Support: the TOC shows a multi-criteria value-and-risk approach (business and technology domains), consistent with combining financial and strategic criteria.
  2. Challenge: it is a 1988 book on pre-AI IT and covers many more value and risk dimensions than three attributes; the paper's research model leans on it four times for a 2026 AI claim.
- **Verification (14 Dec 2026, second pass):** Book, not checked.

### Queiroz, M., Anand, A., & Baird, A. (2024)

- **Full citation:** Queiroz, M., Anand, A., & Baird, A. (2024). Manager appraisal of artificial intelligence investments. *Journal of Management Information Systems, 41*(3), 682–707. https://doi.org/10.1080/07421222.2024.2376383
- **Where / how the paper uses it:** p. 13 (cited in the discussion as complementing the results).
- **Core argument or finding:** A conceptual paper: develops an AI classification along *action autonomy* and *learning autonomy*, and propositions on how managers' delegation preferences influence AI investment appraisal, drawing on business value of AI, agentic IS appraisal and time-situated agency. It sets an agenda for AI investment appraisal research.
- **Source basis:** Abstract only (OpenAlex / Semantic Scholar)
- **Debate hooks:**
  1. Support: the closest prior work on managers' AI investment appraisal; the paper's results could be framed as an empirical test of these propositions.
  2. Challenge: Queiroz et al. split autonomy into two dimensions and tie appraisal to delegation preferences; the paper's single three-level autonomy item blurs this. The work appears only in the discussion, not in hypothesis development – a literature-review/positioning gap. It is conceptual, so it cannot "indicate" empirical findings.
- **Verification (14 Dec 2026, library PDF):** Full text checked (published JMIS version, 27 pp.). SUPPORTED: action autonomy vs learning autonomy, 2 x 2 typology (PDF p. 10 / print p. 690); conceptual, propositions not empirically tested (p. 2, p. 17 / print p. 697). PARTLY SUPPORTED: the paper's p. 13 paraphrase ("indicate ... strategic value"); "strategic value" does not occur, and the source reports no findings. Closest prior work on managers' AI investment appraisal, but theoretical and about delegation preferences, not attribute trade-offs.

### Rai, A. (2020)

- **Full citation:** Rai, A. (2020). Explainable AI: From black box to glass box. *Journal of the Academy of Marketing Science, 48*(1), 137–141. https://doi.org/10.1007/s11747-019-00710-5
- **Where / how the paper uses it:** pp. 1, 4, 6, 13, 14 (probabilistic outputs; "control paradox" of autonomy; control and flexibility under uncertainty).
- **Core argument or finding:** A short commentary: many ML systems are inscrutable, which can hamper user trust and hide algorithmic bias; explainable AI (XAI) provides visibility into how a system decides and can strengthen trust and model improvement. It discusses how to achieve explainability and the accuracy–explainability trade-off for marketing applications.
- **Source basis:** Partial text (open Springer page, introduction read; the word "autonomy" did not occur in the fetched text)
- **Debate hooks:**
  1. Support: legitimate source on inscrutability and trust.
  2. Challenge: the commentary is about explainability, not about autonomy or a "control paradox" – yet the paper uses it for autonomy (pp. 4, 14) and for managers valuing reversibility (p. 13). Mis-attribution risk for several central arguments; inscrutability itself is not an attribute in the DCE.
- **Verification (14 Dec 2026, second pass):** Full text checked (Springer open-access PDF, 5 pp.). NOT FOUND IN SOURCE: "autonomy", "probabilistic", "reversib", "flexib"; the commentary is about inscrutability, trust and explainability (PDF p. 1).

### Ransbotham, S., Gerbert, P., Reeves, M., Kiron, D., & Spira, M. (2018)

- **Full citation:** Ransbotham, S., Gerbert, P., Reeves, M., Kiron, D., & Spira, M. (2018). Artificial intelligence in business gets real. *MIT Sloan Management Review*. https://sloanreview.mit.edu/projects/artificial-intelligence-in-business-gets-real/
- **Where / how the paper uses it:** p. 5 (AI projects often characterised by greater uncertainty).
- **Core argument or finding:** Report from MIT SMR's 2018 global executive study: "Pioneer" organisations are pulling ahead by deepening their commitment to AI and focusing on revenue-generating applications over cost savings, positioning them to gain benefits at scale.
- **Source basis:** Abstract/summary only (OpenAlex)
- **Debate hooks:**
  1. Support: practitioner evidence that leaders commit deeply to AI.
  2. Challenge: the summary stresses revenue-generating focus, i.e. impact matters to leaders – at odds with the null impact effect; it does not mention uncertainty. Eight years old for a 2025–26 sample.
- **Verification (14 Dec 2026, second pass):** Teaser only (MIT SMR, free registration). Not checked.

### Russell, S. J., & Norvig, P. (2016)

- **Full citation:** Russell, S. J., & Norvig, P. (2016). *Artificial intelligence: A modern approach* (3rd ed., Global ed.). Pearson.
- **Where / how the paper uses it:** p. 3 (AI learns from data, adapts and supports autonomous decision-making).
- **Core argument or finding:** General AI textbook. The retrievable text was the introduction of an earlier (1995) edition, which frames AI as understanding and building intelligent entities; nothing was read from the 3rd edition.
- **Source basis:** Introduction text of an earlier edition only
- **Debate hooks:**
  1. Support: standard definitional source for AI.
  2. Challenge: a computer-science textbook is a thin source for claims about managerial value, modularity or adaptability as investment criteria.
- **Verification (14 Dec 2026, second pass):** Book, not checked.

### Sting, F. J., Tarakci, M., & Recker, J. (2024)

- **Full citation:** Sting, F. J., Tarakci, M., & Recker, J. (2024). Performance implications of digital disruption in strategic competition. *MIS Quarterly, 48*(3), 1263–1278. https://doi.org/10.25300/MISQ/2024/17999
- **Where / how the paper uses it:** p. 4 (decision-makers tolerate greater uncertainty in strategically critical or disruptive technologies).
- **Core argument or finding:** Using NK-model simulations, shows that a digital disruption strategy can be effective for relative performance at the expense of absolute performance gains, and explores market and competitor conditions in which firms should or should not choose disruption over adaptation.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: strategic-competition logic of disruption.
  2. Challenge: the abstract is about firm performance trade-offs in simulations, not about managers' *tolerance for uncertainty*; if anything, disruption may lower absolute performance, which supports a cautious (hedging) reading.
- **Verification (14 Dec 2026, second pass):** Full text checked (open-access MISQ copy; extracted text, no page numbers). NOT FOUND: any statement that decision-makers tolerate more uncertainty for strategically critical technologies. Closest: "digital disruption is a process fraught with uncertainty".

### Tervonen, T., Schmidt-Ott, T., Marsh, K., Bridges, J. F. P., Quaife, M., & Janssen, E. (2018)

- **Full citation:** Tervonen, T., Schmidt-Ott, T., Marsh, K., Bridges, J. F. P., Quaife, M., & Janssen, E. (2018). Assessing rationality in discrete choice experiments in health: An investigation into the use of dominance tests. *Value in Health, 21*(10), 1192–1197. https://doi.org/10.1016/j.jval.2018.04.1822
- **Where / how the paper uses it:** p. 8 (dominance tests; "dominance rates vary"; the 21% threshold).
- **Core argument or finding:** Reviews 112 health DCEs from 2015: 25% included a dominance test; the share of subjects choosing the *dominated* option ranged from 0% to 21% across studies, and in 46% of those studies the test led to exclusions. The authors note there is no consensus on how to account for dominance-test results.
- **Source basis:** Abstract only (Semantic Scholar)
- **Debate hooks:**
  1. Support: dominance tests are common.
  2. Challenge: the 0–21% range refers to respondents choosing the **dominated** option. The paper reports choosing the dominant option in 57% (AI) and 51% (BI) of dominant tasks, i.e. 43–49% chose the dominated one – far outside that range and near coin-flip in a forced two-option choice. The paper's "excluded only below 21%" wording appears to invert this.
- **Verification (14 Dec 2026, second pass):** Full text checked (LSHTM accepted manuscript, 24 pp.). PARTLY SUPPORTED: 0-21% choosing the dominated option holds in the 14 studies with data (p. 7); expected rates reached 49% (p. 7-8); no exclusion threshold of 21% is stated.

### Train, K. E. (2001)

- **Full citation:** Train, K. E. (2001). *Discrete choice methods with simulation* (2nd ed.). Cambridge University Press. https://doi.org/10.1017/CBO9780511805271
- **Where / how the paper uses it:** p. 11 (calculating willingness-to-trade).
- **Core argument or finding:** Textbook on discrete choice methods: logit, GEV (nested, cross-nested), probit and mixed logit, plus Bayesian procedures and, in the 2nd edition, endogeneity and EM algorithms.
- **Source basis:** Publisher blurb only
- **Debate hooks:**
  1. Support: standard methods reference.
  2. Challenge: it centres on models (e.g. mixed logit) that handle repeated choices per respondent; the paper does not model the panel structure of 7 tasks per respondent.
- **Verification (14 Dec 2026, second pass):** Book: English chapters 1, 2, 3, 6 and 12 of 14 checked (author's site). SUPPORTED: WTP as ratio of coefficients (ch. 3); panel/repeated-choice treatment (book pp. 50-51, ch. 6 §6.7). NOT FOUND: "WTT only for significant coefficients" in these chapters; the other chapters are unchecked.

### Van Den Berg, M., Slot, R., Van Steenbergen, M., Faasse, P., & van Vliet, H. (2019)

- **Full citation:** Van Den Berg, M., Slot, R., Van Steenbergen, M., Faasse, P., & van Vliet, H. (2019). How enterprise architecture improves the quality of IT investment decisions. *Journal of Systems and Software, 152*, 134–150. https://doi.org/10.1016/j.jss.2019.02.053
- **Where / how the paper uses it:** p. 13 (architectural considerations improve technology investment decisions).
- **Core argument or finding:** A survey of 142 participants compares top- and bottom-quartile organisations: top-quartile ones have higher enterprise architecture (EA) maturity, use more EA artifacts when preparing IT investments (especially diagnostic and actionable ones), and get more strategic insights from EA. The authors propose a conceptual model with seven propositions.
- **Source basis:** Abstract only (Semantic Scholar)
- **Debate hooks:**
  1. Support: links architecture to better IT investment decisions.
  2. Challenge: "architecture" here means an organisation's *enterprise architecture* capability, not the modularity of a given AI system; using it to back preferences for modular AI is an equivocation. Associational survey evidence, not causal.
- **Verification (14 Dec 2026, second pass):** Full text checked (author preprint, 26 pp., not the journal PDF). SUPPORTED: study is about EA maturity and EA artifacts in IT-investment preparation (PDF p. 2); the word "modular" does not occur.

### Verhoef, P. C., Broekhuizen, T., Bart, Y., Bhattacharya, A., Qi Dong, J., Fabian, N., & Haenlein, M. (2021)

- **Full citation:** Verhoef, P. C., Broekhuizen, T., Bart, Y., Bhattacharya, A., Qi Dong, J., Fabian, N., & Haenlein, M. (2021). Digital transformation: A multidisciplinary reflection and research agenda. *Journal of Business Research, 122*, 889–901. https://doi.org/10.1016/j.jbusres.2019.09.022
- **Where / how the paper uses it:** p. 1 (digital transformation raises competitive pressure; opening motivation).
- **Core argument or finding:** Identifies three stages (digitization, digitalization, digital transformation), growth strategies and required assets and capabilities, argues that transformation needs specific organisational structures and changes the metrics used to calibrate performance, and offers a research agenda.
- **Source basis:** Abstract only (OpenAlex)
- **Debate hooks:**
  1. Support: broad context and the point that performance metrics change.
  2. Challenge: generic motivation citation; not specific to investment appraisal or AI.
- **Verification (14 Dec 2026, second pass):** Full text checked (pure.rug.nl). SUPPORTED: digital transformation "bears consequences for the metrics used to calibrate performance" (PDF p. 2).

### Wamba-Taguimdje, S.-L., Fosso Wamba, S., Kala Kamdjoug, J. R., & Tchatchouang Wanko, C. E. (2020)

- **Full citation:** Wamba-Taguimdje, S.-L., Fosso Wamba, S., Kala Kamdjoug, J. R., & Tchatchouang Wanko, C. E. (2020). Influence of artificial intelligence (AI) on firm performance: The business value of AI-based transformation projects. *Business Process Management Journal, 26*(7), 1893–1924. https://doi.org/10.1108/BPMJ-10-2019-0411
- **Where / how the paper uses it:** p. 3 (strategic benefits as heuristic for evaluating AI investments).
- **Core argument or finding:** Uses the theory of IT capabilities and a review of 500 case studies taken from vendor websites (IBM, AWS, Cloudera, Nvidia, etc.) to analyse the influence of AI-enabled transformation projects on firm performance at organisational and process levels.
- **Source basis:** Abstract only (Semantic Scholar; the findings part was cut off)
- **Debate hooks:**
  1. Support: links AI projects to performance via IT capability theory.
  2. Challenge: vendor-published case studies are selected successes; the abstract does not support the claim that managers use strategic impact as a *heuristic* when evaluating AI investments.
- **Verification (14 Dec 2026, second pass):** Abstract only, full text paywalled (Emerald; DOI 10.1108/BPMJ-10-2019-0411; Unpaywall: closed).

## Appendix: cited in the text but missing from the reference list

### McAfee (2024) – paper p. 1
- **Paper's use:** AI as a general-purpose technology that can reshape industries.
- **Likely source (not certain):** McAfee's 2024 report on the economic impact of generative AI ("Generally Faster"), described by MIT Sloan (6 Aug 2024): generative AI shows the three general-purpose-technology traits – rapid improvement, pervasiveness and complementary innovation – and may spread faster than earlier GPTs.
- **Source basis:** Partial text (MIT Sloan summary article read via web); the report itself was not read.
- **Debate hooks:** (1) Not in the reference list, so the claim cannot be traced. (2) The source concerns *generative* AI as a GPT, whereas the DCE defines AI as decision support; the scope differs.

### Raisch & Krakowski (2021) – paper p. 2
- **Paper's use:** scope statement that AI decision support is studied "regardless of whether the decision authority lies with humans or AI".
- **Likely source:** Raisch, S., & Krakowski, S. (2021). Artificial intelligence and management: The automation–augmentation paradox. *Academy of Management Review, 46*(1).
- **Core argument (abstract, OpenAlex):** automation (machines take over a task) and augmentation (humans collaborate with machines) are interdependent across time and space and cannot be neatly separated; overemphasising either fuels reinforcing cycles with negative outcomes; organisations should take a broader perspective that handles both.
- **Source basis:** Abstract only. (The year of the OpenAlex record is the 2020 online-first version.)
- **Debate hooks:** (1) Missing from the list. (2) Directly relevant to the *autonomy* attribute: the paradox suggests that the manual / semi-autonomous / fully autonomous levels are not a clean one-dimensional scale, which could explain the non-significant AI autonomy effects.

### Singla et al. (2025) – paper p. 14
- **Paper's use:** "previous work argues that managers may tolerate higher initial costs if long-term strategic outcomes are expected" (together with Christensen, 1997).
- **Two candidate sources (unresolved):** (a) the McKinsey state-of-AI 2025 report, whose authors are Alex Singla, Alexander Sukharevsky, Bryce Hall, Lareina Yee and Michael Chui (this would explain why McKinsey (2025) is in the list but not cited by name); (b) a 2025 paper titled *AI investment and labor productivity – a within-country panel analysis* found by title search (84 countries, 12 years; AI investment is positively associated with productivity in simple models but the effect weakens or loses significance with country fixed effects). Which one is meant could not be determined.
- **Source basis:** Abstract / summary page only.
- **Debate hooks:** (1) If (a), the report is a descriptive survey and does not show managers tolerating higher costs for strategic outcomes. (2) If (b), it is a macro panel on country-level productivity and says nothing about managerial cost tolerance. Either way the support for the claim on p. 14 is weak, and the citation needs fixing.
- **Verification (14 Dec 2026, second pass):** The McKinsey article page lists Alex Singla as first author, so reading (a) is the more probable one; the page text contains no statement on managerial cost tolerance. See verification-report.md.
