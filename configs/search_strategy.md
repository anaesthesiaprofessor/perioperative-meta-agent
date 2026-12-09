# Search Strategy v1.0: IV Dexamethasone vs. Placebo for PONV in Laparoscopic Surgery

## 1. Search Overview
- **Database:** PubMed (MEDLINE)
- **Date Executed:** 2026-12-07
- **Search Philosophy:** Combine controlled vocabulary (`[MeSH]`) with title/abstract free-text keywords (`[tiab]`) across four blocks: **Population (Laparoscopy)** AND **Intervention (Dexamethasone)** AND **Outcome (PONV)** AND **Study Design (RCTs)**. Do not restrict by `"8 mg"` in the search query so trials that state dosing only in the full text are still retrieved.

---

## 2. Modular Search Blocks

### Block 1: Population — Laparoscopic Surgery [Laparoscopy OR Laparoscopic Cholecystectomy OR Laparoscp*]
### Block 2: Intervention - Dexamethasone [Dexamethasone OR dexamethasone OR decadron OR dexona]
### Block 3: Outcome - PONV [Postoperative Nausea And Vomiting OR PONV OR (postoperative OR post-operative OR after surgery) AND (nausea OR Vomiting OR emesis)]
### Block 4: Study Design - RCT [Randomized Controlled Trial OR Controlled Clinical Trial OR randomized OR randomised OR randomly OR placebo OR trial]

## 3. Complete Combined PubMed Query:
```text
("Laparoscopy"[MeSH] OR "Cholecystectomy, Laparoscopic"[MeSH] OR laparoscop*[tiab])
AND
("Dexamethasone"[MeSH] OR "dexamethasone"[tiab] OR "decadron"[tiab] OR "dexona"[tiab]
AND
("Postoperative Nausea and Vomiting"[MeSH] OR "PONV"[tiab] OR ("postoperative"[tiab] OR "post-operative[tiab] OR "after surgery"[tiab])
AND ("nausea"[tiab] OR "vomiting"[tiab] OR "emesis"[tiab])
AND
("Randomized Controlled Trial"[pt] OR "Controlled Clinical Trial"[pt] OR "randomized"[tiab] OR "randomised"[tiab] OR "randomly"[tiab] OR "trial'[tiab] OR "placebo"[tiab])
```

### Part 2 (20 Min): Test on PubMed & Save on GitHub

**Test the query on PubMed (5 min):**
   * Open [pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov).
   * Paste the **Complete Combined PubMed Query** from Section 3 into the search box and press **Search**.
   * Note the total result count (usually around 250–450 records for this topic) and scan the first 10 titles to confirm they are randomized laparoscopic trials testing dexamethasone for PONV.

## 4. Search Log & Results
- **Initial Hit Count on PubMed:** 181 (searched December 2026)
- **Filters Applied in PubMed UI:** None (keep human/adult filtering for explicit screening logs so PRISMA counts remain transparent)
- **Notes on Initial Scan (First 7 Results):**
  - `#1`: Meta-analysis — `exclude` from primary RCT pool; keep citations aside for cross-checking included trials.
  - `#2, #3`: RCTs — `uncertain`; verify adult laparoscopy, 8 mg IV dose, and placebo/control arm in full text.
  - `#4, #7`: Comparison stated, study design unclear — `uncertain`; verify RCT design and eligibility criteria.
  - `#5`: Multi-arm RCT (dexamethasone, dexmedetomidine, combination) — `uncertain`; check if a clean dexamethasone 8 mg vs. placebo/control comparison can be isolated.
  - `#6`: Laparoscopic sleeve gastrectomy RCT — `uncertain`; matches laparoscopic scope, verify adult age, 8 mg dose, and comparator.
  - `#8`:  Multi-arm RCT (dexamethasone, ondansetron) — `uncertain`; check if a clean dexamethasone 8 mg vs. placebo/control comparison can be isolated.
  - `#9`:  Multi-arm RCT (dexamethasone, granisetron combination) — `uncertain`; check if a clean dexamethasone 8 mg vs. placebo/control comparison can be isolated.
  - `#10`:  High-risk Gynecologic Laparoscopy Multi-arm RCT (dexamethasone, haloperidol, combination) — `uncertain`; check if a clean dexamethasone 8 mg vs. placebo/control comparison can be isolated; matches laparoscopic scope, verify ASA status.
---
