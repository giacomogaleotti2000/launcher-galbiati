# Processo delle modifiche al launcher

1. Registrare il problema in una issue o PR: versione del launcher, piattaforma, fase del flusso,
   comportamento osservato e atteso. Omettere token e dati personali.
2. Identificare il contratto coinvolto: API GitHub, `manifest.json`, nome degli archivi,
   SHA-256, percorso di installazione, stato salvato o aggiornamento automatico. Se il contratto
   coinvolge il convertitore, verificare e aggiornare anche `../HIDENH-to-SIEMENS`.
3. Per un difetto, aggiungere un test di regressione locale prima della correzione. Coprire sia
   il successo sia l'errore rilevante (ad esempio archivio o manifest non valido).
4. Aggiornare `README.md` e `docs/launcher.md` nella stessa modifica quando cambiano istruzioni,
   messaggi, compatibilità o comportamento. Documentare eventuali passi di migrazione.
5. Eseguire i tre controlli indicati in `CLAUDE.md`; registrare risultato e impedimenti nel modello
   di PR. Per una modifica del rilascio verificare anche il workflow in `.github/workflows/` e lo
   script in `scripts/`.

Il lavoro è completo quando comportamento, documentazione, test e compatibilità con il manifest
del convertitore concordano. Una prova non eseguibile nell'ambiente corrente resta esplicitamente
da completare, con il comando e il motivo registrati.
