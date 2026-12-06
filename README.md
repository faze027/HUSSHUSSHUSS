# HUSS HUSS Tracker

Swing your arms in front of your webcam. Every swing pops a colourful **HUSS**
with sparkles and plays a "huss", while the background song loops.

Runs entirely in the browser (MediaPipe hand tracking + Web Audio). No server code.

## Use it

Open the page and allow camera access. Click once anywhere to turn on sound
(browsers block audio until you interact with the page).

| Key | Action |
| --- | --- |
| `M` | mute everything |
| `B` | background music on/off |
| `[` / `]` | music volume |
| `+` / `-` | swing sensitivity |
| `R` | reset counter |
| `H` | swap Left/Right labels |
| `F` | fullscreen |

Add `?demo` to the URL to see it without a camera (a fake hand swings by itself).

## Files

```
index.html                   the whole app
sounds/huss.mp3              "huss huss huss" (no music), split into single HUSSes
sounds/huss-data.js          embedded copy of huss.mp3 (used when opened as a local file)
sounds/music.mp3             background song, loops nonstop
models/hand_landmarker.task  MediaPipe hand model
.nojekyll                    tells GitHub Pages to serve files as-is
```

## Run locally

Double-click `index.html` (Chrome / Edge). Opened that way, the browser blocks
loading local files, so the page uses the embedded HUSS sound and downloads the
hand model from Google instead (needs internet, takes a few seconds).

## Changing the HUSS sound

Replace `sounds/huss.mp3`, then regenerate `sounds/huss-data.js` (PowerShell):

```
$b=[Convert]::ToBase64String([IO.File]::ReadAllBytes("sounds\huss.mp3")); "window.HUSS_MP3_BASE64 = `"$b`";" | Set-Content sounds\huss-data.js
```
