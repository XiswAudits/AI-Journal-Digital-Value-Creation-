# 2026-12-14-04 – Architecture diagram of the agent debate

| Field | Value |
|---|---|
| Date / time (Europe/Amsterdam) | 2026-12-14, approx. 12:30-12:36 CET |
| Tool | Grok Bot multi-agent setup |
| Agent role | Executor sub-agent (diagram) |

## Prompt / instructions given

> Write a Mermaid flowchart showing the agent logic: inputs (the paper, the literature digest, course readings, the Appendix D form) → Critic agent (shortcomings mapped to Appendix D section III, cites pages and literature) and Optimist agent (strengths mapped to section II) working independently in round 0 → two rebuttal rounds where each receives the other's arguments → Judge agent (argument map, which arguments survived, suggested 1-5 score ranges for the 9 criteria with reasons, recommendation range, open questions, and explicitly no report prose) → Santiago writes the summary (section I) and the review (sections II-V) himself → final paper. Show the GitHub journal as a side store that logs every step. Render it to a clean, high-resolution PNG (white background, readable at A4 width).

## Output
- [`diagram/architecture.mmd`](../diagram/architecture.mmd) (source) and [`diagram/architecture.png`](../diagram/architecture.png) (rendered with mermaid-cli 12.2.0, white background, 3× scale).
- The first rendering was too tall and cluttered and was simplified (fewer edges, one rebuttal node, wider labels) before committing.

## Santiago's decision / what I used

_(to be filled in by Santiago)_
