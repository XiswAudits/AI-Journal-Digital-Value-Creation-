# AI journal – EBC4084 Digital Value Creation, individual paper

## AI Journal summary

**Tool and purpose.** I used Grok Bot, an AI assistant, as a sparring partner while preparing my review of Santos Gabriel (2026), "Valuing the Uncertain: Identifying AI Investment Preferences in Organizations". The aim was to test my reading of the paper against opposing arguments, not to produce text. In line with the course's GenAI policy, I wrote the review myself. Every prompt and output is logged in this repository.

**Workflow (14 December 2026), see diagram.**
1. **Literature digest.** The assistant summarised the paper's 40 references and noted how the paper uses each one. It then checked them against full texts wherever a legal copy was available (20 of 40); see `literature/verification-report.md`.
2. **Two opposing agents.** A Critic agent looked for shortcomings (Appendix D, section III) and an Optimist agent looked for strengths (section II). Each had to cite the paper's page or table for every claim. They worked independently first, then answered each other over two rebuttal rounds.
3. **Judge agent.** A third agent compared the final positions, re-checked the key numbers against the paper, and produced an argument map in bullet points (surviving arguments, score ranges, open questions), without writing review text.

**Outcome.** The debate corrected itself: two of the Critic's early claims were withdrawn after the Optimist's fact-check, and the Optimist dropped one argument when challenged. Both sides converged on Major Revisions. I used the judge's argument map as a starting point and wrote the summary and the critical review myself.

**Update (entry 11).** After the steps above, I had an AI agent generate a first draft of the review from this material, which I then revise and verify. The updated AI use statement and the AI journal text are in [journal/AI-journal-summary.md](journal/AI-journal-summary.md).

**What this repository is.** The documented record of how generative AI is used while I prepare my individual final paper for *Digital Value Creation* (EBC4084, Maastricht University SBE): a journal-style referee review of the working paper *"Valuing the Uncertain: Identifying AI Investment Preferences in Organizations"* by Victoria Sofia Santos Gabriel ([ICIS 2026 Proceedings](https://aisel.aisnet.org/icis2026/orgstrategy/orgstrategy/3)). The course requires students to keep a journal of GenAI prompts and outputs; this repository is that journal.

> **Statement of authorship.** AI agents in this setup produce **arguments, evidence checks and an argument map**. They do **not** write any text of the review. I read the paper myself and write the summary (Section I) and the review (Sections II-V of the Appendix D form) **myself, in my own words**. Where I use or reject an AI argument, I say so in the "Santiago's decision / what I used" part of the relevant journal entry.

> **Update, 14 December 2026 (entry 11).** I changed this plan. At my request, an AI agent produced a **first draft of the review** from the debate, the verification reports and my lecturer's notes. I revise, verify and finalise it, and my review's AI use statement says so. The draft is not in this public repository. Entries 01-10 above describe the setup as it was originally designed.

Deadline: Friday 18 December 2026, 23:59 per the course manual; the lecturer asked for upload by 17:00.

## Journal index (chronological)

All times Europe/Amsterdam. Entries 01-05 are the setup; entries 06-09 are the debate and the Judge memo, 09b is the full-text literature verification; entry 10 (my own writing decisions) is **pending**.

| # | Date | Step | Agent role | Status | Entry |
|---|---|---|---|---|---|
| 01 | 2026-12-14 | Design discussion: how to use AI for this review (Judge instead of drafting agent) | Grok Bot (assistant) | done | [journal/2026-12-14-01-design-discussion.md](journal/2026-12-14-01-design-discussion.md) |
| 02 | 2026-12-14 | Scope request: public repo, ingest every reference, diagram; journal as centrepiece | Grok Bot → executor | done | [journal/2026-12-14-02-repo-and-scope-request.md](journal/2026-12-14-02-repo-and-scope-request.md) |
| 03 | 2026-12-14 | Literature digest of all 40 references + course links + synthesis themes | Executor (research) | done | [journal/2026-12-14-03-literature-digest.md](journal/2026-12-14-03-literature-digest.md) |
| 04 | 2026-12-14 | Architecture diagram of the agent debate | Executor (diagram) | done | [journal/2026-12-14-04-architecture-diagram.md](journal/2026-12-14-04-architecture-diagram.md) |
| 05 | 2026-12-14 | Role instructions for Critic, Optimist and Judge | Executor (drafting prompts) | done | [journal/2026-12-14-05-agent-instructions.md](journal/2026-12-14-05-agent-instructions.md) |
| 06a | 2026-12-14 | Round 0: Critic, independent | Critic | done | [journal/2026-12-14-06a-round0-critic.md](journal/2026-12-14-06a-round0-critic.md) → [debate/critic-r0.md](debate/critic-r0.md) |
| 06b | 2026-12-14 | Round 0: Optimist, independent | Optimist | done | [journal/2026-12-14-06b-round0-optimist.md](journal/2026-12-14-06b-round0-optimist.md) → [debate/optimist-r0.md](debate/optimist-r0.md) |
| 07a | 2026-12-14 | Rebuttal round 1: Critic | Critic | done | [journal/2026-12-14-07a-rebuttal1-critic.md](journal/2026-12-14-07a-rebuttal1-critic.md) → [debate/critic-r1.md](debate/critic-r1.md) |
| 07b | 2026-12-14 | Rebuttal round 1: Optimist (incl. fact-check of Critic) | Optimist | done | [journal/2026-12-14-07b-rebuttal1-optimist.md](journal/2026-12-14-07b-rebuttal1-optimist.md) → [debate/optimist-r1.md](debate/optimist-r1.md) |
| 08a | 2026-12-14 | Rebuttal round 2 (final): Critic | Critic | done | [journal/2026-12-14-08a-rebuttal2-critic.md](journal/2026-12-14-08a-rebuttal2-critic.md) → [debate/critic-r2.md](debate/critic-r2.md) |
| 08b | 2026-12-14 | Rebuttal round 2 (final): Optimist | Optimist | done | [journal/2026-12-14-08b-rebuttal2-optimist.md](journal/2026-12-14-08b-rebuttal2-optimist.md) → [debate/optimist-r2.md](debate/optimist-r2.md) |
| 09 | 2026-12-14 | Judge memo (argument map, score ranges, open questions – no prose) | Judge | done | [journal/2026-12-14-09-judge.md](journal/2026-12-14-09-judge.md) → [debate/judge-memo.md](debate/judge-memo.md) |
| 09b | 2026-12-14 | Literature verification against full texts (17 of 40 checked; claim-by-claim report; Judge addendum) | Executor (research) | done | [journal/2026-12-14-10-literature-verification.md](journal/2026-12-14-10-literature-verification.md) → [literature/verification-report.md](literature/verification-report.md) |
| 09c | 2026-12-14 | Library PDFs checked: Queiroz 2024, De Bekker-Grob 2012, Camerer & Weber 1992, Brynjolfsson et al. 2021 published (full text now 20 of 40) | Executor (research) | done | [journal/2026-12-14-09c-library-pdfs.md](journal/2026-12-14-09c-library-pdfs.md) → [literature/verification-report.md](literature/verification-report.md) |
| 10 | pending | My own verification against the paper and drafting decisions | Santiago | pending | `journal/…-10-my-writing-decisions.md` |
| 11 | 2026-12-14 | First draft of the review **generated by AI** from the debate, verification and lecturer's notes, for me to revise (draft not in this repo); AI use statement and AI journal text | Drafting sub-agent | done (my revision pending) | [journal/2026-12-14-11-report-draft.md](journal/2026-12-14-11-report-draft.md) → [journal/AI-journal-summary.md](journal/AI-journal-summary.md) |

Every entry records: date and time, tool, agent role, the exact prompt or instructions, the output (or a link to it), and my decision on what I used.

## How AI is used – and how it is not

| Used for | Not used for |
|---|---|
| Collecting and summarising abstracts of the paper's references, to give the agents shared background | Writing or rephrasing any sentence of the summary or the review |
| Generating opposing arguments (Critic vs Optimist) with page citations to check | Deciding scores, the recommendation or what goes into the paper |
| An argument map and suggested score *ranges* (Judge) as a starting point for my own judgement | Producing text that I would present as my own |
| Optional fact-check of my finished draft against the paper, on request (lists discrepancies only) | Replacing my reading of the paper |

Note (entry 11): the "Not used for" column describes the original design. In entry 11 an AI agent drafted the first version of the review text, which I then revise.

Known limits: abstracts and book blurbs are weaker evidence than full texts (the digest labels the basis of every entry); agent claims are leads that I verify against the paper before using them.

## Architecture of the agent debate

![Architecture of the agent debate](diagram/architecture.png)

Source: [diagram/architecture.mmd](diagram/architecture.mmd) (Mermaid). The debate runs in three stages: independent round 0 by the Critic (Appendix D Section III) and the Optimist (Section II); two rebuttal rounds in which each receives the other's arguments; and a Judge that maps which arguments survived and suggests 1-5 score ranges for the nine criteria. The Judge writes no report prose. I then write the review myself.

## Folder guide (supporting evidence for the journal)

| Folder | Content |
|---|---|
| [journal/](journal/) | One markdown file per step: `YYYY-MM-DD-NN-<step>.md`, with prompt, output and my decision. Start here. |
| [literature/](literature/) | [references.md](literature/references.md) (digest of every reference in the paper's list, with source basis for each), [course-links.md](literature/course-links.md) (related syllabus readings), [synthesis.md](literature/synthesis.md) (cross-cutting themes for the agents) |
| [agents/](agents/) | The instruction files given to the [Critic](agents/critic.md), [Optimist](agents/optimist.md) and [Judge](agents/judge.md) |
| [debate/](debate/) | Unedited agent outputs: round 0, rebuttals and judge memo – see [debate/README.md](debate/README.md) |
| [diagram/](diagram/) | `architecture.mmd` and `architecture.png` |

## Copyright note

The working paper and the course syllabus are **not** reproduced here. The repository contains links, citations, paraphrased abstracts and short quotes only.
