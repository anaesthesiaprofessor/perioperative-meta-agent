# Protocol v2: Video Laryngoscopy (VL) vs. Direct Laryngoscopy (DL) — Living Evidence Engine

## Objective
Build a reproducible, device-agnostic, audit-ready evidence pipeline for adult airway management to support:
1. Living surveillance (incremental ingestion & PRISMA tracking)
2. Subgroup benchmarking (blade geometry, setting, difficulty, operator)
3. R&D gap mapping (sparse/empty evidence cells for design & IITs)
4. Deterministic, HITL-verified reporting (no LLM-invented stats)

## PICO
- **Population:** Adults ($\ge 18$ years) undergoing tracheal intubation; primary focus on elective OR general anesthesia, with metadata tags to retain ICU/ED/difficult-airway cohorts for stratification.
- **Intervention:** Video laryngoscopy (Macintosh-style VL, hyperangulated VL, channeled VL).
- **Comparator:** Direct laryngoscopy (Macintosh/Miller) or comparator VL blade.
- **Primary Endpoint:** First-pass intubation success (binary).
- **Secondary / R&D Endpoints:** Time to intubation, glottic view (Cormack-Lehane / POGO), airway trauma/dental injury, fogging/secretion failure notes, rescue/escalation rate.

## Open-Access vs. Regulatory Note
- Default ingestion uses PubMed metadata + open-access/PMC full-text flags for rapid prototyping.
- Sponsored/CER-grade runs must plug in full-text/subscription sources and record availability bias explicitly.
