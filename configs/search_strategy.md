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
("Laparoscopy"[MeSH] OR "Cholecystectomy, Laparoscopic"[MeSH] OR laparoscop*[tiab])
AND
("Dexamethasone"[MeSH] OR "dexamethasone"[tiab] OR "decadron"[tiab] OR "dexona"[tiab]
AND
("Postoperative Nausea and Vomiting"[MeSH] OR "PONV"[tiab] OR ("postoperative"[tiab] OR "post-operative[tiab] OR "after surgery"[tiab])
AND ("nausea"[tiab] OR "vomiting"[tiab] OR "emesis"[tiab])
AND
("Randomized Controlled Trial"[pt] OR "Controlled Clinical Trial"[pt] OR "randomized"[tiab] OR "randomised"[tiab] OR "randomly"[tiab] OR "trial'[tiab] OR "placebo"[tiab])

### Part 2 (20 Min): Test on PubMed & Save on GitHub

1. **Test the query on PubMed (5 min):**
   * Open [pubmed.ncbi.nlm.nih.gov](https://pubmed.ncbi.nlm.nih.gov).
   * Paste the **Complete Combined PubMed Query** from Section 3 into the search box and press **Search**.
   * Note the total result count (usually around 250–450 records for this topic) and scan the first 10 titles to confirm they are randomized laparoscopic trials testing dexamethasone for PONV.

2. **Save `configs/search_strategy.md` on GitHub (10 min):**
   * Open your `perioperative-meta-agent` repository on GitHub (**Code** tab).
   * Click **Add file** → **Create new file**.
   * Type `configs/search_strategy.md` in the filename box.
   * Paste the Markdown template above, replace `*(Fill in after running the query on PubMed)*` with your actual hit count, and click **Commit changes...** with the message `Add Day 2 PubMed MeSH and Boolean search strategy`.

3. **Update `README.md` (5 min):**
   * Click `README.md` → **pencil icon** → add `- Day 2: PubMed MeSH/Boolean search strategy saved in configs/search_strategy.md (X hits).` under **Current Status** and commit.

---

### How This Prepares You for Day 3
Tomorrow, you will copy that exact single-line query from Section 3 into a Google Colab Python notebook using `Bio.Entrez` to download all matching PMIDs, titles, and abstracts into a table automatically.
