---
type: meta
title: "Hot Cache"
updated: 2026-06-14T00:00:00
tags:
  - meta
  - hot-cache
status: evergreen
related:
  - "[[index]]"
  - "[[log]]"
  - "[[overview]]"
---

# Recent Context

Navigation: [[index]] | [[log]] | [[overview]]

## Last Updated

2026-06-14. Completed the full batched ingest of the QualiSIMT vault: 71 of ~80 source documents from `.raw/` are now summarized as pages in `wiki/sources/`, organized across 6 domains, with supporting entity, concept, and comparison pages.

## Key Recent Facts

- Vault domain: ISO 15189:2024 lab accreditation, ACCREDIA, SIMTI/AGENAS/EDQM transfusion medicine standards, EU GMP/EMA/PIC-S, EU MDR/IVDR, UNI/ISO quality-risk-safety management systems, UNI maintenance/facility/asset management, and internal SOPs (POS).
- Domains: [[Wiki/domains/iso-15189/_index|ISO 15189]], [[Wiki/domains/medicina-trasfusionale/_index|Medicina Trasfusionale]], [[Wiki/domains/gmp-farmaceutico/_index|GMP Farmaceutico]], [[Wiki/domains/normativa-legale/_index|Normativa e Legislazione]], [[Wiki/domains/sistemi-gestione-qualita/_index|Sistemi di Gestione Qualità]], [[Wiki/domains/manutenzione-facility/_index|Manutenzione e Facility Management]].
- Entities created: ACCREDIA, SIMTI, AGENAS, EDQM, Centro Nazionale Sangue, EMA, PIC-S.
- Concepts created (12): Accreditamento, Competenza Tecnica del Laboratorio, Emocomponente, Plasma, Trasfusione, Pharmaceutical Quality System (PQS), Validazione dei Metodi Analitici (ICH Q2), Gestione del Rischio (Risk Management), Convalida e Qualificazione, Approccio per Processi e PDCA, Manutenzione (Ordinaria/Preventiva/Correttiva), Asset Management e Facility Management.
- Comparisons created (2): SIMTI 3a vs 4a Edizione, CNS Convalida Ed.1 2014 vs Ed.2 2021.

## Recent Changes

- Batches 1-6 completed (see [[log]] for per-batch details): ISO 15189/ACCREDIA (21 docs), SIMTI/Medicina Trasfusionale + EDQM (12 docs), GMP/Pharma EU (10 docs), Sistemi di Gestione Qualità/Rischio UNI-ISO (10 docs), Manutenzione e Facility UNI (11 docs), Procedure Operative Standard interne (4 docx).
- D.Lgs 19/2018 ingested separately under "Normativa e Legislazione".
- All index files updated: `wiki/sources/_index.md`, `wiki/domains/*/_index.md`, `wiki/entities/_index.md`, `wiki/concepts/_index.md`, `wiki/comparisons/_index.md`, `wiki/index.md` (89 pages total, 71/~80 sources).

## Active Threads

- Ingest complete for the planned batches. Remaining ~9 documents in `.raw/` are likely duplicates (original vs `unlocked_` versions, or alternate DCA formats) intentionally not re-ingested per the "unlocked_ + one DCA format" decision — could be verified with a `.raw/` vs `wiki/sources/` diff if a full count is wanted.
- Future work: `wiki/questions/` and `wiki/comparisons/` can grow as users ask cross-domain questions (e.g. SIMTI vs ISO 15189 requirements, GMP vs ISO 15189 quality system overlap).
- Run "lint the wiki" periodically to catch orphan pages or broken wikilinks now that ~89 pages exist.
