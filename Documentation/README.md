# Penalties Simulator

Simulatore 3D di rigori per PC, sviluppato in Unity 6 con pipeline URP. Il progetto punta a un'esperienza arcade-realistica: scelta della zona da colpire, portiere avversario con IA, telecamera cinematografica, feedback audio/visivo e una presentazione da titolo premium.

> **Stato attuale: V1.0.1 — release Windows x64 (aggiornamento UI e impostazioni).** Il gioco include menu completo, selezione modalità e difficoltà, match a rigori con Attacco e Difesa, scoreboard, pausa, impostazioni a categorie, accessibilità, statistiche carriera, salvataggi robusti e log diagnostico. La build distribuibile è in `Builds/Release/PenaltiesSimulator_v1.0.1/` (Mono, D3D11, 1920x1080 `FullScreenWindow`); i numeri di prestazioni della V1.0.0 restano validi, mentre modifiche, verifiche e hash della V1.0.1 sono nella sezione **M6.1 - Release V1.0.1** più sotto.

---

## Obiettivo del gioco

- Calciare rigori contro un portiere controllato dall'IA.
- Difendere la porta nei panni del portiere contro un rigorista controllato dall'IA.
- Mirare a zone diverse della porta con precisione e gestione del rischio, oppure scegliere direzione e altezza del tuffo.
- Scegliere la difficoltà dell'avversario e affrontare una serie di tiri.
- Godere di una presentazione curata: camera cinematografica, illuminazione da stadio, post-processing, audio e HUD.

Il target tecnico è **1920×1080 a 60 FPS** su PC di fascia media.

---

## Requisiti

| Voce | Versione / nota |
| --- | --- |
| Sistema operativo | Windows 10/11 a 64 bit |
| Editor | Unity **6000.6.8f1** (Supported release, non LTS) |
| Render pipeline | Universal Render Pipeline (URP) **17.6.0** |
| Camera | Cinemachine **6.6.0** (pacchetto builtin di Unity 6.6) |
Animazione procedurale | Animation Rigging **6.6.0** |
| Input | Input System **1.20.1** |
| Modellazione | Blender **5.3** (opzionale per aprire i sorgenti in `Blender/M1/`) |
| Git | Git 2.55+; Git LFS installato, non ancora necessario |
| Risoluzione target | 1920×1080, VSync attivo, qualità `PC` |

### Nota sulla versione di Unity

La versione **6000.6.8f1** è una release **Supported**, non una LTS. La scelta è stata approvata esplicitamente per questo progetto; non è consigliabile aggiornare l'editor senza una verifica delle milestone successive. Il progetto è configurato con color space **Linear**, Input System attivo e quality tier **PC**.

---

## Aprire il progetto

1. Aprire **Unity Hub**.
2. Selezionare **Add project from disk** e scegliere la cartella `My project`.
3. Aprire il progetto con Unity **6000.6.8f1**.
4. Attendere la risoluzione dei pacchetti e la compilazione degli assembly.
5. Aprire una delle scene in `Assets/_Project/Scenes/`:
   - `MainMenu.unity` — scena menu di base (ancora senza UI di navigazione).
   - `Stadium.unity` — scena stadio con i loop M2+M3: Attacco (mira, potenza, fisica del pallone, rigorista animato, portiere IA, esiti, camera, audio, reset) e Difesa (portiere umano, rigorista IA, tuffi, parate fisiche, camera dedicata e HUD). `Tab` cambia ruolo.
   - `Test_BallPhysics.unity` — scena isolata con tiri fissi e log eventi, utile per tarare la fisica senza input di mira.

In alternativa, da terminale:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project"
```

### Verifica automatica M0

Da Unity: **Penalties Simulator → Validate M0 Setup**.

Da batch mode:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -batchmode -quit `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project" `
  -executeMethod PenaltiesSimulator.Editor.ProjectValidator.RunFromBatch `
  -logFile "m0-validation.log"
```

La validazione controlla identità del prodotto, scene, Input Actions, profilo di post-processing, Build Settings e quality tier. Il comando restituisce exit code 0 e logga `[M0] Validation passed` in caso di successo.

### Verifica automatica M1

Da Unity: **Penalties Simulator → Validate M1 Integration**.

Da batch mode:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -batchmode -quit `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project" `
  -executeMethod PenaltiesSimulator.Editor.M1Validator.RunFromBatch `
  -logFile "m1-validation.log"
```

La validazione controlla asset sorgente, prefab, LODGroup, Rigidbody, collider e Physic Material del pallone, collider della porta, avatar Humanoid e controller dei personaggi, e i contenuti della scena `Stadium`. Un esito positivo logga `[M1] Validation passed`.

Per ricostruire da zero materiali, prefab, scena e preview M1:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -batchmode -disableAnalytics `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project" `
  -executeMethod PenaltiesSimulator.Editor.M1BatchBuild.RunFromBatch `
  -logFile "m1-build.log"
```

Il batch salva `%TEMP%\opencode\m1_unity_preview.png`, scrive `PASS` in `%TEMP%\opencode\m1_batch_result.txt` e termina con `[M1] Batch build PASS`.

### Verifica automatica M2+M3

Da Unity: **Penalties Simulator → Validate M2+M3**.

Da batch mode:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -batchmode -quit `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project" `
  -executeMethod PenaltiesSimulator.Editor.M2Validator.RunFromBatch `
  -logFile "m3-validation.log"
```

La validazione controlla layer e tag, config ScriptableObject (`KeeperConfig`, `PenaltySessionConfig`), Physic Material, riferimenti serializzati di `InputReader`, `AimController`, `PenaltyKickController`, `ShotResolver`, `PenaltySessionController`, `CameraDirector`, `AudioManager` e `GameplayHud`, le sorgenti umane/bot di rigorista e portiere, le azioni `Keeper*` e `ModeToggle` dell'Input System, i tre profili di difficoltà (keeper e rigorista), i controller Humanoid e l'Animation Event `OnKickContact`, gli otto SFX generati e il mixer Master/SFX, i collider di presa su mani, avambracci, gambe e piedi, le camere di mira/tiro/difesa, le scene `Stadium` e `Test_BallPhysics` e l'assembly di test. Un esito positivo logga `[M3] Validation passed: shared kick/keeper controllers, Attack/Defense sources, defense camera, HUD, audio and tests are ready.`

Per ricostruire config, materiali, prefab, animazioni, SFX, mixer, scena `Stadium` e scena `Test_BallPhysics`:

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -batchmode -quit `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project" `
  -executeMethod PenaltiesSimulator.Editor.M2SceneBuilder.RunFromBatch `
  -logFile "m3-build.log"
```

Il builder è idempotente: aggiorna gli asset esistenti, ricrea i controller e i SFX mancanti, ricrea il root `M2 Gameplay` e risalva le scene. Termina con `[M2] Part A+B batch build PASS`.

I builder di Parte B possono essere eseguiti anche separatamente:

- **Penalties Simulator → Build M2 Part B Animations** (import Humanoid, Animation Event, controller, IK pass);
- **Penalties Simulator → Build M2 Part B Audio** (WAV locali e mixer Master/SFX).

### Test Play Mode

I test coprono solver del tiro, determinismo, rilevamento di gol/pali/traversa, scelte del portiere con seed, tenuta del risultato e reset automatico, wiring della scena `Stadium`, un tiro reale, il loop completo e la Modalità Difesa M3: zone del rigorista bot per difficoltà, miss forzati, classificazione presa/respinta/deviazione, blocco della direzione del tuffo, recupero, cambio ruolo Attacco↔Difesa e reset del loop difensivo.

```powershell
& "C:\Program Files\Unity\Hub\Editor\6000.6.8f1\Editor\Unity.exe" `
  -batchmode `
  -projectPath "C:\Users\thoma\Desktop\penalties_simualtor\My project" `
  -runTests -testPlatform PlayMode `
  -testResults "$env:TEMP\opencode\m3_tests.xml" `
  -logFile "$env:TEMP\opencode\m3_tests.log"
```

Risultato atteso: **33 test superati, 0 falliti, 0 saltati**. I tre test di performance loggano frame time e marker `PlayerLoop` del Profiler: pallone isolato, loop d'attacco completo e loop difensivo completo.

---

## Controlli attuali (M2+M3)

### Attacco (M2, invariato)

| Azione | Mouse / tastiera | Gamepad |
| --- | --- | --- |
| Mirare | Mouse | Stick destro |
| Caricare il tiro | Tieni premuto tasto sinistro | Tieni premuto `RT` |
| Calciare | Rilascia il tasto sinistro | Rilascia `RT` |
| Reset pallone | `R` | `West` (X) |
| Blocca / rilascia cursore | `Esc` | `Start` |

Il tiro parte solo se il pallone è fermo vicino al dischetto. La barra di potenza si riempie in circa 1,1 s; la zona verde centrale è il punto dolce, la fascia rossa è la zona a rischio. Mirare fuori dallo specchio della porta è possibile: il reticolo diventa rosso e il tiro può finire fuori.

Al rilascio, il `ShotResolver` passa in `Shooting`, il rigorista avvia la rincorsa e il pallone parte al contatto con l'Animation Event. Quando il pallone si ferma, esce dal campo o scade il timeout di sicurezza, compare l'esito (`GOL`, `PARATA`, `PALO`, `TRAVERSA`, `FUORI`) e i contatori in alto a destra si aggiornano. Dopo **1,8 s** il pallone, il rigorista e il portiere tornano in posizione e il loop riparte in `Aiming`. `R` annulla il tiro in corso e resetta subito.

### Difesa (M3)

| Azione | Mouse / tastiera | Gamepad |
| --- | --- | --- |
| Cambia ruolo Attacco/Difesa | `Tab` | `North` (Y / Triangolo) |
| Muovi il portiere | `A` / `D` o frecce sinistra/destra | Stick sinistro (asse X) |
| Alza / abbassa la mira del tuffo | `W` / `S` o frecce su/giù | Stick destro (asse Y) |
| Mira laterale del tuffo | Movimento orizzontale del mouse | Stick destro (asse X) |
| Tuffati | `Spazio` o tasto sinistro | `South` (A) o `RT` |
| Reset difesa | `R` | `West` (X) |
| Blocca / rilascia cursore | `Esc` | `Start` |

In Difesa la telecamera si porta dietro e sopra il portiere, guardando verso il dischetto. L'HUD mostra il ruolo, la direzione/altezza selezionata per il tuffo, la barra di recupero e il messaggio dell'esito; il reticolo d'attacco scompare. Il rigorista bot aspetta un tempo leggibile, poi parte con la stessa rincorsa e lo stesso Animation Event del giocatore.

Il tuffo può essere richiesto in qualsiasi momento, ma la finestra minima di reazione parte dal contatto col pallone: durante la rincorsa il comando viene trattenuto. Una volta iniziato il tuffo, la direzione è **bloccata** fino alla fine del recupero. Il portiere si tuffa in sei direzioni (sinistra/centro/destra × bassa/alta); la mira `W`/`S` e il mouse/stick destro scelgono l'altezza prima del tuffo. Dopo il tuffo il portiere torna in posizione con un recupero di **0,72 s**; il reset del pallone e del loop è automatico. `Tab` cambia ruolo subito e annulla il tiro in corso, riportando la scena in `Aiming`.

Nella scena isolata `Test_BallPhysics` i tasti `1`–`4` eseguono tiri fissi ripetibili:

| Tasto | Tiro |
| --- | --- |
| `1` | Palo sinistro |
| `2` | Traversa |
| `3` | Rete, centro |
| `4` | Erba, tiro basso |
| `R` | Reset pallone |

---

## Struttura del repository

```text
My project/
├── Assets/
│   ├── _Project/
│   │   ├── Art/
│   │   │   ├── Animations/Mixamo/  # Arm Stretching, Run Forward, Sprint
│   │   │   ├── Animations/M2/      # Clip Humanoid M2, controller Striker/Goalkeeper
│   │   │   ├── Materials/M1/       # Materiali URP degli asset M1
│   │   │   ├── Materials/M2/       # Physic Material: palla, erba, telaio, rete
│   │   │   ├── Materials/Characters/
│   │   │   ├── Models/M1/          # Pallone, Porta, Stadio
│   │   │   ├── Models/Characters/  # Striker, Goalkeeper
│   │   │   └── Textures/           # BaseColor, Normal, Mask
│   │   ├── Audio/
│   │   │   ├── Mixers/             # M2_AudioMixer: Master + SFX
│   │   │   ├── Music/
│   │   │   └── SFX/                # WAV M2 generati localmente
│   │   ├── Editor/                 # Strumenti e validazione M0–M3
│   │   ├── Prefabs/M1/             # Pallone, Porta, Stadio, Rigorista, Portiere
│   │   ├── Scenes/                 # MainMenu, Stadium, Test_BallPhysics
│   │   ├── ScriptableObjects/
│   │   │   ├── Core/               # GameSettings
│   │   │   ├── Gameplay/           # BallPhysicsConfig, ShotConfig, KeeperConfig, PenaltySessionConfig
│   │   │   ├── AI/                 # Difficulty_Easy/Normal/Hard
│   │   │   ├── Audio/
│   │   │   ├── Rules/
│   │   │   └── UI/
│   │   ├── Scripts/
│   │   │   ├── AI/                 # PenaltiesSimulator.AI: brain keeper e rigorista, memoria, difficoltà
│   │   │   ├── Audio/              # PenaltiesSimulator.Audio: routing SFX
│   │   │   ├── Core/               # PenaltiesSimulator.Core
│   │   │   ├── Gameplay/           # Fisica, mira, tiro, fonti player/bot, portiere, sessione, resolver, camera
│   │   │   ├── UI/                 # HUD del loop, difesa e contatori
│   │   │   └── Utils/              # PenaltiesSimulator.Utils
│   │   ├── Tests/
│   │   │   └── PlayMode/           # Test NUnit Play Mode, inclusi loop e profiling
│   │   ├── Settings/
│   │   │   ├── Input/              # Input Actions
│   │   │   └── Rendering/          # URP asset, renderer, volume profile
│   │   └── VFX/
│   └── ...
├── Blender/M1/                     # Sorgenti .blend M1 (Pallone, Porta, Stadio)
├── Blender/Characters/             # Sorgenti .blend dei personaggi e delle azioni M2
├── Packages/
├── ProjectSettings/
├── .gitattributes
├── .gitignore
└── README.md
```

### Assembly definitions

Il codice è separato in assembly dedicati per ridurre i tempi di compilazione e mantenere chiare le dipendenze:

- `PenaltiesSimulator.Core` — identità, costanti e `GameSettings` (sensibilità mira).
- `PenaltiesSimulator.Gameplay` — fisica del pallone, solver del tiro, mira, rilevamento del gol, input, fonti di controllo umane/bot, portiere fisico, sessione Attacco/Difesa, resolver del loop e regia camera.
- `PenaltiesSimulator.AI` — profili di difficoltà, brain deterministico del portiere, brain del rigorista bot, lettura del tiro e memoria adattiva limitata.
- `PenaltiesSimulator.UI` — HUD del loop (reticolo, zone, barra di potenza, esiti, contatori, anteprima del tuffo e recupero in Difesa).
- `PenaltiesSimulator.Audio` — routing degli SFX sul mixer Master/SFX.
- `PenaltiesSimulator.Utils` — utility condivise (es. selezione pesata deterministica).
- `PenaltiesSimulator.Editor` — strumenti editor e validazione; non inclusa nelle build.
- `PenaltiesSimulator.Tests.PlayMode` — test NUnit Play Mode; esclusa dalle build tramite `UNITY_INCLUDE_TESTS`.

---

## Scelte tecniche

### URP invece di HDRP

URP è stato scelto per raggiungere con maggiore prevedibilità l'obiettivo **1080p/60 FPS** su hardware di fascia media, mantenendo tempi di iterazione rapidi e un costo GPU contenuto. HDRP offre effetti più avanzati, ma il suo costo di rendering e la complessità di configurazione non sono giustificati per un simulatore di rigori con una singola scena di gioco. La resa "AAA" sarà ottenuta con direzione artistica, illuminazione, post-processing e audio curati, non con effetti pesanti a tutti i costi.

### Cinemachine

Cinemachine gestisce la camera cinematografica e le transizioni del menu/stadio. La versione **6.6.0** è quella risolta dal Package Manager per Unity 6.6; il pacchetto è di tipo builtin e dipende da Splines.

### Rendering e post-processing

- Pipeline: URP con quality tier **PC**.
- Color space: **Linear**.
- Profilo globale: `PenaltiesGlobalVolumeProfile` con Tonemapping ACES, Bloom, Vignette e Color Adjustments.
- Camera principale con post-processing attivo e antialiasing SMAA High.
- VSync attivo; risoluzione predefinita 1920×1080.

La scena `Stadium` è ora popolata con gli asset M1, la camera di gioco, l'illuminazione dello stadio e il layer gameplay M2; `MainMenu` resta una baseline tecnica.

### Fisica del pallone

Il pallone usa un `Rigidbody` da **0,43 kg** con `SphereCollider` da **0,11 m**, interpolazione e collision detection **Continuous Dynamic**; il timestep fisico è stato portato a **0,01 s** (100 Hz) per ridurre il rischio di tunneling ad alta potenza. La simulazione applica:

- trascinamento aerodinamico quadratico con coefficiente **0,25** e densità dell'aria 1,225 kg/m³;
- effetto Magnus con coefficiente **0,60** e forza massima **6 N**, limitato per evitare traiettorie instabili;
- decadimento dello spin di **0,55 rad/s²** e damping angolare 0,08;
- risposta distinta per materiale: rimbalzo alto su erba, rimbalzo contenuto su pali/traversa e assorbimento quasi completo sulla rete.

La rete ha collider dedicati su fondo, lati e tetto, con attrito alto e bounciness 0,02. Al primo contatto il pallone trattiene il **28%** della velocità e il 55% dello spin; per 0,9 s viene applicata una frenata esponenziale di 9/s, così il pallone si ferma nella rete invece di rimbalzare fuori.

`BallPhysics` espone `Kick(direction, power, spin)`, `ResetToPenaltySpot()` e l'evento `OnBallEvent(BallEventType)` con `GoalLineCrossed`, `HitPost`, `HitCrossbar`, `HitNet`, `HitKeeper` e `OutOfBounds`.

### Mira e qualità del tiro

La mappa `Gameplay` dell'Input System gestisce mouse, tastiera e gamepad. Il reticolo è controllato in spazio schermo, filtrato con smoothing (0,055 s) e proiettato sul piano della linea di porta; la posizione viene poi limitata a uno specchio esteso di 1,2 m in orizzontale e 0,8 m in verticale, così si può mirare fuori dai pali senza perdere il controllo. Il reticolo diventa rosso fuori dallo specchio regolamentare e la HUD evidenzia la zona a 9 celle.

Il tiro si carica tenendo premuto per 1,1 s e parte al rilascio. La velocità va da **16 a 32 m/s**; la zona dolce è **0,55–0,72** della barra, la zona a rischio inizia a **0,85**. L'errore di esecuzione cresce con la distanza dal punto dolce e viene generato con rumore deterministico (seed 2026 + indice del tiro), quindi un reset ripete la stessa sequenza. Il solver compensa gravità e drag, poi aggiunge errore orizzontale/verticale, spin laterale in base alla mira (60 RPM/m), backspin di base e un extra di potenza; lo spin è limitato a 480 RPM.

Il rilevamento del gol usa un trigger ampio dietro la linea, ma non si fida del solo `OnTriggerEnter`: ricostruisce l'intersezione del segmento percorso dal pallone con il piano della porta e accetta il gol solo se l'intero pallone è passato dentro l'apertura regolamentare (7,32 × 2,44 m, con margine di 0,11 m). In caso contrario genera `OutOfBounds`. I pali e la traversa sono su layer dedicati per distinguere i relativi eventi.

### Loop a tiro singolo (M2 Parte B)

`ShotResolver` possiede l'unica macchina a stati del loop:

```text
Setup -> Aiming -> Charging -> Shooting -> Resolution -> Reset -> Aiming
```

Il resolver ascolta `PenaltyKickController.ShotCommitted` e gli eventi di `BallPhysics`, raccoglie i segnali della giocata e produce un `ShotResult` una sola volta. La precedenza degli esiti è **Goal → Saved → Crossbar → Post → OffTarget**; `Saved` include sia la presa sia la respinta, mentre un tiro fuori, fermo o scaduto senza segnali viene classificato `OffTarget`. Il risultato espone anche `KeeperTouched`, `HitPost`, `HitCrossbar`, `TimedOut` e la durata del volo.

La risoluzione avviene quando il pallone supera la linea, esce dal campo, si ferma (velocità ≤ **0,35 m/s** dopo una grazia di **0,9 s**) o quando scade il timeout di sicurezza di **4,0 s**. Il messaggio resta visibile per **1,8 s**; poi `ResetLoop()` riporta pallone, rigorista e portiere allo stato iniziale e il resolver torna in `Aiming`. I contatori `Tiri`, `Gol` e `Parate` vivono nel resolver e vengono notificati con `CountersChanged`. Gli eventi `ShotResolved` alimentano HUD, audio e camera senza che questi sistemi conoscano la logica del gioco.

### Rigorista, Animation Event e IK

Il tiro normale è **deferred**: al rilascio dell'input `PenaltyKickController` calcola i parametri deterministici, emette `ShotCommitted` e passa il tiro a `StrikerController`; il pallone non parte finché non arriva l'Animation Event `OnKickContact`, inserito nel clip `Striker_Kick` a **0,46 s**. Se un clip importato perde l'evento, uno stesso metodo viene invocato come fallback dopo **0,55 s**. `FireAt` resta un percorso immediato separato, usato dai test di fisica e profiling.

Il rigorista usa cinque clip Humanoid create in Blender ed esportate in `Assets/_Project/Art/Animations/M2/Source`: `Idle`, `RunUp`, `Kick`, `Celebrate` e `Disappointed`. La rincorsa dura **0,52 s** a **4,6 m/s** e si ferma a **0,55 m** dietro il pallone lungo la direzione del tiro; il clip `Kick` parte solo a contatto avvenuto. L'IK del piede sinistro porta il plant foot accanto al pallone (offset **−0,30 / 0,055 / −0,10 m**), mentre lo sguardo segue il punto di mira. Il controller ha l'IK pass abilitato e il componente usa `OnAnimatorIK` come percorso stabile; sono supportati anche `TwoBoneIKConstraint` e `MultiAimConstraint` di Animation Rigging. Il peso del plant foot è **1,0**, quello dello sguardo **0,65**. Dopo il risultato il rigorista esegue `Celebrate` sul gol o `Disappointed` sugli altri esiti.

### Portiere IA e salvataggi

Il portiere sceglie tra **sette direzioni**: centro, sinistra e destra per le fasce bassa, media e alta. La decisione è deterministica per seed e sequenza di tiri:

1. con probabilità `earlyGuessChance` il portiere si muove prima di leggere il pallone, campionando la distribuzione angolare del profilo e riducendo il tempo di reazione;
2. altrimenti legge il tiro con `directionReadAccuracy`; se la lettura fallisce, campiona la distribuzione;
3. applica gli errori espliciti di lato (`sideReadError`) e di altezza (`heightReadError`);
4. estrae reazione tra minimo e massimo, errore di timing e errore di reach dal profilo;
5. la portata laterale diminuisce leggermente con l'altezza, mentre `maxDiveLift` controlla il guadagno verticale.

Dopo la decisione il cervello registra la direzione reale del tiro in una memoria ad anello di **6 campioni**; i campioni vecchi vengono espulsi e il peso storico è limitato (`adaptationWeight` massimo **0,8**). L'adattamento riguarda quindi i tiri successivi, mai quello corrente. La memoria può essere azzerata senza ricreare il cervello.

Il movimento fisico è una interpolazione smoothstep dalla posizione di casa al target di tuffo in `diveDuration`, con un piccolo passo in avanti di **0,10 m**. Il prefab `Portiere` usa il layer/tag `Goalkeeper`, un capsule collider per il corpo e sfere da **0,13 m** su mani, **0,10 m** su avambracci e **0,12 m** su gambe e piedi. `BallPhysics` distingue la parte del corpo colpita e la inoltra a `GoalkeeperController`, che in Attacco mantiene la tuning M2 del profilo (soglia presa **13 m/s**, respinta al **38%**, jitter deterministico); in Difesa usa la classificazione fisica di `KeeperSaveResolver` descritta sotto. Il tuffo muove il root, ma le clip restano Humanoid e non usano root motion.

### Modalità Difesa (M3)

`PenaltySessionConfig` decide il ruolo iniziale (Attacco), il toggle runtime e le difficoltà dei due avversari; `PenaltySessionController` è l'unico punto che scambia le fonti: `PlayerShooterInput`↔`ShooterAI` per il rigorista e `GoalkeeperBotInput`↔`PlayerKeeperInput` per il portiere. I controller condivisi `PenaltyKickController` e `GoalkeeperController` non conoscono il ruolo: ricevono un `IShooterInput`/`IKeeperInput`, quindi rincorsa, Animation Event, `Kick()`, collider e resolver restano gli stessi in entrambe le modalità. Anche il resolver e la macchina a stati degli esiti sono unici.

Il portiere umano si muove lateralmente con accelerazione **17 m/s²** e decelerazione **25 m/s²**, fino a **0,22 m** dai pali; il tuffo è un'interpolazione smoothstep di **0,38 s** verso un target derivato dalla porta reale (`bodyRadius + armSpan/2 + 1,55 m` = **2,845 m** di portata laterale, lift massimo **0,70 m**). La direzione viene congelata all'avvio del tuffo e il recupero dura **0,72 s**. La finestra di reazione minima è **0,10 s** dal contatto del pallone: un comando premuto durante la rincorsa viene memorizzato, non eseguito.

Le parate sono fisiche: `BallPhysics` assegna il contatto alla parte del corpo (mano, avambraccio, gamba, piede, torso) e `KeeperSaveResolver` classifica **Catch** (presa pulita), **Parry** (respinta controllata) o **Deflection** (deviazione) in base a velocità, parte, angolo e probabilità. Una respinta o deviazione resta viva: se il pallone finisce in rete l'esito è `GOL`, se esce o viene bloccato è `PARATA`. La presa ferma il pallone e lo aggancia al portiere; il resolver chiude subito la giocata. L'assist opzionale alle mani è disattivato per default e forzato off contro il profilo Difficile.

Il rigorista bot usa lo stesso `ShotCalculator` del giocatore. `ShooterBrain` sceglie una delle 9 celle (3×3) con i pesi del profilo, aggiunge jitter, potenza, spin e un miss forzato (laterale, sopra la traversa o vicino al palo), poi `ShooterAI` attende il delay configurato e chiama lo stesso percorso di tiro. La memoria dei tuffi umani (5 campioni) sposta i pesi verso il lato opposto con un peso limitato (`shooterAdaptationWeight`), quindi l'adattamento è percepibile ma non deterministico.

### Camera, audio e HUD

La regia usa tre camere Cinemachine: la camera di mira (priorità **20**, FOV **42°**), una camera che segue il pallone (priorità **30**, FOV **52°**, offset **1,4 / 1,7 / −6,5 m**) e, in Difesa, una camera dietro e sopra il portiere (x del portiere + **0,75 m**, y **2,95 m**, z linea di porta + **3,1 m**) che guarda verso il dischetto. Il blend è `EaseInOut` da **0,55 s**. La camera di tiro parte al `ShotFired`; il ritorno alla camera di ruolo avviene in `Aiming` o `Reset`, quindi in Difesa si torna dietro il portiere. Un `CinemachineImpulseSource` aggiunge una scossa leggera al tiro (forza `0,08 + 0,20 × potenza`) e un impulso dedicato all'esito: **0,45** sul gol, **0,25** su parata, palo o traversa. `PlaySlowMotion(scale, duration)` è un hook M5 già disponibile ma non chiamato dalla gameplay M3: rallenta il tempo per un intervallo reale e ripristina il timestep fisico.

L'audio usa un mixer `M2_AudioMixer` con gruppi **Master** e **SFX** e un `AudioSource` 2D dedicato. Gli otto WAV sono generati localmente in PCM mono 44,1 kHz, senza download esterni: calcio (0,20 s), parata (0,24 s), gol (1,20 s), palo/traversa (0,48 s), fuori (0,60 s), tuffo (0,34 s), impatto guantone (0,16 s) e rete (0,42 s). Il volume del calcio varia con la potenza; i risultati usano il volume SFX del mixer. Tutti i clip e il mixer sono opzionali: se mancano, il loop resta giocabile in silenzio.

La HUD mostra il reticolo e le zone della porta, la barra di potenza con punto dolce e fascia a rischio, il messaggio dell'esito al centro e i contatori in alto a destra (`Tiri`, `Gol`, `Parate`). In Difesa compaiono il pannello di ruolo, l'anteprima del tuffo con direzione/altezza, la barra di recupero e i suggerimenti dedicati; il reticolo del tiratore viene nascosto. I colori del messaggio distinguono gol, legni e altri esiti. La UI definitiva, i menu e la presentazione da match restano fuori da M3.

---

## Asset e licenze

### Asset di gioco M1

| Asset | Fonte / autore | Licenza | Note |
| --- | --- | --- | --- |
| Pallone, stadio, tribune, tabelloni, tabellone, fari, pubblico e testi | Realizzati internamente (Blender 5.3 + Unity) | Asset originali del progetto | Geometria, UV, texture PBR e materiali URP creati per M1. |
| Porta | Ricostruita dal sorgente `porta_2.blend` fornito dall'utente, rifinita internamente | Sorgente fornito dall'utente; modello derivato originale del progetto | Apertura regolamentare 7,32 × 2,44 m, rete e collider dedicati. |
| Base anatomica di Rigorista e Portiere | BlenderKit — “Male base mesh” | CC0 1.0 (public domain) | Usata solo come base anatomica; kit, rig a 23 ossa `mixamorig:`, LOD e texture sono stati creati internamente. |
| Animazioni `Arm Stretching`, `Run Forward`, `Sprint` | Adobe Mixamo | Licenza Mixamo/Adobe: uso gratuito anche in progetti commerciali; vietata la ridistribuzione come asset standalone | File forniti dall'utente e copiati in `Assets/_Project/Art/Animations/Mixamo`. |

Le licenze CC0 non richiedono attribuzione; il credito è riportato comunque per trasparenza. Eventuali asset futuri saranno registrati in questa sezione con autore, fonte, licenza e data di importazione.

### Software e pacchetti

- **Unity Editor 6000.6.8f1** — soggetto ai termini di licenza Unity.
- **Universal Render Pipeline 17.6.0**, **Cinemachine 6.6.0**, **Input System 1.20.1**, **uGUI 2.6.0** — pacchetti Unity distribuiti con la relativa licenza (Unity Companion License o equivalente).
- **Blender 5.3** — software open source distribuito con licenza GNU GPL; usato esclusivamente come strumento di authoring, non ridistribuito nel gioco.
- **Git / Git LFS** — strumenti di sviluppo, non inclusi nella build.

---

## Verifica e qualità

- Compilazione batch verificata con Unity 6000.6.8f1: nessun errore C# e nessun warning CS nel codice di progetto.
- Validazione M0, M1, M2 e M3 superate: `[M1] Validation passed`, `[M2] Validation passed: gameplay loop, keeper AI, animations, cameras, audio, HUD and tests are ready.`, `[M3] Validation passed: shared kick/keeper controllers, Attack/Defense sources, defense camera, HUD, audio and tests are ready.`
- Build M1 completa eseguita in batch: `[M1] Batch build PASS` (`m1_batch_result.txt` = `PASS`).
- Build M2/M3 eseguita in batch: `[M2] Part A+B batch build PASS`, con config, animazioni, otto SFX, mixer e scena difensiva ricostruiti.
- Test Play Mode: **33/33 superati, 0 falliti, 0 saltati** (fisica, solver, determinismo, cinque esiti, selezione del portiere con seed, tenuta del risultato, reset automatico, wiring della scena, integrazione, Difesa M3 e tre profilazioni).
- Test di integrazione: carica davvero `Stadium`, chiama `PenaltyKickController.FireAt` sul centro della porta e verifica `GoalLineCrossed` senza `OutOfBounds`; un secondo test verifica attori attivi, `ShotResolver`, `CameraDirector`, `GameplayHud` collegata al resolver e label dei contatori.
- Test del loop: `FullPenaltyLoopReturnsToAimingWithinFrameBudget` carica `Stadium`, calcia un rigore reale e attende che il resolver passi da `Shooting` a `Resolution` e torni in `Aiming`, controllando `TotalShots == 1`.
- Test M3: `ShooterBrainSameSeedProducesSameZoneSequence`, `ShooterBrainZoneDistributionFollowsDifficultyWeights`, `ShooterBrainForcedMissAimsOutsideTheFrame`, `KeeperSaveResolverClassifiesCatchParryAndDeflection`, `DiveDirectionStaysLockedUntilRecovery`, `DefenseRoleSwapsSourcesAndResetsTheLoop` e `DefensePenaltyLoopReturnsToAimingWithinFrameBudget`.
- Prefab M1 presenti e aggiornati: `Pallone`, `Porta`, `Stadio`, `Rigorista`, `Portiere`; i due personaggi hanno i controller M2/M3, il portiere ha capsule del corpo e sfere su mani, avambracci, gambe e piedi.
- Pallone: diametro 0,22 m, LOD0–LOD2 con 4320/1728/690 triangoli, Rigidbody da 0,43 kg, collision detection Continuous Dynamic, interpolazione, `BallPhysicsConfig` e Physic Material `M2_Ball`.
- Porta: apertura 7,32 × 2,44 m, frame 9592/3644/1342 triangoli, rete 37632/22608/3468 triangoli, collider separati per pali, traversa e rete; trigger di rilevamento gol con verifica della linea.
- Personaggi: avatar Humanoid validi; clip M2 per rigorista (`Idle`, `RunUp`, `Kick`, `Celebrate`, `Disappointed`) e portiere (`Idle` più sette tuffi), controller `M2_Striker` e `M2_Goalkeeper` con IK pass. L'Animation Event `OnKickContact` è presente sul clip `Striker_Kick`.
- IA del portiere: sette direzioni in Attacco, tre profili ScriptableObject, decisioni deterministiche con seed, errori di lettura/reazione/timing/reach e memoria adattiva limitata a sei tiri.
- Portiere umano: sei direzioni di tuffo, accelerazione/decelerazione laterale, limite ai pali, finestra di reazione dal contatto, direzione bloccata, recupero e riapertura automatica.
- Parate fisiche: classificazione Catch/Parry/Deflection da parte del corpo, velocità, angolo e probabilità; pallone deviato lasciato vivo e risolto come gol o parata dal tracker condiviso.
- Rigorista bot: 9 zone pesate, potenza/spin/jitter/miss per difficoltà, stessa rincorsa e stesso `Kick()` del giocatore, adattamento limitato ai tuffi recenti del portiere umano.
- Audio: otto WAV mono generati localmente e mixer `M2_AudioMixer` con gruppi Master/SFX.
- Stadio: LOD0–LOD2, prato, tribune, pubblico, tabelloni, tabellone e fari; UV dei tabelloni ricostruite per LOD0/LOD1.
- Materiali URP Lit con mappe BaseColor, Normal e Mask incanalata (R = metallic, G = AO, A = smoothness); Physic Material M2 separati per palla, erba, telaio e rete.
- Scena `Stadium` salvata con attori attivi, root `M2 Gameplay`, resolver, sessione Attacco/Difesa, tre camere Cinemachine (mira, tiro, difesa), audio, HUD con esiti, contatori, anteprima del tuffo e recupero, camera di gioco, luci da stadio e volume di post-processing.
- Scena isolata `Test_BallPhysics` con tiri fissi 1–4, log eventi e reset.
- Preview di verifica M1: `%TEMP%\opencode\m1_unity_preview.png`.
- Build Settings: `MainMenu` e `Stadium` abilitate nell'ordine corretto (MainMenu indice 0).
- Nessuna build distributiva prodotta in M3.

### Taratura M2 Parte A (valori attuali)

I valori di fisica, mira e tiro sono modificabili dagli asset in `Assets/_Project/ScriptableObjects/` senza toccare il codice.

| Parametro | Valore attuale | Effetto |
| --- | --- | --- |
| Massa pallone | 0,43 kg | Inerzia e risposta ai contatti |
| Raggio pallone | 0,11 m | Volume di collisione regolamentare |
| Timestep fisico | 0,01 s | Stabilità ad alta velocità, meno tunneling |
| Damping lineare / angolare | 0,02 / 0,08 | Perdita di velocità e rotazione nel tempo |
| Coefficiente di drag | 0,25 | Rallentamento aerodinamico in volo |
| Coefficiente Magnus | 0,60 (max 6 N) | Curva laterale e lift con lo spin |
| Decadimento spin | 0,55 rad/s² | Lo spin si esaurisce gradualmente |
| Velocità tiro | 16–32 m/s | Da tiro debole a tiro potente |
| Durata carica | 1,1 s | Tempo per riempire la barra |
| Punto dolce | 0,55–0,72 | Zona con errore di esecuzione minimo |
| Zona a rischio | ≥ 0,85 | Fascia rossa con errore e lift maggiori |
| Errore massimo orizzontale / verticale | 0,20 / 0,13 m | Deviazione fuori dal punto dolce |
| Errore nel punto dolce | 25% del massimo | Tiri più precisi nella zona verde |
| Lift da sovrapotenza | 0,90 m | Il tiro troppo potente sale |
| Abbassamento da sottopotenza | 0,30 m | Il tiro debole scende |
| Spin laterale | 60 RPM/m | Curva in base allo spostamento dalla porta |
| Backspin | 120 + 180 × potenza RPM | Sostentamento e controllo del volo |
| Spin massimo | 480 RPM | Limite di sicurezza della simulazione |
| Velocità trattenuta dalla rete | 28% | Assorbimento al primo contatto |
| Frenata nella rete | 9/s per 0,9 s | Il pallone si ferma nella rete |
| Apertura porta | 7,32 × 2,44 m | Riferimento regolamentare per mira e gol |
| Margine sul gol | 0,11 m | Il pallone intero deve superare la linea |

### Taratura M2 Parte B (valori attuali)

I profili del portiere sono asset in `Assets/_Project/ScriptableObjects/AI/`; i tempi del loop, il rig, le camere e l'audio sono campi serializzati nei componenti della scena. Le clip e i controller si ricostruiscono con i tool editor di Parte B.

| Profilo | Early guess | Lettura direzione | Reazione (s) | Portata laterale (m) | Durata tuffo (s) | Presa mani / corpo | Adattamento |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Facile | 0,30 | 0,44 | 0,14–0,54 | 2,30 | 0,42 | 0,60 / 0,20 | 0,35 |
| Normale | 0,18 | 0,68 | 0,24–0,38 | 2,75 | 0,38 | 0,72 / 0,22 | 0,30 |
| Difficile | 0,22 | 0,84 | 0,17–0,28 | 3,05 | 0,34 | 0,82 / 0,26 | 0,36 |

I tre profili condividono questi default, modificabili nell'asset:

| Parametro portiere | Valore attuale | Effetto |
| --- | --- | --- |
| Errore di lettura laterale / altezza | 0,12 / 0,14 | Probabilità di invertire lato o spostare la fascia |
| Bonus reazione early guess | 0,10 s | Compensa la scelta fatta alla cieca |
| Errore di reach | 0,16 m | Rumore sul punto di arrivo del tuffo |
| Errore di timing | 0,04 s | Anticipo o ritardo dell'avvio del tuffo |
| Lift massimo del tuffo | 0,55 m | Guadagno verticale sopra la posizione di casa |
| Passo in avanti | 0,10 m | Porta il volume di presa verso la traiettoria |
| Soglia presa pulita | 13 m/s | Sopra la soglia la presa diventa progressivamente più difficile |
| Velocità trattenuta in respinta | 38% | Controlla la forza del rimbalzo |
| Memoria adattiva | 6 tiri | Numero di campioni conservati nel ring buffer |
| Seed decisioni | 2026 | Riproducibilità di scelte, reazioni ed errori |
| Pesi direzione | 0,15 / 0,12 / 0,13 / 0,10 / 0,12 / 0,13 / 0,10 | Centro, sinistra bassa/media/alta, destra bassa/media/alta |

| Parametro loop / presentazione | Valore attuale | Effetto |
| --- | --- | --- |
| Durata carica | 1,1 s | Riempimento della barra di potenza |
| Rincorsa | 0,52 s a 4,6 m/s | Avvicinamento al pallone |
| Distanza di calcio | 0,55 m | Punto di partenza del clip `Kick` |
| Animation Event contatto | 0,46 s | Lancio del pallone sincronizzato al clip |
| Fallback contatto | 0,55 s | Sicurezza se l'evento viene perso |
| Peso IK plant foot / sguardo | 1,0 / 0,65 | Correzioni procedurali del rigorista |
| Tenuta risultato | 1,8 s | Tempo del messaggio prima del reset |
| Timeout tiro | 4,0 s | Evita uno stato `Shooting` bloccato |
| Velocità di assestamento | 0,35 m/s per 0,9 s | Risolve un pallone fermo senza eventi |
| Blend camera / FOV mira / FOV tiro | 0,55 s / 42° / 52° | Transizione cinematografica |
| Priorità camera mira / tiro | 20 / 30 | Selezione della camera attiva |
| Shake tiro / gol / legno o parata | 0,08 + 0,20 × potenza / 0,45 / 0,25 | Feedback camera |
| Volume SFX / master | 0,85 / 1,0 | Bilanciamento del mixer |
| Clip SFX calcio / parata / gol / legno / fuori | 0,20 / 0,24 / 1,20 / 0,48 / 0,60 s | Durata dei WAV generati |

### Taratura M3 Modalità Difesa (valori attuali)

`KeeperConfig` e `PenaltySessionConfig` sono asset in `Assets/_Project/ScriptableObjects/Gameplay/`; i pesi del rigorista bot sono nei tre profili `Difficulty_Easy/Normal/Hard`. La sessione parte in Attacco, con difficoltà Normale per entrambi gli avversari, e permette il toggle con `Tab`.

| Parametro `KeeperConfig` | Valore attuale | Effetto |
| --- | --- | --- |
| Altezza / apertura braccia / raggio corpo | 1,90 / 1,95 / 0,32 m | Base per reach e lift derivati dalla porta |
| Velocità laterale | 4,2 m/s | Massima velocità di side-step |
| Accelerazione / decelerazione | 17 / 25 m/s² | Partenza reattiva e stop controllato |
| Margine dai pali | 0,22 m | Il corpo non attraversa i pali |
| Inclinazione / bob / cadenza | 6° / 0,025 m / 3,2 passi/s | Side-step procedurale leggibile |
| Reazione minima dal contatto | 0,10 s | Impedisce tuffi istantanei |
| Durata tuffo | 0,38 s | Tempo di copertura della porta |
| Recupero | 0,72 s | Cooldown dopo il tuffo |
| Portata laterale | 2,845 m (0,32 + 1,95/2 + 1,55) | Spostamento del root; i guantoni estendono la copertura verso il palo |
| Lift massimo | 0,70 m (2,44 − 1,90 + 0,16) | Copre la fascia alta |
| Passo in avanti / overshoot | 0,10 / 0,18 m | Porta i guantoni verso la traiettoria |
| Soglia contatto | 0,2 m/s | Ignora tocchi fermi |
| Soglia presa / respinta | 14 / 22 m/s | Velocità che separano presa e respinta |
| Presa mani / corpo | 0,88 / 0,18 | Probabilità di presa pulita |
| Retention respinta / deviazione | 0,42 / 0,58 | Energia restituita al pallone |
| Angolo deviazione | 32° | Deviazione laterale controllata |
| Assist mani | off (scala 1,25) | Aiuto opzionale, mai a Difficile |

| Profilo bot | Zone basse S/C/D | Zone medie S/C/D | Zone alte S/C/D | Miss | Potenza | Spin lat. / back | Delay (s) | Jitter | Adattamento | Memoria |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Facile | 0,07 / 0,08 / 0,07 | 0,11 / 0,18 / 0,11 | 0,06 / 0,10 / 0,06 | 0,18 | 0,42–0,66 | 0,16 / 0,12 | 1,35–1,95 | 0,09 | 0,12 | 5 |
| Normale | 0,08 / 0,05 / 0,08 | 0,06 / 0,10 / 0,06 | 0,09 / 0,06 / 0,09 | 0,08 | 0,52–0,82 | 0,35 / 0,25 | 0,90–1,70 | 0,06 | 0,25 | 5 |
| Difficile | 0,14 / 0,04 / 0,14 | 0,06 / 0,04 / 0,06 | 0,16 / 0,06 / 0,16 | 0,035 | 0,66–0,93 | 0,58 / 0,38 | 0,72–1,35 | 0,045 | 0,38 | 5 |

I pesi delle zone sono relativi e vengono normalizzati dal brain; S/C/D = sinistra/centro/destra. L'adattamento sposta i pesi verso il lato opposto ai tuffi recenti del portiere umano, con moltiplicatore limitato tra **0,35×** e **2,5×**: il bot resta imprevedibile e non sfrutta in modo deterministico l'abitudine del giocatore.

### Profilazione M3 (loop difensivo)

Misurazione eseguita nella suite Play Mode completa, con lo stesso test `DefensePenaltyLoopReturnsToAimingWithinFrameBudget`: carica `Stadium`, passa in Difesa, attende il tiro del bot e campiona ogni frame fino al ritorno automatico in `Aiming`.

| Metrica | Difesa (loop completo) |
| --- | --- |
| Frame misurati | 7.715 |
| Durata finestra | 4,22 s |
| Frame time medio | **0,547 ms** (≈ 1.828 FPS nel runner batch) |
| Frame time massimo | 3,972 ms |
| Frame oltre 16,7 ms | **0** |
| Profiler `PlayerLoop` medio | 0,411 ms |
| Profiler `PlayerLoop` massimo | 3,963 ms |
| Esito del tiro di prova | `GOL` (portiere fermo), 1 tiro contato, reset in `Aiming` |

Nella stessa esecuzione il loop d'attacco ha misurato **3.176 frame**, **0,315 ms** medi, **1,254 ms** massimi e **0** frame oltre 16,7 ms. Come per M2, il batch mode non usa VSync né una GPU reale: questi numeri certificano il budget CPU di script, animazione, fisica e presentazione, non il frame rate GPU a 1080p.

### Profilazione M2 Parte B (loop completo)

Misurazione eseguita in batch mode con Unity Test Framework nella suite completa, dopo 0,5 s di warmup. Il test di loop carica `Stadium`, calcia un rigore a **26,9 m/s** e campiona ogni frame fino al ritorno automatico in `Aiming`; il test del pallone isola la fisica con un tiro sintetico.

| Metrica | Loop completo `Stadium` | Pallone isolato |
| --- | --- | --- |
| Frame misurati | 6.258 | 2.379 |
| Durata finestra | 4,33 s | 1,0 s |
| Frame time medio | **0,691 ms** (≈ 1.448 FPS nel runner batch) | **0,421 ms** (≈ 2.376 FPS) |
| Frame time massimo | 3,485 ms | 1,444 ms |
| Frame oltre 16,7 ms | **0** | **0** |
| Profiler `PlayerLoop` medio | 0,503 ms | 0,265 ms |
| Profiler `PlayerLoop` massimo | 2,679 ms | 1,087 ms |
| Esito del tiro di prova | `FUORI`, 1 tiro contato, reset in `Aiming` | n/a |

Il batch mode non usa VSync né una GPU reale: i numeri certificano il budget CPU lato script, animazione, fisica e presentazione, non il frame rate GPU a 1080p. Le misure possono variare con cache e import dell'editor; un'esecuzione isolata a freddo ha mostrato un singolo hitch di startup, mentre il run documentato non ha frame oltre 16,7 ms. La verifica 1080p/60 FPS su GPU resta un obiettivo delle milestone di polish. Il marker `Physics.Processing` non è disponibile nel runner batch; `PlayerLoop` è stato registrato con `ProfilerRecorder`.

### Limitazioni note

- Gli asset M1 sono blockout: la qualità artistica e le silhouette dei personaggi sono da rifinire; restano piccoli artefatti su ascelle e fianchi.
- LOD2 dello stadio ha 7 slot materiale e non include prato e tabelloni: alle distanze in cui viene usato il prato appare più scuro.
- I tabelloni pubblicitari visti da lontano si fondono in blocchi pastello per effetto dei mipmap; da vicino il testo è leggibile.
- Le animazioni M3 e i SFX sono contenuti placeholder creati internamente: timing, peso e missaggio sono da rifinire in polish. Il tuffo del portiere muove il root in modo procedurale e non usa root motion o ragdoll; il side-step è inclinazione/bob procedurale, non una clip dedicata.
- Le sfere su mani, avambracci, gambe e piedi approssimano i volumi di parata; non c'è ancora una soluzione di contatto basata su mesh.
- La HUD è funzionale ma provvisoria: reticolo, zone, barra, esito, contatori, anteprima del tuffo e recupero. La UI definitiva, il menu difficoltà e lo scoreboard arrivano in M4.
- Il loop gestisce un solo rigore alla volta: mancano match a cinque tiri, sudden death, selezione difficoltà, replay e telecronaca.
- La mira usa un piano fisso sulla linea di porta; il cambio camera avviene al tiro, non durante la rincorsa. In Difesa la camera resta dietro il portiere e non segue i suoi spostamenti laterali. Non ci sono ancora varianti di regia o zoom.
- L'audio è composto da SFX sintetici locali; mancano pubblico, ambiente e musica.
- L'errore del tiro è deterministico: dopo un reset la stessa sequenza di tiri produce gli stessi scostamenti, utile per test e taratura. Anche il rigorista bot è riproducibile a parità di seed e di sequenza di tuffi osservati.
- La classificazione Catch/Parry/Deflection è coperta da test unitari e il loop difensivo è coperto end-to-end, ma non esiste ancora un test Play Mode che forzi fisicamente ogni tipo di contatto sul prefab completo.
- Il portiere umano ha sei direzioni di tuffo; il portiere bot in Attacco conserva le sette direzioni M2 (inclusa la fascia media). L'assist mani è disponibile solo come hook e resta disattivato.
- Il cambio ruolo con `Tab` annulla il tiro in corso: non c'è ancora una transizione di menu o una pausa dedicata.
- L'adattamento del rigorista bot considera solo i 5 tuffi umani più recenti; non apprende oltre la singola sessione e non viene salvato.
- L'hook slow-motion di `CameraDirector` è disponibile ma non richiamato dalla gameplay M3: è riservato alla presentazione M5.
- Gli screenshot di presa/respinta/gol non sono catturati automaticamente: la suite gira in batch mode headless. Le immagini si ottengono giocando la scena `Stadium` con i controlli documentati.
- I dati di performance sono raccolti in batch mode senza VSync/GPU: non sostituiscono una misurazione 1080p/60 FPS su hardware reale.
- `Test_BallPhysics` è una scena di debug con IMGUI e allocazioni; non fa parte del flusso di gioco finale.
- La scena `MainMenu` non contiene ancora pulsanti o navigazione.
- Il target 1080p/60 FPS è un obiettivo di progetto; M3 misura il budget CPU, non il frame rate GPU finale.
- Unity 6000.6.8f1 è una release Supported, non LTS.
- Il percorso del workspace contiene il refuso `penalties_simualtor`; è mantenuto per non invalidare il progetto esistente.

---

## Prossimi passi

1. **M1** — asset blockout: completata (stadio, porta, pallone, rigorista e portiere).
2. **M2** — input, mira, fisica, IA del portiere e loop a tiro singolo: **Parte A+B completata**.
3. **M3** — Modalità Difesa con portiere umano, parate fisiche, rigorista bot e camera dedicata: **completata**.
4. **M4** — regole del match (serie di cinque rigori, alternanza, sudden death, punteggio), UI finale, menu, scoreboard e selezione difficoltà.
5. **M5** — polish artistico, slow-motion, missaggio audio, ottimizzazione 1080p/60 FPS e build distributiva.

M3 è completata nel perimetro del rigore singolo: i controller condivisi, le fonti di controllo intercambiabili e il resolver unico sono le fondamenta riutilizzabili per il match di M4.

---

## Log attività

Task: Setup iniziale del progetto (M0) completata 11:15 - 04/12/2026
Task: Correzione UV tabelloni M1 completata 20:21 - 05/12/2026
Task: Illuminazione e verifica visiva M1 completata 20:39 - 05/12/2026
Task: Integrazione asset M1 (Pallone, Porta, Rigorista, Portiere, Stadio) completata 20:53 - 05/12/2026
Task: Verifica finale M1 completata 20:54 - 05/12/2026
Task: M2-A1 Fisica del pallone completata 20:55 - 06/12/2026.
Task: M2-A2 Sistema di mira completata 20:56 - 06/12/2026.
Task: M2-A3 Potenza e qualità del tiro completata 20:56 - 06/12/2026.
Task: M2-A4 Test, validazione e documentazione completata 21:00 - 06/12/2026.
Task: M2-B1 Rigorista, Animation Event e IK completata 12:05 - 07/12/2026.
Task: M2-B2 Portiere IA, difficoltà e salvataggi completata 12:08 - 07/12/2026.
Task: M2-B3 Loop a tiro singolo, cinque esiti e reset completata 12:10 - 07/12/2026.
Task: M2-B4 Camera cinematografica, audio e contatori HUD completata 12:12 - 07/12/2026.
Task: M2-B5 Test, profilazione, validazione e documentazione completata 12:22 - 07/12/2026.
Task: M3-1 Controller condivisi e fonti di controllo intercambiabili completata 13:05 - 07/12/2026.
Task: M3-2 Input, movimento laterale e tuffi del portiere completata 13:20 - 07/12/2026.
Task: M3-3 Parate fisiche catch/parry/deflection completata 13:34 - 07/12/2026.
Task: M3-4 Rigorista bot per difficoltà e adattamento completata 13:46 - 07/12/2026.
Task: M3-5 Camera difesa, HUD, audio e hook slow-mo completata 13:58 - 07/12/2026.
Task: M3-6 Test, profilazione, validazione e documentazione completata 14:10 - 07/12/2026.

## M4-UI — Interfaccia completa (branch feature/m4-ui)

### Scelte tecniche documentate
- **uGUI (Canvas + Text legacy)** invece di TMP/UI Toolkit: coerente con l'HUD esistente di M2 e senza dipendenze esterne non autorizzate.
- **Scelta grafiche**: esistono solo 2 quality level nel progetto; la mappatura è Low→tier 0 + ombre disattivate, Medium→tier 1 + ombre hard 25 m, High→tier 1 + ombre complete 45 m, Ultra→tier 1 + ombre complete 70 m. `QualitySettings.anisotropicTexturing` non esiste in Unity 6: il filtraggio anisotropico è impostato per quality level.
- **Inversione asse Y**: minima modifica ad `AimController` (unica eccezione fuori da Scripts/UI, non tra i file vietati) tramite `GameSettings.InvertYAxis`.
- **Remap controlli (base)**: tasto di pausa rimappabile (persistito come KeyCode), sensibilità mira e invert Y nelle impostazioni. Il rebind completo di tutti i tasti è fuori scope per M4.
- **PauseService** è l'unico proprietario di `Time.timeScale`: il pannello di pausa e ogni altra UI passano esclusivamente da lì (evento `GameEvents.OnPauseChanged`).
- **Input**: il progetto usa solo Input System (`activeInputHandler=1`); PauseService usa `Keyboard.current`/`Gamepad.current` con guardie null.
- **Nessuna allocazione nelle Update** delle UI: path del tasto di pausa e stringhe di formattazione cache-ate; `ScoreboardUI` riusa gli oggetti marker.
- **Responsive**: Canvas `Scale With Screen Size` 1920×1080, `matchWidthOrHeight 0.5`, safe area 24 px — copre 16:9, 16:10 e 21:9.
- **Stile visivo AAA**: palette scura con accenti verde/ambra, pannelli traslucidi, font grande ad alto contrasto, animazioni hover/click sui bottoni ( UIButtonFx), messaggi centrali GOL!/PARATA!/PALO!/TRAVERSA!/FUORI! con banner turno.

### Come testare
1. Aprire la scena `Assets/_Project/Scenes/MainMenu.unity` e premere Play: camera 3D animata sullo stadio notturno, menu Start/Settings/Quit navigabile con mouse, tastiera e gamepad.
2. Avviare la scena `Assets/_Project/Scenes/Test_UI.unity`: demo completa dell'interfaccia con `UIEventSimulator` (partita finta, risultati, sudden death, pausa, fine match).
3. Impostazioni: reachable da MainMenu e dal menu di pausa (Esc); sliders audio collegati al mixer (MasterVol/MusicVol/SfxVol/CrowdVol), grafiche, controlli, gameplay, lingua IT/EN; "Ripristina predefiniti" e salvataggio JSON automatico.
4. Test automatici: Test Runner → PlayMode → assemblea `PenaltiesSimulator.Tests.PlayMode` (46 test, tutti verdi: settings round-trip, MatchConfig, sequenze scoreboard incluso sudden death, navigazione gamepad, statistiche carriera).

### File M4-UI
- `Scripts/Core/Contract/`: MatchContract.cs, GameEvents.cs, MatchConfigProvider.cs (contratto condiviso — non modificare).
- `Scripts/Core/Settings/`: UserSettingsData.cs, SettingsRepository.cs.
- `Scripts/UI/`: SettingsManager, SettingsPanelUI, LocalizationTable, UILang, PauseService, UIButtonFx, UIAudioSource, UiStyle, MainMenuUI, ModeSelectUI, ScoreboardUI, PauseMenuUI, EndScreenUI, UIEventSimulator, MainMenuCameraRig.
- `Editor/`: M4UIBuilder (SFX UI, mixer, tabella localizzazione, prefab HUD_Match), M4UiWidgets, M4UISceneBuilder (scene MainMenu + Test_UI).
- `Scenes/`: MainMenu.unity, Test_UI.unity. `Art/UI/`: UITextTable.asset. `Audio/SFX/`: M4_UI_Hover/Click/Back.wav. `Audio/Mixers/M2_AudioMixer.mixer`: gruppi Music/Crowd + parametri esposti.
- `Tests/PlayMode/M4UITests.cs`.
- Modifiche condivise minime: `GameSettings.cs` (InvertYAxis/SetAimValues), `AimController.cs` (invert Y), asmdef UI ed Editor (riferimenti InputSystem).
- **Gameplay non toccato**: ShotResolver, GoalkeeperController, PenaltyKickController, BallPhysics e la logica della scena Stadium sono invariati; lo Stadium non riceve modifiche (l'HUD_Match prefab verrà integrato da M4-FLOW).

Task: UI.1 Scena MainMenu con camera animata e menu completata 17:30 - 07/12/2026.
Task: UI.2 Selezione modalità e caricamento asincrono completata 17:30 - 07/12/2026.
Task: UI.3 SettingsManager completo con salvataggio e lingua completata 17:30 - 07/12/2026.
Task: UI.4 Scoreboard HUD_Match pilotata solo da GameEvents completata 17:30 - 07/12/2026.
Task: UI.5 Pausa e schermata finale con statistiche carriera completata 17:30 - 07/12/2026.
Task: UI.6 Test PlayMode, verifica responsive e documentazione completata 17:30 - 07/12/2026.
Task: F.1 MatchController e macchina a stati del flusso partita completata 19:32 - 07/12/2026.
Task: F.2 Regole del calcio di rigore (turni, prematura conclusione, sudden death, statriche) completata 19:39 - 07/12/2026.
Task: F.3 Transizioni ruolo/camera, banner di turno saltabile, replay opzionale e casi limite (timeout, palla bloccata, nessuna input) completata 20:10 - 07/12/2026.
Task: F.4 Integrazione menu/pausa/fine partita (wiring UI Stadium, fix singleton DDOL tra transizioni di scena) completata 21:30 - 07/12/2026.
Task: F.5 Test e harness di simulazione headless per il bilanciamento, profilazione 60 FPS completata 21:57 - 07/12/2026.
Task: F.6 Documentazione (diagramma macchina a stati, contratto, MatchFormat/regole/bilanciamento, problemi noti M5) completata 21:57 - 07/12/2026.
Task: Stadium 1 Limite del campo e disengage Cinemachine completata 12:36 - 08/12/2026.
Task: Stadium 2 Superfici statiche fisiche e builder idempotente completata 12:50 - 08/12/2026.
Task: Stadium 3 Crowd procedurale GPU-instanced completata 13:30 - 08/12/2026.

## Stadium upgrade (main)

- **Collisioni**: 8 superfici statiche (4 strisce di terreno e 4 tribune inclinate) con fisica `M1_StadiumSurface`; il collider del campo M2 resta invariato. La palla prosegue oltre le linee e rimbalza su terreno, pista e tribune senza recinto invisibile.
- **Camera**: evento locale `BallExitedPitch`; al primo attraversamento la shot camera si sgancia una sola volta e si riarma al reset, mentre la fisica della palla continua.
- **Pubblico**: 1.536 istanze procedurali in 4 batch GPU-instanced (seed 20261208), silhouette 3D, palette varia e movimento leggero. Renderer crowd importati disattivati, nessun GameObject per spettatore. Lo shader è self-lit: il pubblico non dipende da bake/probe.
- **Luce**: 4 floodlight senza ombre ai quattro angoli, key direzionale calda con ombre soft, fill blu, ambient Trilight, fog e Volume calibrati. La scena non usa bake né LightProbeGroup.
- **Prestazioni reali**: build Windows standalone, 1920×1080 ExclusiveFullScreen, VSync off, AMD Radeon iGPU / Ryzen 7 170: **66,8 FPS medi** (14,97 ms; GPU 13,54 ms; CPU 14,98 ms; p95 18,21 ms) con UI di gioco attiva. Profilo `PC`: render scale 0,6, ombre 30 m / 2 cascate / 1024, depth+opaque texture disattivate, Bloom invariato.
- **Verifica**: EditMode 8/8, PlayMode 77/77, builder `Build PASS`. Preview alla risoluzione nativa (render scale 1 solo per la cattura): `docs/stadium-upgrade/night-game.png` e `docs/stadium-upgrade/night-side.png`.

Task: Stadium 4 Illuminazione notturna e profilo prestazioni PC completata 14:42 - 08/12/2026.
Task: Stadium 5 Validazione end-to-end, regressione e documentazione completata 14:47 - 08/12/2026.

## M5 — Polish AAA

### Report di partenza (audit 08/12/2026 15:00)

Audit automatico eseguito con `Penalties Simulator/M5/Audit Project` (batch `M5AuditTool.RunFromBatch`). Report completo: `docs/m5-audit/audit.txt`. Le catture sono a 1920×1080 native (render scale 1 solo per la preview), scena `Stadium`, camera di gioco e viste laterali.

![Stato di partenza - camera di gioco](docs/m5-audit/before-aim.png)

![Stato di partenza - vista laterale](docs/m5-audit/before-side.png)

![Stato di partenza - menu](docs/m5-audit/before-mainmenu.png)

**Misure rilevate**

| Voce | Valore di partenza | Problema |
| --- | --- | --- |
| Quality level | Solo `Mobile` e `PC` | I preset Low/Medium/High/Ultra nell'interfaccia mappano due soli tier: preset non reali |
| URP render scale | 0,60 | Immagine morbida e net in aliasing; MSAA 1, upscaling Auto |
| Ombre | 30 m / 2 cascate / 1024 px | Ombre corte e poco definite, personaggi poco leggibili |
| Post-processing | Tonemapping, Bloom, Vignette, ColorAdjustments | Nessun contrasto cromatico, grading, grana o profondità |
| Riflessi | 0 Reflection Probe | Metalli e pallone senza ambiente riflesso |
| Pubblico | 1.536 istanze, 12 righe × 32 posti per lato | Pubblico rado, silhouette grandi, gradinate vuote |
| Materiali | 42 materiali, 45 texture, PBR base | Campo piatto e a bande, tabelloni pastello, cemento piatto |
| Luci scena | 4 floodlight spot senza ombre + key/fill | Luce piatta, nessuna volumetria, stadio nero sopra le tribune |
| Atmosfera | Nessun VFX, fog 0,0014 | Nessun flash, coriandolo, pulviscolo o movimento d'ambiente |
| Audio | Master/SFX one-shot | Nessuno strato ambiente, ducking o audio 3D |
| Replay/cinematiche | Beat placeholder di 2,5 s | Nessuna camera replay, nessuna introduzione, non disattivabile |
| Skybox menu | Nessuna | Menu su sfondo nero piatto |

**Direzione artistica M5**

- **Notte da stadio vero**: cielo procedurale con stelle, luna, glow urbano e via lattea; foschia coerente; coni volumetrici dei fari; tettoia con fascia LED; riflessi su metallo, pallone e traversa.
- **Campo leggibile**: trama erba con taglio a strisce sottili, usura reale, linee regolamentari complete, rugosità e normali coerenti; rete con alpha-to-coverage e anti-aliasing; tabelloni sponsor scuri ed emissivi.
- **Pubblico vivo**: densità 8.000+ spettatori seduti in file, pelle/abiti/ sciarpe varie, movimento a onda, flash fotografici, striscioni e coriandolo.
- **Presentazione**: grading cinematografico per fase (gioco, gol, parata, replay), intro e replay registrati e saltabili, HUD accessibile, audio dinamico con ducking e SFX 3D.
- **Prestazioni prima di tutto**: preset reali Low/Medium/High/Ultra che agiscono su render scale, ombre, MSAA e densità VFX; target 60 FPS a 1080p High su PC di fascia media.

**Vincoli rispettati**: nessun asset esterno importato; tutto ciò che segue è generato proceduralmente in Unity (texture, skybox, shader, audio, VFX, mesh di dettaglio). La cartella `asset_vari/` resta non autorizzata e non viene usata.

Task: M5-0 Audit iniziale, report di partenza e direzione artistica completata 15:08 - 08/12/2026.

### Implementazione M5 (09–10/12/2026)

**Cosa è stato aggiunto**
- **Preset reali e impostazioni**: quattro tier Low/Medium/High/Ultra applicati da `SettingsManager` (render scale 0,5 / 0,6 / 0,7 / 0,85, MSAA, ombre per distanza/cascate/risoluzione, depth texture, densità VFX) più VSync, target frame rate, risoluzione, cinematiche on/off, `reducedMotion`, alto contrasto, lingua IT/EN e rebind del tasto pausa. Persistenza JSON, clamp dei valori e ripristino predefiniti.
- **Post-processing cinematografico**: Global Volume (Tonemapping, Bloom, Vignette, ColorAdjustments, WhiteBalance, SplitToning, LiftGammaGain, ChromaticAberration, FilmGrain) e `M5 Reaction Volume` pilotato per fase (gol, parata, replay) con Depth of Field, lens distortion e vignettatura.
- **Atmosfera e stadio**: skybox notturno procedurale (stelle, luna, glow urbano), fog, 4 floodlight + key/fill, coni volumetrici (`M5 Light Shaft`), tettoia con fascia LED emissiva e tabelloni sponsor; reflection probe realtime 128 px su tutto lo stadio.
- **Pubblico**: renderer GPU-instanced con almeno 4.000 spettatori (soglia minima del validatore M5), shader self-lit con variazione di pelle/abiti, movimento a onda ed eccitazione per fase; nessun GameObject per spettatore.
- **Cinematiche e replay**: fly-through di introduzione, camera replay dedicata, skip immediato, sospensione del resolver senza toccare `Time.timeScale` (`PauseService` resta l'unico owner) e rispetto di `cinematicsEnabled`/`reducedMotion`.
- **Audio**: letti ambiente e tensione (`CrowdBed`, `CrowdTension`), SFX 3D, ducking su Music/Crowd/SFX, volumi esposti al mixer e slider collegati.
- **UI M5**: scoreboard sovrapposto al quad esterno, insegna arena sopra il tabellone nord, hover/click animati e palette coerente con M4. `LoadingRoot` è ora nascosto finché non parte il caricamento della partita.
- **Arte procedurale**: texture erba/sponsor, materiali, LED, cielo e clip audio generati in Unity; nessun asset esterno.

**Prestazioni misurate** (build Windows, 1920×1080 ExclusiveFullScreen, VSync off, AMD Radeon iGPU + Ryzen 7 170, 4 s warmup + 8 s misura, framing identico):

| Preset | Render scale | FPS medi | Frame medio | p95 | p99 | Frame > 16,7 ms |
| --- | --- | --- | --- | --- | --- | --- |
| Low | 0,50 | 180,7 | 5,53 ms | 6,17 ms | 7,08 ms | 0 |
| Medium | 0,60 | 154,9 | 6,46 ms | 6,95 ms | 7,41 ms | 0 |
| High | 0,70 | 108,1 | 9,25 ms | 9,54 ms | 12,94 ms | 0 |
| Ultra | 0,85 | 75,7 | 13,21 ms | 13,63 ms | 14,32 ms | 3 |

Dettaglio GPU/CPU e vista in `docs/m5-audit/performance-probe.txt`; catture per preset in `probe-low.png`, `probe-medium.png`, `probe-high.png`, `probe-ultra.png`. Nota: l'header del probe riporta `vsync=1` perché riflette il ripristino delle impostazioni utente al termine della misura; tutte le misure sono state eseguite con VSync disattivato (campo `note=` nel file). High è il preset di riferimento e resta sopra i 60 FPS anche sull'iGPU condivisa; Ultra è pensato per GPU dedicate.

**Confronto prima/dopo** (stessa camera, 1920×1080 native per le catture)

![Dopo - camera di gioco](docs/m5-audit/after-aim.png)

![Dopo - vista laterale](docs/m5-audit/after-side.png)

![Dopo - pubblico](docs/m5-audit/after-crowd.png)

![Dopo - gol](docs/m5-audit/after-goal.png)

![Menu nella build Windows](docs/m5-audit/after-build-mainmenu.png)

**Asset e licenze**
- Nessun asset esterno importato: skybox, texture, materiali, VFX, shader e clip audio sono generati proceduralmente in Unity (`M5ArtBuilder`, `M5AudioBuilder`, `M5TextureLab`).
- `asset_vari/` non è stata usata né importata.
- Nessuna nuova dipendenza di terze parti: restano i package Unity già usati dalle milestone precedenti (URP, Input System, Cinemachine, Animation Rigging, Test Framework).

**Verifiche finali (10/12/2026)**
- Validatori batch: M0 `Validation passed`, M1 `Validation passed`, M3 `Validation passed` (exit code 0).
- Test automatici: EditMode 8/8, PlayMode 77/77, 0 falliti (`docs/m5-audit/editmode-results.xml`, `docs/m5-audit/playmode-results.xml`).
- Build Windows x64: `Builds/M5/PenaltiesSimulator.exe`, 0 errori, 0 warning, 177.503.194 byte (`Builds/M5/build-report.txt`).
- Smoke test del player: menu avviato e renderizzato, nessun crash, nessuna cartella di crash prodotta; cattura `docs/m5-audit/after-build-mainmenu.png`.

**Crash all'avvio risolto**
`UIAudioSource` era dichiarata dentro `UIButtonFx.cs`: Unity non può creare un `MonoScript` per una classe che non corrisponde al nome del file e salvava nelle scene uno stub inline (`!u!115`). Nel player quel riferimento non era risolvibile e il lettore del file serializzato terminava con `level0 is corrupted`, `[Position out of bounds!]`, `Crash!!!` (exit `-2147483645`). Fix: classe spostata in `Scripts/UI/UIAudioSource.cs` con GUID proprio, riferimenti aggiornati in `MainMenu`, `Stadium` e `Test_UI`, stub inline rimossi. Verificato con build isolate prima/dopo e con il player completo.

**Come testare**
1. Editor: aprire `Assets/_Project/Scenes/MainMenu.unity` e premere Play → menu, INIZIA → selezione modalità → partita; Esc per la pausa; Impostazioni per preset, audio, controlli e accessibilità.
2. Build: eseguire `Builds/M5/PenaltiesSimulator.exe` (Windows x64). Il menu parte in finestra 1536×864; INIZIA avvia il flusso completo.
3. Prestazioni: Impostazioni → Qualità (Low/Medium/High/Ultra); con VSync off a 1080p il preset High è il riferimento 60 FPS.
4. Test: Test Runner → EditMode/PlayMode, oppure in batch con i comandi in "Comandi utili".
5. Rigenerazione contenuti M5: menu `Penalties Simulator/M5/…` oppure i metodi batch `M5StadiumSceneBuilder`, `M5ArtBuilder`, `M5AudioBuilder`, `M5BuildTool`.

**Problemi noti**
- URP segnala a runtime `CameraMotionBlur` e `PaniniProjection` non supportati o rimossi dalla build: i pass non vengono eseguiti e non causano crash; il Motion Blur non è quindi attivo nel player.
- Ultra a 1080p su iGPU condivisa produce 3 frame oltre 16,7 ms negli 8 s di misura: per il target 60 FPS usare High o una GPU dedicata.
- Il probe prestazioni forza la vista e disabilita l'intro per confrontare i preset: i numeri non includono il fly-through.
- `cinematicsEnabled`/`reducedMotion` riducono o saltano intro e replay; la partita e le regole restano identiche.
- Il rebind è limitato al tasto pausa (come in M4).

**Proposte per la prossima milestone (M6)**
- Modalità carriera con salvataggi multipli, progressione e trofei.
- Rebind completo di tastiera/gamepad con profili di controllo.
- Localizzazione estesa (testi, sottotitoli, commento) e audio multilingua.
- Preset dinamici con auto-tuning sul frame time e supporto FSR/DLSS.
- Replay esportabile, photo mode e achievements persistenti.
- Integrazione online leggera (leaderboard, statistiche condivise).

---

## M6.1 - Release V1.0.1 (11/12/2026)

Aggiornamento di interfaccia e impostazioni, senza modifiche a fisica, AI, bilanciamento o rendering.

### Modifiche

- Impostazioni a categorie (Grafica, Audio, Partita, Controlli, Accessibilità, Sistema) con rail laterale, pagina unica e footer compatto.
- Hint localizzati per schermo intero, VSync, difficoltà, lingua e salvataggio automatico.
- Menu principale e schermata modalità più compatti; palette blu notte/ciano del mockup approvato.
- Cambio lingua IT/EN che aggiorna le schermate già aperte (impostazioni, pausa, selezione modalità, fine partita) senza perdere le altre preferenze né la difficoltà scelta.
- Correzioni geometriche del pannello impostazioni: footer/reset non sovrapposti, chiusura dentro il pannello, hint ridimensionati.

### Verifiche

- PlayMode: **79/79 passati**.
- EditMode: **12/12 passati**.
- Scene rigenerate con `M4UISceneBuilder.RunFromMenu` e `M4FlowSceneBuilder.RunFromBatch` (entrambi PASS).
- Build Windows x64 Mono, stripping Minimal, D3D11, LZ4HC; report e SHA-256 in `Builds/Release/PenaltiesSimulator_v1.0.1/build-report.txt`.

## M6 - Release V1.0.0 (10/12/2026)

### Checkpoint di sicurezza e ambito

Prima di qualsiasi modifica è stato creato il checkpoint Git:

- commit `477a329f` - `chore: checkpoint M5 final state before M6 (audit, polish, build tools)`
- branch `pre-m6` e tag `pre-m6` sullo stesso commit
- lavoro M6 sul branch `feature/m6-release`, creato da `main`

M6 non introduce feature di gioco: corregge, ottimizza, misura e documenta. Le idee nuove restano in "Idee future" senza implementazione.

### Audit iniziale (baseline misurata prima delle modifiche M6)

Misure a **1920x1080, VSync off**, preset applicati con lo stesso percorso del menu (`SettingsManager`), intro disabilitata per avere la stessa inquadratura. Le sonde M5 sono state eseguite sulle build temporanee M5; i file completi sono in `docs/m6-audit/baseline-*.txt`.

**MainMenu (build solo menu, camera menu)**

| Preset | FPS medi | p95 frame | p99 frame | 1% low (1000/p99) | frame > 16,7 ms |
|---|---:|---:|---:|---:|---:|
| Low | 166,3 | 11,37 ms | 13,37 ms | 74,8 FPS | 0 |
| Medium | 152,4 | 12,57 ms | 13,71 ms | 73,0 FPS | 0 |
| High | 106,7 | 14,51 ms | 16,43 ms | 60,9 FPS | 7 |
| Ultra | 80,7 | 16,99 ms | 18,14 ms | 55,1 FPS | 38 |

**Stadium (build solo Stadium, camera di gioco, partita in pausa di fatto)**

| Preset | FPS medi | p95 frame | p99 frame | 1% low (1000/p99) | frame > 16,7 ms | GPU medio |
|---|---:|---:|---:|---:|---:|---:|
| Low | 171,1 | 6,60 ms | 7,06 ms | 141,6 FPS | 0 | 4,85 ms |
| Medium | 137,8 | 8,07 ms | 9,28 ms | 107,8 FPS | 4 | 6,63 ms |
| High | 101,3 | 10,61 ms | 10,77 ms | 92,8 FPS | 2 | 9,23 ms |
| Ultra | 69,9 | 15,01 ms | 20,66 ms | 48,4 FPS | 8 | 13,62 ms |

High è già sopra il target 60 FPS e la 1% low è sopra 45 FPS. Ultra è il preset più pesante per l'iGPU condivisa e resta il caso da tenere sotto osservazione; non è il preset di accettazione.

**Test automatici**

- EditMode: **8/8 passati**, 0 falliti, 0 saltati, 4,75 s (`docs/m6-audit/editmode-baseline.xml`).
- PlayMode: **77/77 passati**, 0 falliti, 0 saltati, 75,6 s (`docs/m6-audit/playmode-baseline.xml`).
- Compilazione e build sonda M5: riuscite; warning noti sui pass URP Motion Blur/Panini Projection rimossi dal build.

**Build e memoria**

- Build M5 completa: `Builds/M5/PenaltiesSimulator.exe`, **177.503.194 byte** (169,3 MiB), 0 errori, 0 warning, 15,2 s (`Builds/M5/build-report.txt`).
- Avvio del player M5 fino al menu pronto: circa **4-5 s** su questa macchina.
- Memoria del player M5 nel menu dopo warm-up (misura del processo, `docs/m6-audit/baseline-build-memory.log`): working set stabile intorno a **395 MB**, memoria privata intorno a **578 MB**; nessuna crescita nelle 8 campionature da 2 s.
- Costo della scena iniziale nel log del player: `UnloadTime: 9,04 ms`; il dato non copre il boot engine, quindi il probe M6 misura esplicitamente il tempo "primo frame utile".

**Bug e limitazioni noti all'inizio di M6**

1. Warning URP a runtime: `CameraMotionBlur` e `PaniniProjection` non supportati o rimossi dalla build; i pass non vengono eseguiti e il Motion Blur non è attivo nel player.
2. `GameplayHud` in modalità Difesa ricostruisce le stringhe di stato ("RECUPERO x%", "TUFFO ...", "Mira tuffo: ...") a ogni frame: allocazioni GC nel loop di gioco difensivo.
3. I salvataggi (`user_settings.json`, `career_stats.json`) non hanno versione schema, backup né scrittura atomica; un JSON corrotto riparte dai default e perde le impostazioni.
4. Al primo avvio non c'è rilevamento hardware: il preset predefinito è sempre High, anche su macchine senza GPU adeguata.
5. Nessuna rotazione dei log di errore del player: un log lungo può crescere senza limite.
6. Il backend Windows IL2CPP non è installato nell'Editor (presente solo Mono). La release V1 usa Mono; l'IL2CPP non è producibile senza aggiungere il modulo Unity.
7. D3D12 è bloccato dal filtro driver locale su questa macchina; il player usa D3D11.
8. Restano i limiti di contenuto M5: animazioni e SFX in parte placeholder, arte blockout, replay/intro semplificati, rebind limitato al tasto pausa, LOD2 senza slot materiale per alcune mesh.
9. La sonda M5 del menu non trovava `Camera.main` (camera non taggata) e riportava `view=n/a`; la sonda M6 userà una ricerca robusta della camera.

**Criteri di accettazione M6**

- 60 FPS a 1080p High, 1% low ≥ 45 FPS.
- Zero allocazioni GC nel loop di gioco (misura per frame, esclusi caricamenti e UI event-driven).
- Nessuna crescita di memoria o crash su 100 partite consecutive in build.
- 1000 partite headless senza stati bloccati o eccezioni.
- Tutti i test automatici verdi.
- Build Windows x64 pulita, avviabile da cartella vuota, con zip e SHA-256.
- README, CHANGELOG, crediti/licenze, diagrammi e guida sviluppatore completi.

Task: M6-0 Audit iniziale M6, baseline FPS/test/build/memoria e report di partenza completata 11:17 - 10/12/2026.
Task: M5-1 Implementazione polish AAA (preset, post-FX, atmosfera, pubblico, cinematiche, audio, UI, accessibilità) completata 18:44 - 09/12/2026.
Task: M5-2 Probe prestazioni 1080p e tuning preset completata 18:54 - 09/12/2026.
Task: M5-3 Build Windows M5 prodotta (0 errori, 4 warning) completata 19:58 - 09/12/2026.
Task: M5-4 Diagnosi crash all'avvio del player completata 10:08 - 10/12/2026.
Task: M5-5 Fix MonoScript inline di UIAudioSource nelle scene completata 10:18 - 10/12/2026.
Task: M5-6 Fix LoadingRoot visibile sopra il menu principale completata 10:30 - 10/12/2026.
Task: M5-7 Validatori M0/M1/M3 e test EditMode/PlayMode completata 10:34 - 10/12/2026.
Task: M5-8 Warning shader del pubblico eliminati (build 0 warning) completata 10:36 - 10/12/2026.
Task: M5-9 Build Windows finale 0 errori/0 warning e smoke test completata 10:37 - 10/12/2026.
Task: M5-10 Pulizia artefatti diagnostici e report M5 completata 10:38 - 10/12/2026.
Task: M5-11 Riverifica test EditMode/PlayMode sull'albero finale completata 10:41 - 10/12/2026.

Task: Animazioni tuffo portiere (sinistra/destra) completata 11:45 - 11/12/2026
