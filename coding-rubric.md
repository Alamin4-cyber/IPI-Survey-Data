# Coding Rubric — IPI Systematic Review

Supplementary material for "Defending LLM-Integrated Applications Against
Indirect Prompt Injection: A Systematic Review, Benchmark Comparison, and Gap
Analysis" (IEEE Access, under review). This rubric is exactly the rule recorded
in the authors' Search_Protocol sheet and reported in Section III of the paper.

## Quality scoring (screening)

Each record was scored **1–3** on each of five criteria:

| Code | Criterion |
|---|---|
| F1 | Indirect relevance |
| F2 | Recency |
| F3 | Empirical (empiricism) |
| F4 | Defense / gap contribution |
| F5 | Venue |

**Rule: total score ≥ 12 out of 15 → coded Core.** All other included records
were coded Background or Supporting.

- Core: **73** papers
- Background: **18** papers (see the known-issues note in `README.md` — the CSV
  lists 19 background rows)
- Supporting: **3** papers

Notes recorded in the paper:

- The threshold was deliberately kept low so that recent, high-impact preprints
  scoring low on Venue (F5) are not unfairly excluded.
- Recency (F2) and Venue (F5) are retained as scoring dimensions as the authors
  direct. The paper records the objection that recency and venue are not quality
  criteria in the strict sense, together with the bound on its effect: each of
  the two dimensions contributes at most 3 of the 15 points, and Core requires
  12, so no paper can reach Core on recency or venue alone.
- No re-scoring under a reduced rule was performed; the 73/18/3 split is
  reported as coded under the five-criterion rule.
- **Per-score anchors (what 1, 2, and 3 mean for each criterion) were not
  recorded in the materials**, and the individual per-paper scores are not in
  the coding sheet (`all-papers.csv`). They are therefore not reproduced here
  and should not be inferred.

## Extraction fields (Core papers only)

For each Core paper the following were recorded, each with a supporting
quotation and section for the limitation and the open problem:

- attack type
- injection channel
- target system
- defense category
- benchmark
- metrics
- real-world testing status
- authors' stated limitation and open problem

Background and supporting records have no extraction rows, by design: they were
classified, not extracted.

## Inclusion / exclusion criteria (from the Search_Protocol sheet)

**Inclusion:** (1) paper focuses on LLM / LLM-integrated applications;
(2) addresses prompt injection (direct/indirect) OR defense/benchmark;
(3) published 2022–2026; (4) peer-reviewed OR arXiv with ≥10 citations
(or well-known lab); (5) English language.

**Exclusion:** (1) not related to LLM/AI security; (2) direct jailbreak only
(kept as Background); (3) non-English; (4) blog posts, news, opinion pieces;
(5) duplicate (same arXiv ID/DOI).

**Screening steps:** (1) identification — database search, record count;
(2) deduplication — same arXiv ID/DOI; (3) title/abstract screening;
(4) full-text screening; (5) final inclusion (Core + Background + Supporting).

Tools: Zotero (reference manager), Excel PRISMA sheet, NotebookLM + manual
verification (extraction), IEEE citation style.
