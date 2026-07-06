---
type: concept
title: "Asset Management e Facility Management"
created: 2026-06-14
updated: 2026-06-14
tags:
  - concept
  - manutenzione-facility
  - asset-management
  - facility-management
  - sistemi-di-gestione
status: active
related:
  - "[[Wiki/sources/UNI ISO 55001-2015 Asset Management - Sistemi di Gestione]]"
  - "[[Wiki/sources/UNI ISO 55002-2015 Asset Management - Linee Guida Applicative]]"
  - "[[Wiki/sources/UNI EN ISO 41001-2018 Facility Management - Sistemi di Gestione]]"
  - "[[Wiki/sources/UNI EN ISO 41011-2018 Facility Management - Vocabolario]]"
  - "[[Wiki/sources/UNI EN ISO 41012-2018 Facility Management - Approvvigionamento Strategico e Accordi]]"
sources: []
---

# Asset Management e Facility Management

## Due framework paralleli, entrambi HLS

**Asset Management (AM)** e **Facility Management (FM)** sono due famiglie di norme che condividono la stessa **High Level Structure (HLS)** a 10 clausole (Context, Leadership, Planning, Support, Operation, Performance evaluation, Improvement) - la stessa struttura di ISO 9001 e ISO 14001 - e che sono **esplicitamente collegate** a livello terminologico:

- **Asset Management**: [[Wiki/sources/UNI ISO 55001-2015 Asset Management - Sistemi di Gestione]] (requisiti, certificabile) + [[Wiki/sources/UNI ISO 55002-2015 Asset Management - Linee Guida Applicative]] (guida applicativa, non certificabile), entrambe basate sulla terminologia di ISO 55000.
- **Facility Management**: [[Wiki/sources/UNI EN ISO 41001-2018 Facility Management - Sistemi di Gestione]] (requisiti, certificabile) + [[Wiki/sources/UNI EN ISO 41011-2018 Facility Management - Vocabolario]] (terminologia) + [[Wiki/sources/UNI EN ISO 41012-2018 Facility Management - Approvvigionamento Strategico e Accordi]] (guida su sourcing e accordi).

Il collegamento esplicito tra i due framework è nel vocabolario FM: **ISO 41011 definisce "asset" e "asset management" citando direttamente ISO 55000** (def. 3.2.1 e 3.2.1.1), riconoscendo che la gestione dei beni fisici è una componente del facility management più ampio (che include anche persone, processi, spazi).

## Cosa distingue AM da FM

- **Asset Management (ISO 55001/55002)**: focus su **come realizzare valore dai beni** (asset) di un'organizzazione nel raggiungimento dei suoi obiettivi. Si applica a qualunque tipo di bene (impianti, infrastrutture, apparecchiature, IT, ecc.) e introduce strumenti come il **Piano Strategico di gestione dei beni (SAMP)**, la pianificazione del ciclo di vita, la gestione del decadimento/condizione, e un approccio esplicitamente **risk-based** (richiamo a ISO 31000).
- **Facility Management (ISO 41001/41011/41012)**: focus sulla **funzione organizzativa che integra persone, luogo (place) e processo nell'ambiente costruito** per migliorare la qualità di vita delle persone e la produttività del core business. Comprende servizi di supporto (facility services), gestione dello spazio/posto di lavoro, e processi di **approvvigionamento strategico (sourcing)** e gestione di accordi/contratti di servizio.

In sintesi: l'**Asset Management** è il framework strategico per governare il **portafoglio di beni** (compresi gli asset fisici del laboratorio), mentre il **Facility Management** è il framework per organizzare i **servizi e i processi** che mantengono operativo l'ambiente in cui quei beni e le persone operano - inclusa la manutenzione come uno dei facility service.

## Vocabolario chiave condiviso (ISO 41011 / ISO 55000)

- **Asset (bene)**: elemento, cosa o entità che ha valore potenziale o effettivo per un'organizzazione.
- **Asset management**: attività coordinata di un'organizzazione per realizzare valore dai beni.
- **Facility**: insieme di beni costruiti, installati o predisposti per soddisfare le esigenze di un'entità.
- **Built environment (ambiente costruito)**: collezione di edifici, infrastrutture e opere costruite.
- **Service Level Agreement (SLA)**: documento concordato tra demand organization e fornitore di servizi su prestazioni, misurazione e condizioni del servizio - strumento chiave sia per i contratti FM (ISO 41012, Annex D) sia per i contratti di manutenzione (vedi [[Wiki/sources/UNI 10685-2007 Criteri per Contratti di Manutenzione Global Service]]).

## Sourcing strategico e contratti

[[Wiki/sources/UNI EN ISO 41012-2018 Facility Management - Approvvigionamento Strategico e Accordi]] fornisce un processo strutturato (identificazione esigenze → traduzione in requisiti → determinazione livelli di servizio → analisi make-or-buy → selezione fornitore → preparazione e gestione dell'accordo → misurazione delle prestazioni) per l'approvvigionamento di servizi FM, inclusi servizi di manutenzione. Questo framework moderno (2018) si affianca a [[Wiki/sources/UNI 10685-2007 Criteri per Contratti di Manutenzione Global Service]] (2007, focalizzata specificamente sui contratti di manutenzione "basati sui risultati"), offrendo strumenti aggiornati per contrattualizzare la manutenzione esternalizzata delle apparecchiature critiche.

## Relazione con la manutenzione (UNI EN 13306 e correlate)

La **manutenzione** (vedi [[Wiki/concepts/Manutenzione (Ordinaria, Preventiva, Correttiva)]]) è una delle attività operative che rientrano sia nell'asset management (come componente della gestione del ciclo di vita dei beni - Annex A di ISO 55001/55002) sia nel facility management (come facility service). La bibliografia di [[Wiki/sources/UNI EN 15341-2019 Indicatori di Prestazione della Manutenzione (KPI)]] cita esplicitamente **ISO 55001** e **EN 16646 (Maintenance within physical asset management)**, confermando l'integrazione tra i due ambiti: gli indicatori KPI di manutenzione (in particolare i gruppi PHA - Physical Asset e A&S - Administration & Supply) alimentano le decisioni di asset management.

## Applicazione al SIMT

Per un laboratorio SIMT in fase di accreditamento ISO 15189:2024:

- **§6.3 (Strutture e condizioni ambientali)**: il framework FM (ISO 41001) può guidare la gestione integrata degli spazi, degli impianti e dei servizi di supporto (pulizie, sicurezza, manutenzione impiantistica).
- **§6.4 (Apparecchiature)**: il framework AM (ISO 55001/55002) può guidare la gestione strategica del portafoglio di apparecchiature critiche (analizzatori, frigoemoteche, centrifughe, congelatori per plasma), inclusi pianificazione del ciclo di vita, criticità, sostituzione/dismissione.
- **§7.8 (Continuità operativa)**: sia AM che FM forniscono strumenti (piani di asset management, SLA, contratti global service) per garantire la continuità dei servizi critici in caso di guasto o fermo di apparecchiature/infrastrutture.
- **§8.6 (Miglioramento)**: gli indicatori KPI (UNI EN 15341) e il ciclo PDCA, esplicitamente richiamato sia da ISO 41001 (Figura 1) che da EN 15341 (Figura 3 - Deming Cycle), forniscono il meccanismo di miglioramento continuo applicabile sia alla manutenzione che alla gestione di asset e facility - vedi anche [[Wiki/concepts/Approccio per Processi e PDCA]].

## Norme correlate

- [[Wiki/sources/UNI ISO 55001-2015 Asset Management - Sistemi di Gestione]] - requisiti HLS per il sistema di asset management.
- [[Wiki/sources/UNI ISO 55002-2015 Asset Management - Linee Guida Applicative]] - guida applicativa a ISO 55001.
- [[Wiki/sources/UNI EN ISO 41001-2018 Facility Management - Sistemi di Gestione]] - requisiti HLS per il sistema di facility management.
- [[Wiki/sources/UNI EN ISO 41011-2018 Facility Management - Vocabolario]] - terminologia FM, collegata a ISO 55000.
- [[Wiki/sources/UNI EN ISO 41012-2018 Facility Management - Approvvigionamento Strategico e Accordi]] - sourcing strategico e accordi FM.
- [[Wiki/concepts/Manutenzione (Ordinaria, Preventiva, Correttiva)]] - la manutenzione come attività operativa di AM/FM.
- [[Wiki/sources/UNI EN 15341-2019 Indicatori di Prestazione della Manutenzione (KPI)]] - KPI che collegano manutenzione e asset management.
