# Crediti

## Progetto

Penalties Simulator V1.0.0. Codice, scene, materiali, texture, shader, animazioni, audio e UI sono stati realizzati internamente o generati proceduralmente in Unity per questo progetto. Nessun asset di terze parti o esterno è stato importato nella build.

Gli asset presenti nella cartella `asset_vari/` del workspace non sono stati usati né inclusi.

## Engine e strumenti

- Unity Editor 6000.6.8f1 (Unity Personal), Copyright (c) Unity Technologies.
- Unity Hub e moduli Windows Standalone.

## Package Unity usati dalla build

| Package | Versione | Uso |
|---|---:|---|
| Universal Render Pipeline (URP) | 17.6.0 | Rendering, luci, shadow, post-processing |
| Input System | 1.20.1 | Mouse, tastiera, gamepad |
| Cinemachine | 6.6.0 | Camere di gioco, intro e replay |
| Animation Rigging | 6.6.0 | IK del rigorista e del portiere |
| uGUI | 2.6.0 | HUD, menu, impostazioni |
| Unity Test Framework | via Editor/Test Runner | EditMode e PlayMode |
| Burst / Collections / Mathematics | dipendenze transitive URP | Rendering e utility |

Le condizioni d'uso dei package Unity sono quelle della licenza del package Unity corrispondente, distribuita con l'Editor. Il progetto non ridistribuisce codice sorgente dei package: la build contiene solo gli assembly compilati necessari.

## Audio

Le clip audio sono generate proceduralmente dagli strumenti M2/M5 (`M2AudioBuilder`, `M5AudioBuilder`) e non contengono campioni di terzi.

## Font e icone

- Font UI: risorse di sistema/uGUI del progetto; nessun font esterno incluso.
- Icona applicativa: generata proceduralmente da `M6ReleaseTool` (goal, pallone, prato notturno). Nessun logo di terzi.

## Ringraziamenti

A Unity Technologies per l'engine e ai maintainer dei package open source inclusi nell'Editor. Eventuali segnalazioni di attribuzione mancante vanno aperte prima della distribuzione pubblica.
