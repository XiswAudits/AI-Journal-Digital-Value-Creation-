# 2026-12-14-10 – Literature verification against full texts

| Field | Value |
|---|---|
| Date / time (Europe/Amsterdam) | 2026-12-14 13:10 |
| Tool | Grok Bot multi-agent setup |
| Agent role | Executor (research, verification) |

## Prompt / instructions given
Santiago's message (via the assistant): "We need to make sure that the literature checks are fully checked. ... I just need your support to do any ... everything for me and verify it properly, so we can add this into the README file in the GitHub repo."

Instructions to the executor, condensed from the delegation brief:
1. Pull the repository, including the debate files and the Judge memo.
2. For each of the 40 references, look for a *legal* full text (open-access publisher copy, repository, arXiv, SSRN, Unpaywall, Semantic Scholar open-access field, CORE) and download it to a local folder that is **not** committed. No pirate sites.
3. Prioritise the sources the debate leans on (Tervonen, Jonker, Berente, Queiroz, Rai, Van Den Berg, Sting, Bogodistov & Ostern, Brynjolfsson, Train, Louviere, Ellsberg, Kohli & Devaraj, Davenport, and anything cited in the Judge memo). For each debate claim about a source, quote the supporting passage with its page, or mark it CONTRADICTED, PARTLY SUPPORTED or SUPPORTED. Re-check the reference-list errors.
4. Add a Verification line to every entry in literature/references.md, write literature/verification-report.md, and **append** (not rewrite) a post-verification addendum to debate/judge-memo.md.
5. Do not invent findings; mark what could not be verified.

## Output
- [literature/verification-report.md](../literature/verification-report.md): 33-row claim table (claim, source, verdict, quote and page, where the debate used it), counts, verdict legend, and the list of items still to be downloaded through the library.
- [literature/references.md](../literature/references.md): a Verification line on all 40 entries.
- [debate/judge-memo.md](../debate/judge-memo.md): "Post-verification addendum" appended at the end.
- Counts: 17 of 40 references checked against a full text (3 of them in a working-paper or preprint version), 1 book partly (Train, 5 of 14 chapters), 7 books not checked, 15 articles abstract-, teaser- or extract-only because they are paywalled or were not retrievable.
- Main changes to the debate: the Critic's reading of Tervonen is confirmed but the "far outside the range" claim is narrowed (expected rates reach 49%); a new point from Jonker (heuristic checks have low sensitivity); several of the paper's attributions (Rai, Sting, Benbya, Train, Van Den Berg, Brynjolfsson, Farbey) were **not found** or only partly found in the sources read; "Singla et al. (2025)" is very probably the McKinsey (2025) article.
- Full texts are kept locally and are **not** in this repository (copyright). Only short quotes, page numbers and source types are given.

## Santiago's decision / what I used
_(to be filled in by Santiago)_
