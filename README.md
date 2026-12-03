# IPI-Survey-Data

This repository contains the data extraction sheets, coding protocol, and benchmark comparisons for the Systematic Literature Review (SLR) on **"Defending LLM-Integrated Applications Against Indirect Prompt Injection."**

## 📌 Overview
This review synthesizes 73 core papers (published between 2022–2026) to provide:
1. A five-dimension attack taxonomy (8 injection channels).
2. A four-level defense taxonomy.
3. A comparison of 8 IPI benchmark instruments.
4. A gap analysis exposing 7 critical research gaps.
5. A proposed design for a unified adaptive benchmark.

## 📂 Repository Contents
*   **`All-papers.xlsx`**: The master data extraction sheet. It contains:
    *   `RAW DATA`: Full coding sheet (73 Core, 18 Background, 3 Supporting papers).
    *   `PRISMA`: The screening flow numbers.
    *   `Scores`: F1–F5 scoring rubric for all core papers.
    *   `Gap_Matrix`: Cross-tabulation of injection channels vs. defense levels.
    *   `Search_Protocol`: Search strings, inclusion/exclusion criteria, and quality scoring rules.
*   **`Benchmark-Comparison-Table.xlsx`**: The detailed breakdown of 8 benchmark instruments.

## 📊 Headline Findings (Data Traceability)
Every fraction and percentage in our paper can be traced back to the `All-papers.xlsx` file:
*   **2 / 30** defense papers test adaptive attackers.
*   **7 / 73** papers report full real-world testing.
*   **43 / 73** core papers use none of the 8 recognised benchmarks.
*   **5 / 30** defense papers report latency or compute overhead.

## 📝 Citation
If you use this dataset, coding sheet, or taxonomy in your research, please cite our paper:

> **[MD.Al-amin Hosen], [Ashraful Islam Shaon, Tarikul Islam, Al Mahmud Shohan (2026). Defending LLM-Integrated Applications Against Indirect Prompt Injection: A Systematic Taxonomy, Benchmark Comparison, and Research Gap Analysis. *IEEE Access*.**

## ⚖️ License
This data is released for academic and research purposes. Please ensure proper attribution when reusing the coding sheet or gap matrix.
