---
type: source
title: "Procedura Operativa Standard ISO 15189 - Gestione e Comunicazione dei Valori Critici (SOP-GEN-008)"
source_type: internal-procedure
file: ".raw/Procedura Operativa Standard ISO 15189 - Controllo dei Valori Critici.docx"
confidence: high
created: 2026-06-14
updated: 2026-06-14
tags:
  - source
  - pos-interna
  - iso-15189
status: active
related:
  - "[[Wiki/domains/iso-15189/_index]]"
  - "[[Wiki/sources/POS ISO 15189 - Procedura Generale]]"
sources: []
---

# Procedura Operativa Standard ISO 15189 - Gestione e Comunicazione dei Valori Critici (SOP-GEN-008)

## Summary

SOP template (codice SOP-GEN-008, Rev. 01) che disciplina l'identificazione, la validazione e la comunicazione dei "Valori Critici" o "di Panico" — risultati analitici che indicano un rischio immediato per la vita del paziente — garantendo tracciabilità totale dell'informazione. Segue fedelmente lo schema strutturale definito nella [[Wiki/sources/POS ISO 15189 - Procedura Generale]] (intestazione di controllo, scopo/campo di applicazione, responsabilità, gestione del rischio clinico, flusso operativo, riferimenti, modulistica, storico revisioni). Il documento descrive in dettaglio il flusso operativo dall'identificazione tecnica del valore critico, alla validazione clinica con regola del Delta Check, alla comunicazione telefonica d'urgenza con tecnica del Read-Back, fino alla registrazione tracciata sul Sistema Informativo di Laboratorio (LIS). Si collega tematicamente alla validità dei risultati e ai processi post-esame della norma ISO 15189 (§7.4.2 segnalazione dei risultati).

## Key Points

- **Intestazione documento**: SOP-GEN-008, Rev. 01, Data Entrata in Vigore 12/06/2026, Stato "Esecutivo", con firme di esempio (Redatto da TSLB, Verificato da Responsabile Qualità, Approvato da Direttore Lab.).
- **1. Scopo e Campo di Applicazione**: garantire che i risultati indicanti un rischio immediato per la vita del paziente siano identificati, validati e comunicati al medico curante o al reparto nel minor tempo possibile, con tracciabilità totale. Si applica a tutti i campioni biologici processati e a tutto il personale tecnico, biologico e medico coinvolto nella validazione.
- **2. Responsabilità**:
  - **TSLB**: identifica l'allarme sul sistema analitico, verifica l'idoneità tecnica del dato (esclude problemi pre-analitici/strumentali) e allerta il validatore.
  - **Validatore (Biologo/Medico)**: effettua la validazione clinica, approva il dato e attiva la comunicazione d'urgenza.
  - **Direttore del Laboratorio**: approva e revisiona periodicamente l'elenco dei limiti dei valori critici in accordo con i clinici di riferimento.
- **3. Gestione del Rischio Clinico**:
  - Rischio 1 (mancata segnalazione da parte dell'analizzatore) → mitigazione: blocco automatico via LIS e allarme visivo/acustico non bypassabile per valori oltre soglia.
  - Rischio 2 (errato destinatario della comunicazione) → mitigazione: obbligo di registrare nome/cognome/ruolo del ricevente e applicare la tecnica del **Read-Back** (ripetizione a voce del valore comunicato).
- **4. Descrizione delle Attività (Flusso Operativo)**:
  - **4.1 Identificazione e Verifica Tecnica**: al manifestarsi di un valore critico (da Tabella Allegato A), il TSLB sospende l'invio automatico del referto, verifica lo stato del campione (emolisi, lipemia, coaguli) e i CQI della seduta; in caso di dubbio o assenza di storico, ripete il test in duplicato.
  - **4.2 Validazione e Attivazione dell'Urgenza**: il Validatore confronta il dato con la storia clinica/precedenti (regola del **Delta Check**), apporta firma elettronica di validazione; da quel momento decorre un target di comunicazione entro **15 minuti**.
  - **4.3 Comunicazione e Tracciabilità**: per pazienti ricoverati contatto telefonico con la medicheria di reparto; per pazienti esterni contatto con il Medico di Medicina Generale (MMG) o, se non reperibile, con il paziente stesso (invito al Pronto Soccorso o attivazione canali di emergenza). Procedura di comunicazione standardizzata: identificazione del Validatore, richiesta generalità dell'interlocutore, comunicazione dati paziente e valore critico, obbligo di Read-Back.
  - **4.4 Registrazione sul LIS**: apertura scheda eventi paziente e inserimento obbligatorio in campo note protetto (Modulo digitale MOD-QUAL-012) di data/ora telefonata, generalità e qualifica del ricevente, esito Read-Back (positivo/negativo), eventuali note cliniche.
- **5. Riferimenti Bibliografici e Normativi**: UNI EN ISO 15189:2024 §7.4.2 (Segnalazione dei risultati); Regolamento Tecnico ACCREDIA RT-35; Linee Guida Nazionali SIBioC-SIPMeL su gestione e armonizzazione dei valori critici.
- **6. Modulistica e Registrazioni**: MOD-QUAL-012 (registro elettronico delle comunicazioni telefoniche, integrato nel LIS); Allegato A (Tabella delle soglie dei valori critici per analita).
- **7. Storico delle Revisioni**: Rev. 00 (10/01/2022) — prima emissione per ISO 15189:2012; Rev. 01 (12/06/2026) — adeguamento a ISO 15189:2024, aggiunta della sezione "Gestione del Rischio Clinico" e dell'obbligo formale di Read-Back.

## Entities Mentioned

- [[TSLB (Tecnico Sanitario di Laboratorio Biomedico)]] — responsabile dell'identificazione dell'allarme e della verifica tecnica preliminare.
- [[Validatore (Biologo / Medico)]] — responsabile della validazione clinica e dell'attivazione della comunicazione d'urgenza.
- [[Direttore del Laboratorio]] — approva l'elenco dei limiti dei valori critici.
- [[ACCREDIA]] — riferimento al Regolamento Tecnico RT-35 citato come fonte normativa.
- [[SIBioC]] / [[SIPMeL]] — fonti delle linee guida nazionali sulla gestione dei valori critici.
- [[Sistema Informativo di Laboratorio (LIS)]] — sistema software centrale per allarmi, blocco referti e registrazione delle comunicazioni.

## Concepts Introduced

- [[Valori Critici / di Panico]] — risultati analitici indicanti rischio immediato per la vita del paziente, soggetti a procedura di comunicazione urgente e tracciata.
- [[Read-Back]] — tecnica di sicurezza nella comunicazione orale: il ricevente ripete ad alta voce il dato comunicato per escludere errori di trascrizione.
- [[Delta Check]] — confronto del risultato attuale con i valori storici del paziente come strumento di validazione clinica.
- [[MOD-QUAL-012]] — modulo/registro digitale per la tracciabilità delle comunicazioni dei valori critici.

## Notes

Questo documento è esplicitamente presentato come una **proposta di impianto/template** ("Puoi utilizzare questo testo come base e compilarlo o adattarlo con i dati, i software (LIS) e i ruoli specifici del tuo laboratorio"), con dati di esempio generici (nomi fittizi Dott.sa A. Rossi, Dott. M. Bianchi, Dott. G. Verdi) e segnaposto come "[LOGO LABORATORIO]". È la SOP di esempio anticipata nella [[Wiki/sources/POS ISO 15189 - Procedura Generale]] e fa riferimento esplicito all'Allegato A, dettagliato nel documento [[Wiki/sources/POS ISO 15189 - Tabella Valori Critici]]. Si collega ai contenuti dei corsi sulla validità dei risultati e sui processi post-esame della ISO 15189 (cfr. [[Wiki/sources/Corso ISO 15189 edXV - 6_5 Validità dei Risultati]] e [[Wiki/sources/Corso ISO 15189 edXV - 6_6 Processi Post-esame]]).
