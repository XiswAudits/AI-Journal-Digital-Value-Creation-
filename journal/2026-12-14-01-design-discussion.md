# 2026-12-14-01 – Design discussion: how to use AI for the review

| Field | Value |
|---|---|
| Date / time (Europe/Amsterdam) | 2026-12-14, morning (before 12:25 CET; the exact minute was not recorded) |
| Tool | Grok Bot multi-agent setup |
| Agent role | Grok Bot (primary assistant) as discussion partner – no sub-agents run yet |

## Prompt / instructions given

Santiago's request, summarised in neutral words (not verbatim):

- He has to write an individual referee review of a working paper in the area of the course (3-5 pages in a fixed format, Appendix D of the syllabus), about 2 pages of summary and about 3 pages of critical review, and must follow the instructions and keep a journal of AI use.
- He proposed: two sub-agents debate the paper (one extremely critical, one more optimistic), the two exchange arguments, and a third agent drafts the report from both. He expected this to help most with the critical-review part, since the summary is more standard.
- He asked for the assistant's opinion *before* doing anything, a picture of the architecture, and whether keeping a record on GitHub makes sense.
- Attached: the course syllabus and the working paper (both kept outside this repository for copyright reasons).

## Output

Summary of the assistant's reply (not the full text):

- The idea fits the Appendix D form: Optimist ↔ Section II (strengths), Critic ↔ Section III (shortcomings with fixes), their debate informs the Section IV ratings.
- **One change proposed: the third agent should not draft the report.** The syllabus prohibits presenting GenAI-generated or restructured text as one's own work and requires a prompts-and-outputs journal. So the third agent became a **Judge** that produces an argument map, suggested score ranges and open questions, and Santiago writes the review himself.
- Every agent must cite the page or section of the paper for its claims.
- A (private) GitHub repo with dated commits works as the journal; for the summary (Section I) the AI should at most check for omissions.
- Flagged: confirm with the tutor that the chosen paper (an accepted ICIS 2026 completed-research paper) counts as a "working paper"; deadline is 18 Dec 2026, 23:59.
- A first architecture diagram was shared in chat (Mermaid flowchart).

## Santiago's decision / what I used

_(to be filled in by Santiago)_
