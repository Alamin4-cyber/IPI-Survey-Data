# IPI-Survey-Data

Supplementary data for:

**Defending LLM-Integrated Applications Against Indirect Prompt Injection: A Systematic Review, Benchmark Comparison, and Gap Analysis**

MD. Al-amin Hosen, Ashraful Islam Shaon, Tarikul Islam, Al Mahmud Shohan
Department of Software Engineering, Daffodil International University, Bangladesh

Submitted to IEEE Access (revision, December 2026). The paper's data-availability
statement points to this repository.

## Contents

| File | What it is |
|---|---|
| `all-papers.csv` | The coding sheet: every included record, in three sections (Core, Background, Supporting). Core rows carry 18 extraction fields each. |
| `benchmark_comparison_table.csv` | The eight-benchmark comparison rebuilt on each benchmark's own published terms. |
| `prisma-flow.png` | PRISMA 2020 flow diagram of the review (Fig. 1 of the paper). |
| `coding-rubric.md` | The five-criterion quality rubric (F1–F5) and the extraction fields. |

## Method (summary)

PRISMA 2020-guided systematic review. Seven search strings were run across the
protocol sources (arXiv cs.CR / cs.CL / cs.AI, ACM Digital Library, IEEE Xplore,
Semantic Scholar, Google Scholar, USENIX, ACL Anthology, NeurIPS/ICLR/ICML, NDSS)
on 25 November 2026, window January 2022 – November 2026, English only.

- Records identified: **100**
- After removing 5 duplicates: **95** screened
- Excluded at full-text assessment: **1** (out of scope — group theory)
- Records included: **94** — Core **73**, Background **18**, Supporting **3**

Screening was conducted by the primary author; the senior author independently
validated a random 20% sample of the included studies, with disagreements
resolved by discussion (100% consensus on the 73 core papers). No inter-rater
agreement coefficient was computed, so none is reported.

Each record was scored 1–3 on five criteria (see `coding-rubric.md`); a total
score of at least 12 out of 15 coded a paper Core.

## Known limitations of this dataset (read before reusing)

1. **Counts reconcile.** The sheet holds 94 titled rows — Core 73, Background
   18, Supporting 3 — matching the paper's 94 screened records (100 identified
   − 5 duplicates − 1 out-of-scope).
2. **Per-database yields are approximate as reported** (arXiv ~85, ACM ~4, IEEE
   Xplore ~1, Semantic Scholar ~4) and were most likely recorded after
   deduplication or rounded; separate yields for the additional protocol sources
   were not recorded.
3. **Full author lists are not in the coding sheet** — filenames give the first
   author only. The complete bibliography (title, year, venue, identifier for
   all 94 records) is in Appendices B and D of the paper.
4. **Individual quality scores (F1–F5 per paper) are not in the coding sheet**,
   so the number of papers near the Core threshold cannot be computed from
   these files.
5. **Background and supporting records have no extraction rows**, by design:
   they were classified, not extracted.

## Citation

Cite the paper once published; until then, cite this repository by URL:
https://github.com/Alamin4-cyber/IPI-Survey-Data

License: to be added by the authors.
