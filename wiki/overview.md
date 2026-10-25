---
type: overview
title: Wiki Overview
created: 2026-06-13
updated: 2026-10-12
tags:
  - meta
  - overview
status: active
related:
  - "[[index]]"
  - "[[hot]]"
  - "[[log]]"
---

# Wiki Overview

Navigation: [[index]] | [[hot]] | [[log]]

---

## Scopo

Base di conoscenza per il progetto **QualiSIMT**: sistema di gestione qualità di un Servizio Immunotrasfusionale (SIMT) in vista dell'accreditamento secondo **UNI EN ISO 15189:2024**. Raccoglie norme tecniche, requisiti ACCREDIA, standard di medicina trasfusionale (SIMTI, AGENAS, EDQM), normativa nazionale/UE su sangue ed emoderivati, GMP farmaceutiche, sistemi di gestione qualità/rischio/sicurezza, e norme su manutenzione e facility management applicabili al laboratorio.

## Modalità

Mode E (Research/Reference): ogni documento normativo/tecnico in `.raw/` diventa una pagina di sintesi in `wiki/sources/`, organizzata per dominio, con concetti ed entità cross-referenziati.

## Struttura del Wiki

```
wiki/
├── index.md            # catalogo principale
├── log.md              # log operazioni (append-only)
├── hot.md              # cache recente
├── overview.md         # questo file
├── sources/            # una pagina per documento ingerito
├── domains/             # aree tematiche
│   ├── iso-15189/
│   ├── medicina-trasfusionale/
│   ├── gmp-farmaceutico/
│   ├── normativa-legale/
│   ├── sistemi-gestione-qualita/
│   └── manutenzione-facility/
├── entities/            # enti normatori (ACCREDIA, SIMTI, AGENAS, EDQM, EMA, CNS, ...)
├── concepts/            # concetti trasversali
├── comparisons/         # confronti tra edizioni/norme
└── questions/           # risposte a query salvate
```

## Stato Corrente

- Pages totali: 94
- Sources ingerite: 72 / ~81 documenti in `.raw/` (i restanti sono perlopiù duplicati/varianti non canoniche)
- Entità: 9 (ACCREDIA, SIMTI, AGENAS, EDQM, Centro Nazionale Sangue, EMA, PIC-S, ECDC, SoHO Coordination Board)
- Concetti: 14
- Confronti: 2
- Ultimo aggiornamento: 2026-10-12 — ingest del Regolamento (UE) 2024/1938 (SoHO), nuovo quadro UE per sangue, tessuti e cellule che abroga le dir. 2002/98/CE e 2004/23/CE dal 7.8.2027
- Aggiornamento precedente: 2026-06-14 — ingest completo dei 6 batch pianificati (ISO 15189/ACCREDIA, Medicina Trasfusionale, GMP/Pharma, Sistemi di Gestione Qualità, Manutenzione/Facility, POS interne)
