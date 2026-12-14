# AI journal summary (AI use statement and AI journal text)

Text for the appendix of my review, also kept here as part of the journal. See entry [11](2026-12-14-11-report-draft.md).

## AI use statement

This review was prepared with Grok Bot, a multi-agent AI assistant. The assistant produced a digest of the paper's 40 references and checked 20 of them against full texts. It ran a structured debate between a Critic agent, an Optimist agent and a Judge agent, all required to cite the paper's pages, and from that debate and my lecturer's notes on structure it generated a first draft of this review. I designed the workflow and its constraints, checked the claims against the paper and the sources, and revised and finalised the text. The first draft was AI-generated, so I do not present it as unassisted writing of my own. All prompts, agent outputs and decisions are logged at https://github.com/XiswAudits/AI-Journal-Digital-Value-Creation-.

## AI journal: how I prompted, and why

**Starting point.** Before I wrote any prompt, I looked at how good AI-use logs are kept. Maastricht University's GenAI Diary template asks for the prompts entered, the output obtained, the changes made to it, and how useful it was (Maastricht University, 2025). I kept that structure for every step in the repository. On prompting, I relied on research showing that letting several model instances argue and then reconcile their answers improves factual accuracy compared with taking a single answer (Du et al., 2023). Asking one chatbot for "a review" and accepting the first output would have given me a fluent text with unchecked claims. So I designed the process to make the AI argue, cite and verify before anything resembling review text existed.

**Design rationale.**
- *Adversarial roles.* A Critic, told to act as "the most demanding referee at a leading IS journal", maps to Appendix D Section III. An Optimist maps to Section II. Giving each agent a role and a single side stops it from hedging both ways.
- *Independence in round 0.* Neither agent saw the other's output in round 0. This prevents anchoring, so that any later agreement means something.
- *Two rebuttal rounds.* Each agent had to "concede, partly concede or contest" every opposing claim, with evidence. Round 1 included an explicit fact-check of the other side's numbers.
- *A Judge banned from writing prose.* My first idea was a third agent that drafts the report. I changed it to a Judge that only produces an argument map, score ranges and open questions, so that the reasoning stays separate from the writing.
- *Citation rule.* Every claim needed the paper's printed page or table, and every literature claim needed a digest entry. Claims without a citation were treated as weak. "Never invent findings, numbers, page numbers or quotes."
- *Literature digest, then full-text verification.* The agents first got summaries of all 40 references. Because these were mostly based on abstracts, I then had the claims re-checked against full texts.

**Chronological log** (full prompts and outputs are in `journal/` and `agents/` in the repository)

| Step | Prompt (excerpt or faithful summary) | What came out | Accepted, rejected or corrected, and why |
|---|---|---|---|
| 01 Design | My idea: two sub-agents debate the paper, "one extremely critical, one more optimistic", and a third drafts the report. I asked for an opinion first. | Assistant: keep the debate, but replace the drafting agent with a Judge because of the course's GenAI rule; require page citations. | Accepted. The Judge was forbidden to write prose. |
| 02–03 Redesign | "Go through each reference listed in the paper and absorb that knowledge"; public repo as the journal; a diagram. | Digest of all 40 references, each with its source basis (no full texts), course links, synthesis themes. | Accepted, with the limitation noted: abstract-based evidence is weak. |
| 05 Roles | Critic: "a criticism you cannot support with a page reference … should be dropped or marked weak". All agents: "No report prose." | Three instruction files. | Kept unchanged for all rounds. |
| 06 Round 0 | "Work independently … do not read any Optimist [Critic] file." | Critic: six shortcomings (C1–C6). Optimist: six strengths (O1–O6). Both proposed Major Revisions. | Kept as the baseline. Convergence was not yet trusted. |
| 07 Rebuttal 1 | Optimist: "check the Critic's specific factual claims against the paper". | The Optimist caught two Critic errors: the BI null intercept is not significant (p = .165), and Table 7 does not follow the printed WTT formula. | Corrections accepted. This step showed why cross-checking matters. |
| 08 Rebuttal 2 | Respond to the corrections; give a final top 2–3, nine ratings and a recommendation. | The Critic withdrew both errors. The Optimist dropped its "threshold" strength and its cost-direction defence. | Accepted. The surviving arguments are C1 (dominance), C2+C3 (analysis), C5 (interpretation), O1 (design), O6 (RQ) and O4 (transparency). |
| 09 Judge | Argument map, own verification, score ranges, no prose. | Confirmed the key numbers. Found that the Optimist had mislabelled the 3.86 odds ratio and still repeated a "sign convention" claim that had been corrected. | Used as the baseline for scores, not copied. |
| 10 Verification | "We need to make sure that the literature checks are fully checked." | 17 of 40 references checked in full text. The paper's 21% dominance threshold is not in Tervonen et al.; the WTT rule is not in Train; "trapped", Rai and Sting attributions were not found. The Critic's "far outside the range" claim was narrowed. | Weakened claims are now phrased cautiously or dropped. |
| 09c Library PDFs | I downloaded Queiroz et al. (2024), De Bekker-Grob et al. (2012), Camerer & Weber (1992) and Brynjolfsson et al. (2021) through the library. | 20 of 40 checked. Queiroz is conceptual (p. 697). The WTT rule is not in De Bekker-Grob. Camerer & Weber describe an ambiguity penalty, not "discounting". "Trapped" is not in the published article. | Novelty narrowed but not removed. Positioning advice was added (map autonomy and adaptability onto action and learning autonomy). |
| 11 Draft | I relayed my lecturer's notes: exact Appendix D structure; scores consistent with the text; relevance means pushing the field forward; take a position rather than defaulting to Major Revisions; impersonal voice; strengths argued and parts compared; overselling and underselling; cite only specific works; fatal vs fixable, with fixes; summary as reconstruction. | AI-generated first draft of the review (kept out of the public repo). It added one check of its own: the null-model intercepts imply possibly missing choices. It reconsidered Revise versus Major Revisions. | This changed my earlier "no AI prose" rule, and I record that openly. I then checked every page reference and number against the paper and revised the text *(Santiago: add your concrete changes here)*. |

**Reflection on the limits of AI.** At first the literature was abstract-only, and several arguments that looked solid rested on sources nobody had read. Full-text checking weakened some of them and strengthened others. The agents also carried corrected errors forward (the "sign convention" claim survived one round after it had been fixed), and the debaters agreed quickly. Because they share the same underlying system, that agreement may reflect a shared bias rather than independent judgement. A fluent output can also contain a fabricated attribution. The same verification found exactly this kind of problem in the reviewed paper itself, which reminded me that no text, human or AI, should be trusted without checking its sources. Human verification against the paper and the sources was therefore the decisive step, and responsibility for the final review is mine.

**Repository:** https://github.com/XiswAudits/AI-Journal-Digital-Value-Creation-

**Sources**
- Maastricht University. (2025). *GenAI diary template* (v20250122). https://www.maastrichtuniversity.nl/file/genai-diary-template-v20250122pdf
- Du, Y., Li, S., Torralba, A., Tenenbaum, J. B., & Mordatch, I. (2023). *Improving factuality and reasoning in language models through multiagent debate*. arXiv:2305.14325. https://arxiv.org/abs/2305.14325
