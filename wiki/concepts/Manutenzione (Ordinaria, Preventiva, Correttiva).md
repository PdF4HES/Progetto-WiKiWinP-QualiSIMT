---
type: concept
title: "Manutenzione (Ordinaria, Preventiva, Correttiva)"
created: 2026-06-14
updated: 2026-06-14
tags:
  - concept
  - manutenzione-facility
  - terminologia
status: active
related:
  - "[[Wiki/sources/UNI EN 13306-2018 Terminologia di Manutenzione]]"
  - "[[Wiki/sources/UNI 11063-2017 Manutenzione Ordinaria e Straordinaria]]"
  - "[[Wiki/concepts/Convalida e Qualificazione]]"
sources: []
---

# Manutenzione (Ordinaria, Preventiva, Correttiva)

## Due assi di classificazione indipendenti

La terminologia italiana della manutenzione utilizza spesso in modo intercambiabile coppie di termini che in realtà descrivono **due dimensioni distinte e indipendenti**:

1. **Dimensione tecnica/strategica** (politica di manutenzione) - definita da [[Wiki/sources/UNI EN 13306-2018 Terminologia di Manutenzione]]: **preventiva vs. correttiva** (e le loro sottocategorie).
2. **Dimensione contabile/amministrativa** (classificazione di budget) - definita da [[Wiki/sources/UNI 11063-2017 Manutenzione Ordinaria e Straordinaria]]: **ordinaria vs. straordinaria**.

Un intervento può quindi essere, ad esempio, "manutenzione correttiva ordinaria" (riparazione a guasto, imputata al budget annuale) oppure "manutenzione preventiva straordinaria" (un intervento programmato di grande portata che però capitalizza/rinnova il bene). Le due classificazioni **non coincidono** e vanno mantenute distinte.

## Dimensione tecnica: preventiva vs. correttiva (UNI EN 13306)

- **Manutenzione preventiva**: eseguita a intervalli predeterminati o secondo criteri prescritti, per ridurre la probabilità di guasto o la degradazione del funzionamento di un'entità.
  - **Su condizione (condition-based)**: basata sul monitoraggio di parametri/prestazioni dell'entità.
  - **Predittiva**: su condizione, con previsione derivata dall'analisi ripetuta dei parametri di degrado.
  - **Predeterminata**: a intervalli di tempo o numero di utilizzazioni stabiliti, senza indagine preliminare sulle condizioni.
- **Manutenzione correttiva**: eseguita dopo il rilevamento di un'avaria, per riportare l'entità in grado di svolgere la funzione richiesta.
  - **Immediata**: senza indugio, per evitare conseguenze inaccettabili.
  - **Differita**: ritardata secondo regole stabilite.
- **Manutenzione ciclica, su chiamata, migliorativa, a guasto**: termini complementari aggiunti da [[Wiki/sources/UNI 10147-2013 Termini Aggiuntivi Manutenzione]].

### Scelta della politica - criterio di criticità (UNI 10366)
[[Wiki/sources/UNI 10366-2007 Criteri di Progettazione della Manutenzione]] propone un approccio per scegliere la politica più adatta a ciascun bene: classificazione in base a un diagramma costo di manutenzione/manutenibilità a quattro quadranti, e un'**analisi di criticità in stile FMEA** (probabilità di guasto × gravità delle conseguenze × rilevabilità) per distinguere beni critici (su cui privilegiare politiche preventive/predittive) da beni non critici (per cui può essere accettabile la manutenzione a guasto).

## Dimensione contabile: ordinaria vs. straordinaria (UNI 11063)

- **Manutenzione ordinaria**: mantiene l'integrità e le caratteristiche funzionali originarie del bene, senza modificarne le specifiche; i costi rientrano nel **budget annuale** e sono imputati a **conto economico**.
- **Manutenzione straordinaria**: intervento non ricorrente, di importo elevato, che può estendere la **vita utile** o **modificare/migliorare** le caratteristiche originarie del bene (revamping, retrofit); può essere **capitalizzata come cespite** a bilancio.

Questa distinzione si basa su concetti di **contabilità generale vs. industriale** e su dimensioni di classificazione dei costi (insorgenza, composizione, destinazione, intenzione, imputazione) descritte in dettaglio nell'Appendice A di UNI 11063.

## Tempi e indicatori (UNI EN 13306, sez. 9-10)

- **UT (Uptime)**: tempo di funzionamento; **DT (Downtime)**: tempo di fuori servizio; **OT**: tempo operativo.
- **MTBF (Mean Time Between Failures)**: tempo medio tra guasti.
- **MTTR (Mean Time To Repair)**: tempo medio di riparazione.
- **MRT (Mean Restoration Time)**: tempo medio di fuori servizio.
- Questi tempi sono alla base del calcolo di **affidabilità**, **disponibilità** e **manutenibilità** (sez. 10 di UNI EN 13306), e degli indicatori KPI di [[Wiki/sources/UNI EN 15341-2019 Indicatori di Prestazione della Manutenzione (KPI)]] (in particolare i gruppi PHA e Mi della matrice KPI).

## Collegamento con Convalida e Qualificazione

Un intervento di manutenzione - specialmente su un'apparecchiatura critica - può richiedere, al termine, una **riqualificazione** (IQ/OQ/PQ, vedi [[Wiki/concepts/Convalida e Qualificazione]]) per verificare che le prestazioni siano ripristinate/confermate conformi alle specifiche. Questo è particolarmente rilevante per:

- **Manutenzione correttiva** su apparecchiature analitiche: dopo la riparazione, può essere necessaria una **OQ/PQ parziale** per dimostrare che lo strumento torna a fornire risultati conformi.
- **Manutenzione preventiva** pianificata: può essere l'occasione per eseguire verifiche periodiche di **taratura/calibrazione**, anch'esse parte del processo di qualificazione continua.
- **Manutenzione straordinaria** (es. sostituzione di un componente critico, aggiornamento software): tipicamente richiede una **riqualificazione completa** e una valutazione tramite **Change Control** (vedi [[Wiki/concepts/Convalida e Qualificazione]]).

## Collegamento con ISO 15189:2024

- **§6.3 (Strutture e condizioni ambientali)**: la manutenzione di impianti e infrastrutture (HVAC, impianti elettrici, sistemi di sicurezza) rientra nel piano di manutenzione delle strutture, con continuità operativa richiamata al §7.8.
- **§6.4 (Apparecchiature)**: richiede un programma di manutenzione (preventiva e correttiva) per le apparecchiature, con registrazioni degli interventi, e la gestione del ciclo di vita dell'apparecchiatura (collegabile a [[Wiki/sources/UNI ISO 55001-2015 Asset Management - Sistemi di Gestione]] per la dimensione strategica di asset management).

## Norme correlate

- [[Wiki/sources/UNI EN 13306-2018 Terminologia di Manutenzione]] - vocabolario di base (preventiva/correttiva/su condizione/predittiva).
- [[Wiki/sources/UNI 10147-2013 Termini Aggiuntivi Manutenzione]] - termini aggiuntivi (ciclica, su chiamata, migliorativa).
- [[Wiki/sources/UNI 10366-2007 Criteri di Progettazione della Manutenzione]] - criteri per scegliere la politica di manutenzione in base alla criticità del bene.
- [[Wiki/sources/UNI 11063-2017 Manutenzione Ordinaria e Straordinaria]] - distinzione contabile ordinaria/straordinaria.
- [[Wiki/sources/UNI EN 15341-2019 Indicatori di Prestazione della Manutenzione (KPI)]] - indicatori per misurare le prestazioni della manutenzione.
- [[Wiki/sources/UNI 10685-2007 Criteri per Contratti di Manutenzione Global Service]] - contrattualistica per la manutenzione esternalizzata.
