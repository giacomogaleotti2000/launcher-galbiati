# Istruzioni per Claude Code — launcher

Il launcher installa e aggiorna l'app del repository privato `../HIDENH-to-SIEMENS`.
Prima di modificare il codice leggi `docs/processo_modifiche.md`, `README.md` e
`docs/launcher.md`. Controlla `git status` e conserva le modifiche già presenti.

## Ogni modifica

1. Identifica il flusso interessato: accesso alle Release, manifest, verifica SHA-256,
   estrazione, installazione per utente, avvio o aggiornamento del launcher.
2. Definisci il comportamento atteso e, per un difetto, aggiungi una regressione che lo riproduca.
   I test di rete devono usare il server locale dei test; non usare token o Release reali nei test.
3. Aggiorna insieme codice, `README.md`, `docs/launcher.md` e la documentazione del convertitore
   quando cambia il contratto tra i due repository (nomi asset, manifest, piattaforme, versioni).
4. Esegui `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`
   e `cargo test --workspace --locked`. Se un ambiente vieta il bind locale dei test HTTP,
   registra il blocco e ripeti quei test in un ambiente che lo consente.
5. Nel commit o nella PR registra richiesta, comportamento, file/documenti, prove e limiti usando
   `.github/PULL_REQUEST_TEMPLATE.md`.

Non inserire token, credenziali o dati di clienti in codice, log, test o documentazione. Non
ridurre i controlli di integrità degli archivi per far passare un test o un'installazione.
