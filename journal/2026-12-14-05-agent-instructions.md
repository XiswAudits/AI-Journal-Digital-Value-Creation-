# 2026-12-14-05 – Instruction files for Critic, Optimist and Judge

| Field | Value |
|---|---|
| Date / time (Europe/Amsterdam) | 2026-12-14, approx. 12:34-12:40 CET |
| Tool | Grok Bot multi-agent setup |
| Agent role | Executor sub-agent (drafting the role prompts) |

## Prompt / instructions given

> Write agents/critic.md, agents/optimist.md and agents/judge.md: the role instructions, the rule to cite the paper's page or section plus the digest, and the Appendix D mapping.

## Output
- [`agents/critic.md`](../agents/critic.md), [`agents/optimist.md`](../agents/optimist.md), [`agents/judge.md`](../agents/judge.md), plus [`agents/README.md`](../agents/README.md).
- Design choices recorded: all agents must cite printed page numbers and digest entries; no invented findings; hooks in the digest are leads to verify; **the Judge is explicitly forbidden from writing report prose** and has no role in Section I; an optional post-draft "fact check" mode exists only on Santiago's explicit request and returns discrepancies, not wording.
- [`debate/README.md`](../debate/README.md) lists the files the debate will produce.

## Santiago's decision / what I used

_(to be filled in by Santiago)_
