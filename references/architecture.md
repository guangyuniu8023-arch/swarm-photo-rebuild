# Swarm Photo Rebuild — Architecture & Customization Reference

## Visual & Audio Architecture (`assets/js/swarm-engine.js` + `scripts/render.py`)

Combines multiplayer collaborative cursor choreography with modern Pop-Grid Digital Lookbook aesthetics:

| Layer | Implementation (100% Offline Native Web APIs + Python WAV) |
| :--- | :--- |
| **3D Perspective Grid** | Animated vanishing-point ray + expanding depth-ring tunnel in 4 themes (`lilac`, `lemon`, `mint`, `noir`) or smart complementary `auto` |
| **Stepped Cutout Frame** | Deterministic stepped pixel cutout polygon with bold dark outline + perimeter numbered callout markers (`01 02 04 07 11 14`) |
| **Clean Vector Mesh** | Crisp white & crimson pen-tool contours traced directly over the pixel matrix with a clean horizontal scan pulse |
| **Red Tracking Skeleton** | Extracts 6 spatially distinct high-saliency landmarks connected with crimson guide lines and micro pill tags (`FOCUS · 01`, `LIGHT · +0.4`, `TONE · SYNC`) |
| **Macro Zoom Callouts** | Two pop-up red-bordered `2.2×–2.4×` magnified crop windows (primary eyes/core + secondary lower lifestyle detail) linked by leader lines |
| **128 BPM Beat + UI Foley** | Deterministic 128 BPM electronic groove + tactile UI clicks, pops & camera shutter synthesized into `assets/audio.wav`, plus `sfx`-only mode for custom BGM |

## Snappy ~19.5s Timeline (`ACT_GATES`)

| Act | Window | Visual Beat | Audio Energy |
| :--- | :--- | :--- | :--- |
| `01 // GRID LOCK` | `0.0 – 1.4s` | Snappy swirl + stepped frame drag + `FOCAL LOCK` guides | Intro pulse + hats |
| `02 // PIXEL MATRIX` | `1.4 – 4.6s` | Rapid 48-cell pixel mosaic + eyedropper 5-color swatches | Minimal electro groove |
| `03 // VECTOR MESH` | `4.6 – 8.0s` | Clean white/crimson pen contours + red tracking skeleton over pixels | Tension bass + snare roll build |
| `04A // DEPTH SYNC` | `8.0 – 10.4s` | Outer background quadtree tiles reveal true photo | Full beat drop |
| `04B // DROP SURGE` | `10.4 – 13.0s` | 40–44 cursors accelerate + 2 red macro zoom callout cards pop open | Full beat + chord stabs + pop SFX |
| `04C // FOCAL BLOOM` | `13.0 – 15.2s` | Crisp finale unveiling face/eyes inside `FOCAL LOCK` | Half-time sub + snaps |
| `05 // CLARITY FLASH` | `15.2 – 17.2s` | Clean luminous scanline clears all tracking lines, zoom cards & stepped borders to 100% lossless full photo + caption typing | Rising sweep + mechanical keys |
| `06 // LOOKBOOK READY` | `17.2 – 19.5s` | Cursors exit off-canvas, ~1.8s hold on the 100% clean complete photo | Shutter snap + final chord resolve |

## URL Query Flags (Local Browser Preview)

- `?mode=gridpop|polaroid|pure`
- `?theme=auto|lilac|lemon|mint|noir`
- `?audio=electro|sfx|mute`
- `?aspect=auto|9:16|1:1|16:9`
- `?density=fast|balanced|cinema`
- `?hud=0&exit=1&seek=<seconds>&hf=1`
