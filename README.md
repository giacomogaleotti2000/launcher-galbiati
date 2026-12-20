# GALBIATI LAUNCHER

Per modificare il launcher con Claude Code o manualmente, seguire [`CLAUDE.md`](CLAUDE.md)
e il [`processo delle modifiche`](docs/processo_modifiche.md).

Installa, apre e aggiorna le app sviluppate internamente a Galbiati Costruzioni Meccaniche (oggi HEIDENHAIN-SIEMENS
CONVERTER) su **Windows** e **macOS (Apple Silicon)**.

## Scaricare il launcher

Dalla pagina **[Releases](https://github.com/giacomogaleotti2000/launcher-galbiati/releases/latest)**
di questo repository, nessun account necessario:

- Windows: `cnc-launcher-<versione>-windows-x64.zip` -> estrai, avvia `cnc-launcher.exe` e premi
  **Installa per questo utente** (si copia in `%LOCALAPPDATA%`, crea i collegamenti; nessuna password
  di amministratore, nemmeno per gli aggiornamenti)
- macOS: `cnc-launcher-<versione>-macos-arm64.tar.gz` -> estrai e avvia `cnc-launcher`

Il launcher non e' firmato: al primo avvio Windows (SmartScreen) chiede *Ulteriori informazioni ->
Esegui comunque*, macOS chiede *clic destro -> Apri*.

## Installare le app

Le app stanno in un repository **privato**: al primo avvio il launcher chiede un token GitHub di sola lettura, che si ottiene da chi gestisce il software. Il token viene conservato nel portachiavi del sistema. Poi **Installa** / **Aggiorna** / **Apri** dalla Libreria. Dettagli: [docs/launcher.md](docs/launcher.md).

## Sviluppo

```bash
cargo run -p launcher_app
cargo test --workspace
```

Nuova versione: tag `launcher-vX.Y.Z` -> la GitHub Action compila Windows e macOS e pubblica la Release
(repository pubblico: minuti di GitHub Actions gratuiti). I launcher installati la trovano da soli e
propongono **Aggiorna launcher**.
