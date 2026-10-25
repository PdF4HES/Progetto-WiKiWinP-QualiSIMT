---
type: meta
title: Operation Log
updated: 2026-10-12
tags:
  - meta
  - log
status: evergreen
related:
  - "[[index]]"
  - "[[hot]]"
  - "[[overview]]"
  - "[[Wiki/sources/_index]]"
---

# Operation Log

Navigation: [[index]] | [[hot]] | [[overview]]

Append-only. New entries go at the TOP. Never edit past entries.

---

## [2026-10-12] ingest | Regolamento (UE) 2024/1938 - Sostanze di Origine Umana (SoHO)
- Source: `.raw/Regolamento UE 2024_1938 - Sui Parametri di Qualità e Sicurezza per le Sostanze di Origine Umana destinate all'applicazione sugli esseri umani.pdf`
- Summary: [[Wiki/sources/Regolamento UE 2024-1938 - SoHO]]
- Pages created: [[Wiki/entities/ECDC]], [[Wiki/entities/SoHO Coordination Board (SCB)]], [[Wiki/concepts/Sostanze di Origine Umana (SoHO)]], [[Wiki/concepts/Vigilanza ed Emovigilanza]]
- Pages updated: [[Wiki/entities/EDQM]], [[Wiki/concepts/Emocomponente]], [[Wiki/concepts/Plasma]], [[Wiki/concepts/Trasfusione]], [[Wiki/sources/AGENAS - Definizione Standard Medicina Trasfusionale]], [[Wiki/sources/EDQM - Guide to Preparation Use Quality Assurance Blood Components 22nd Ed]], [[Wiki/sources/EDQM - Change-log and Background Document 22nd Edition]], [[Wiki/sources/EU Regolamento 745-2017 - MDR]], [[Wiki/sources/EU Regolamento 746-2017 - IVDR]], sources/entities/concepts _index, domains normativa-legale e medicina-trasfusionale, [[index]], [[overview]], [[hot]]
- Key insight: il SIMT diventa un "centro SoHO" con un SGQ in 13 aree (art. 37), largamente sovrapponibile a ISO 15189 e SIMTI. Gli orientamenti EDQM/ECDC danno presunzione di conformità, e gli emocomponenti conformi alle monografie EDQM sono considerati preparazioni autorizzate.
- Note: nessuna contraddizione con le pagine esistenti. Le date transitorie degli artt. 81-84 risultano incoerenti nel testo sorgente (segnalate con un callout [!gap]). Indirizzi DragonScale non assegnati: l'allocatore fallisce per l'assenza di `flock`.

## 2026-06-14 | INGEST BATCH 6 | Procedure Operative Standard interne

Ingeriti 4 documenti POS (.docx): Procedura Generale ISO 15189 (template a 8 sezioni), Controllo Valori Critici (SOP-GEN-008), Tabella Valori Critici (Allegato A), Piano di Addestramento e Formazione (4 fasi, MOD-RIS-003/004). Tutti documenti template/esempio. Popolata sezione "Procedure Operative Standard (interne)" di sources/_index.md e aggiornato domains/iso-15189/_index.md.

## 2026-06-14 | INGEST BATCH 5 | Manutenzione e Facility Management (UNI)

Ingeriti 11 documenti UNI su terminologia di manutenzione (13306, 10147), progettazione/contratti/KPI (10366, 10685, 11063, 15341), facility management (ISO 41001/41011/41012) e asset management (ISO 55001/55002). Creati concetti "Manutenzione (Ordinaria, Preventiva, Correttiva)" e "Asset Management e Facility Management". Aggiornati sources/_index.md, domains/manutenzione-facility/_index.md, concepts/_index.md.

## 2026-06-14 | INGEST BATCH 4 | Sistemi di Gestione Qualità e Rischio (UNI/ISO)

Ingeriti 10 documenti: UNI EN ISO 9001:2015, UNI EN ISO 9004:2018, UNI ISO 31000:2018, UNI EN ISO 22301:2019, UNI EN ISO 45001:2018/45002:2023, UNI ISO 29995:2021, UNI ISO 30401:2019, CNS Convalida/Qualificazione/Change Control Ed.1 2014 ed Ed.2 2021. Creati concetti "Gestione del Rischio (Risk Management)", "Convalida e Qualificazione", "Approccio per Processi e PDCA" e confronto "CNS Convalida Ed.1 2014 vs Ed.2 2021". Recuperato da un'interruzione per limite di sessione e disconnessione temporanea del drive I:.

## 2026-06-14 | INGEST BATCH 3 | GMP/Pharma EU regolatorio

Ingeriti 10 documenti: PIC/S PE 009-13 GMP Guide (Intro, Parte I, Parte II, Annessi), EU GMP Annex 16, PIC/S PE 005-3 (stabilimenti sangue), EMA Guidelines Plasma-Derived Medicinal Products, EMA ICH Q2(R1), Regolamenti UE MDR 745/2017 e IVDR 746/2017. Creati entità EMA e PIC-S, concetti "Pharmaceutical Quality System (PQS)" e "Validazione dei Metodi Analitici (ICH Q2)". Recuperato da errore di credito API a metà batch via SendMessage all'agente.

## 2026-06-14 | INGEST BATCH 2 | SIMTI/Medicina Trasfusionale + EDQM Blood

Ingeriti 12 documenti: SIMTI Manuale Standard 3a (2017) e 4a (2024) edizione, AGENAS Definizione Standard, Accordo Stato-Regioni 25.3.2021, Decreto MdS 2.11.2015, Legge 219/2005, CNS Linee Guida PBM, EDQM Guide Blood 19th/22nd Ed. + change-log, Regione Lazio DCA U00282/2017. Creati entità AGENAS, EDQM, Centro Nazionale Sangue, concetti Emocomponente/Plasma/Trasfusione e confronto "SIMTI 3a vs 4a Edizione".

## 2026-06-14 | INGEST BATCH 1 | ISO 15189 core + ACCREDIA + Corso 15189

Ingeriti 21 documenti: UNI EN ISO 15189:2024, 4 documenti ACCREDIA (RT-35, checklist ispettore, RG-02-01, RG-09), 15 moduli del Corso ISO 15189 edizione XV (parti generali + moduli tematici 6.1-6.7). Creata entità ACCREDIA e concetti "Accreditamento" e "Competenza Tecnica del Laboratorio".

## 2026-06-13 | RESCAFFOLD | Vault repurposed for QualiSIMT project

Removed old claude-obsidian ecosystem demo content (concepts, entities, comparisons, sources, questions, papers, books, journal, lessons, natural-systems, thesis, gaps, goals, canvases, meta images). Created new domain structure under `wiki/domains/`: iso-15189, medicina-trasfusionale, gmp-farmaceutico, normativa-legale, sistemi-gestione-qualita, manutenzione-facility. Rewrote index.md, overview.md, hot.md, sources/_index.md, entities/_index.md, concepts/_index.md, comparisons/_index.md, questions/_index.md. Beginning batched ingest of ~80 documents from `.raw/`.

<!-- Log entries will appear here as: ## YYYY-MM-DD | operation | description -->
