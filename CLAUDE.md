# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page **Augmented Reality puzzle** built with A-Frame and MindAR. It overlays puzzle piece images onto physical image targets tracked by the device camera. The entire application lives in `puzzle.html`.

## Running the Project

The page **must be served over HTTP/HTTPS** — it cannot be opened directly as a `file://` URL because the camera API and asset loading require a proper origin.

```bash
# Python 3
python3 -m http.server 8000
# Then open http://localhost:8000/puzzle.html
```

For mobile testing, serve over HTTPS (camera access is blocked on non-localhost HTTP). Tools like `ngrok` or Vite's `--host` flag work well.

## Architecture

| File | Purpose |
|---|---|
| `puzzle.html` | Full application — A-Frame scene, MindAR config, asset declarations |
| `img_targets.mind` | Compiled MindAR image-target file (binary, not human-editable) |
| `Heart_hands_piezas/` | PNG puzzle piece images (4 pieces: F01_C01, F01_C02, F02_C01, F02_C02) |

### How It Works

- **MindAR** (`mindar-image-aframe`) tracks up to 4 image targets simultaneously (`maxTrack: 4`) using `img_targets.mind`.
- Each `<a-entity mindar-image-target="targetIndex: N">` attaches to one tracked target; the index maps to the order targets were compiled into the `.mind` file.
- Each target renders one `<a-plane>` with the corresponding puzzle piece texture.
- The naming convention `pieza_F{row}C{col}` encodes grid position (F = fila/row, C = columna/column).

### Adding or Changing Targets

The `.mind` file must be regenerated whenever image targets change. Use the [MindAR Image Target Compiler](https://hiukim.github.io/mind-ar-js-doc/tools/compile) — upload the source images and download the new `.mind` file to replace `img_targets.mind`. Target indices in the HTML must match the compile order.

### Commented-Out Alternatives

`puzzle.html` contains three commented-out scene variants preserved as references:
1. **GLTF model** overlay (`<a-gltf-model>`)
2. **Static image** overlay (`<a-image>`)
3. **Video** overlay with play/pause on target found/lost (`<a-video>` + JS events)

These can be uncommented and adapted to replace the current puzzle implementation.

## Key Dependencies (CDN)

- A-Frame `1.6.0` — `https://aframe.io/releases/1.6.0/aframe.min.js`
- MindAR `1.2.5` — `https://cdn.jsdelivr.net/npm/mind-ar@1.2.5/dist/mindar-image-aframe.prod.js`
