---
type: meta
title: "Hot Cache"
updated: 2026-10-12T00:00:00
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

2026-10-12. Ho ingerito il **Regolamento (UE) 2024/1938 sulle sostanze di origine umana (SoHO)**, unica nuova fonte comparsa in `.raw/` dopo il batch di giugno. Il vault conta ora 72 fonti e 94 pagine.

## Key Recent Facts

- [[Wiki/sources/Regolamento UE 2024-1938 - SoHO|Reg. (UE) 2024/1938]]: un unico quadro UE per sangue, tessuti e cellule e ogni altra SoHO. Abroga le dir. 2002/98/CE e 2004/23/CE dal **7.8.2027**, data generale di applicazione.
- Tassonomia: **ente SoHO** (registrazione) → **centro SoHO** (autorizzazione e ispezione al massimo ogni 4 anni) → **preparazione di SoHO** (autorizzazione). Il SIMT è un centro SoHO; un servizio trasfusionale già autorizzato è considerato centro autorizzato (art. 81). Gli emocomponenti conformi alle monografie EDQM sono considerati preparazioni autorizzate (art. 82).
- Gli orientamenti **EDQM** (qualità, donatori, riceventi, emergenza) ed **ECDC** (malattie trasmissibili) danno presunzione di conformità in ispezione (art. 27.6).
- L'art. 37 prevede un SGQ con 13 aree procedurali: competenze, qualifica e convalida anche IT, KPI, quarantena e rilascio, richiami, audit, terzi, non conformità, reclami, tracciabilità e vigilanza, continuità.
- Tracciabilità dei dati per 30 anni. Il codice SEC **non** si applica a sangue ed emocomponenti (art. 43.2.b). Vigilanza SAR/SAE con notifica e indagine (art. 44); piani di emergenza per gli enti critici (art. 67).
- Domini del vault: ISO 15189/ACCREDIA, Medicina Trasfusionale, GMP/Farmaceutico, Normativa, Sistemi di Gestione Qualità, Manutenzione/Facility.

## Recent Changes

- Pagine create: fonte Reg. 2024/1938; entità [[Wiki/entities/ECDC|ECDC]] e [[Wiki/entities/SoHO Coordination Board (SCB)|SoHO Coordination Board (SCB)]]; concetti [[Wiki/concepts/Sostanze di Origine Umana (SoHO)|Sostanze di Origine Umana (SoHO)]] e [[Wiki/concepts/Vigilanza ed Emovigilanza|Vigilanza ed Emovigilanza]].
- Pagine aggiornate: EDQM, Emocomponente, Plasma, Trasfusione, AGENAS, EDQM 22a ed. e Change-log, MDR, IVDR, gli indici (sources, entities, concepts, domini normativa e trasfusionale), index e overview.

## Active Threads

- Date transitorie degli artt. 81-84: in questa copia del testo risultano incoerenti (riportano il 2024 invece del 2027). Vanno verificate su eventuali rettifiche in GU UE.
- Prossimo passo suggerito: un confronto "Reg. SoHO art. 37 vs SIMTI 4a ed. vs ISO 15189:2024" in `comparisons/`.
- Non è ancora nota l'autorità nazionale SoHO italiana, né come verranno riallineati L. 219/2005 e i D.Lgs 207/208/261/2007 e 19/2018.
- DragonScale: `scripts/allocate-address.sh` fallisce perché `flock` non è disponibile in Git Bash. Nessuna pagina del vault ha un `address:`.
- Eseguire periodicamente "lint the wiki".
