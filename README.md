# Perioperative Meta-Analysis Agent

A step-by-step project to build a reproducible, automated systematic review and meta-analysis workflow on **single-dose IV dexamethasone 8 mg vs. placebo for postoperative nausea and vomiting (PONV)** in adult patients undergoing elective laparoscopic surgery under general anesthesia.

## Methodology & Guardrails
- **Reporting & Review Standards:** PRISMA 2020 and Cochrane Handbook principles.
- **Verification:** Deterministic statistical code for pooling/plots (no LLM-generated math) paired with Human-in-the-Loop (HITL) checkpoints.
- **Tech Stack:** Python (`Biopython`/`Entrez`, `pandas`, later `Pydantic` and orchestration logic), Google Colab, and GitHub.

## Current Repository Layout
```text
perioperative-meta-agent/
├── README.md
├── configs/
│   ├── protocol_v1.md
│   └── search_strategy.md
├── data/
│   ├── benchmarks/
│   │   └── initial_10_scan.md
│   ├── raw/
│   │   └── pubmed_raw.csv
│   └── processed/
│       ├── pubmed_dedup.csv
│       └── prisma_counts.json
└── notebooks/
    └── 01_pubmed_entrez_fetch.ipynb
    └── 02_dedup_and_prisma_counts.ipynb
```
**Day 1:** Defined the PICO protocol, inclusion/exclusion criteria, and 5 screening edge cases in configs/protocol_v1.md.

**Day 2:** Built and ran the PubMed MeSH + Boolean search strategy in configs/search_strategy.md (181 initial hits), and logged initial classifications for the first 10 results in data/benchmarks/initial_10_scan.md.

**Day 3:** Created notebooks/01_pubmed_entrez_fetch.ipynb using Bio.Entrez and pandas to fetch PubMed records, count/remove duplicates, and save pubmed_raw.csv (data/raw/) and pubmed_dedup.csv (data/processed/).

**Day 4:** Verified duplicate counts, generated PRISMA 2020 identification and screening counts in data/processed/prisma_counts.json, and linked/saved files across Google Colab, Google Drive, and GitHub.
