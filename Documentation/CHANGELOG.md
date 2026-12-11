# Changelog

Tutte le date sono in formato GG/MM/AAAA. Il progetto usa Unity 6000.6.8f1 e URP 17.6.0.

## [1.0.1] - 11/12/2026

### Aggiunto

- Impostazioni organizzate per categorie (Grafica, Audio, Partita, Controlli, Accessibilità, Sistema) con navigazione laterale e una sola pagina visibile alla volta.
- Testi di aiuto per schermo intero, VSync, difficoltà, lingua e salvataggio automatico, con etichette localizzate IT/EN.

### Cambiato

- Menu principale e schermata di selezione modalità più compatti e leggibili.
- Palette e stile UI allineati al mockup blu notte/ciano approvato.
- Il pannello impostazioni mostra i controlli raggruppati e riduce lo spazio vuoto, mantenendo tutte le opzioni esistenti.
- Il cambio lingua aggiorna le schermate già aperte (impostazioni, pausa, selezione modalità, fine partita) senza ricaricare la scena.

### Corretto

- Il cambio lingua azzerava o scartava le altre impostazioni, inclusa la difficoltà scelta nella schermata modalità.
- Sovrapposizione tra il testo di salvataggio automatico e il pulsante di ripristino.
- Pulsante di chiusura che usciva dal pannello impostazioni.
- Hint di difficoltà e lingua troppo larghi per la colonna dei contenuti.

### Prestazioni

- Nessuna modifica a fisica, AI, bilanciamento o rendering: i numeri della release V1.0.0 restano validi.

## [1.0.0] - 10/12/2026

### Aggiunto

- Probe di release M6 (`M6ReleaseProbe`) per la tabella FPS 1080p di MainMenu e Stadium, tempi di caricamento, allocazioni managed per frame e soak test.
- Build diagnostica Development opzionale (`M6ReleaseTool.BuildWindowsDiagnostics`) per misurare `GC Allocated In Frame`, contatore rimosso dai player non-Development.
- Soak test automatico di 100 partite consecutive nella build Windows, con memoria working set/private (psapi), GC, errori ed eccezioni per partita.
- Verifica headless massiva da 1000 partite (334 Easy + 333 Normal + 333 Hard) con seed fisso e conteggio dei safety-cap.
- Log diagnostico del player in `persistentDataPath/logs/session.log`, con rotazione `session-1.log` e `session-2.log`.
- Versione schema nei salvataggi, scrittura atomica, backup `.bak`, recupero da corruzione e fallback ai default.
- Preset consigliato al primo avvio in base a CPU, RAM e memoria grafica; High resta selezionabile.
- Icona applicativa procedurale (nessun asset esterno), impostazioni release, documentazione di build e QA.

### Cambiato

- Versione prodotto a 1.0.0; build Windows x64 Mono con stripping Minimal, D3D11 e LZ4HC.
- I testi di stato della Difesa nella HUD usano etichette precalcolate, senza concatenazioni per frame.
- L'eccitazione del pubblico aggiorna lo shader globale solo quando il valore cambia in modo sensibile.
- Il repository delle impostazioni e quello delle statistiche carriera usano lo stesso helper atomico.

### Corretto

- Allocazioni GC per frame nella HUD difensiva (`RECUPERO x%`, `TUFFO ...`, `Mira tuffo: ...`).
- Perdita delle impostazioni quando `user_settings.json` era corrotto: ora si recupera il backup.
- Primo avvio su macchine piccole che partiva sempre a High.
- Warning URP di Motion Blur/Panini Projection eliminati alla fonte: componenti a valore zero rimossi dal volume di default e stripping delle varianti post-processing disattivato per la build release. Il probe finale riporta 0 warning.

### Prestazioni

- I numeri finali misurati sono riportati nel README, sezione "M6 - Release V1.0.0".
- Target di accettazione: 60 FPS a 1080p High, 1% low >= 45 FPS, zero allocazioni managed nel loop di gioco.

### Problemi noti

- Backend Windows IL2CPP non installato nell'Editor: la release usa Mono.
- D3D12 è bloccato dal filtro driver della macchina di test; la build usa D3D11.
- Animazioni e SFX in parte placeholder; arte blockout; rebind limitato al tasto pausa.
- Motion Blur non è attivo nel player: i componenti a valore zero sono stati rimossi dal volume di default per evitare i warning URP.
- Il fullscreen esclusivo non è disponibile sulla macchina di test (il driver riporta 887a0022 e ripristina 1760x990); la release usa `FullScreenWindow` a 1920x1080.
- I metadati PE dell'eseguibile restano quelli del player Unity (versione/file/company); la versione applicativa 1.0.0 è verificata a runtime.

## Milestone precedenti

- M5 - Polish AAA: preset grafici, post-processing, atmosfera, pubblico GPU-instanced, cinematiche, audio, UI, accessibilità.
- M4 - Flusso partita e UI completa: regole del rigore, modalità Attacco/Difesa, HUD, pausa, fine partita.
- M3 - Modalità Difesa: portiere giocabile, tuffi, AI del rigorista.
- M2 - Loop del tiro singolo: mira, potenza, fisica, portiere IA, animazioni.
- M1 - Stadio e asset di gioco.
- M0 - Setup progetto e pipeline.
