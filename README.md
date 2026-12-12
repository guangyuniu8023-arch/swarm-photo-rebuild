# Swarm Photo Rebuild — Digital Grid Pop Edition

Turn any portrait or lifestyle photo into a snappy ~19.5s 1080p 60fps MP4 video fusing collaborative cursor swarms with Digital Grid Pop lookbook aesthetics — 100% offline, zero external dependencies, and no matting required.

## 6-Act Visual Pipeline

- **01 // GRID LOCK (`0.0–1.4s`)**: 20 colorful cursors with motion trails draw a stepped pixel frame and perimeter markers over a 3D perspective color grid.
- **02 // PIXEL MATRIX (`1.4–4.6s`)**: 48-cell pixel mosaic paired with 5-color eyedropper palette sampling.
- **03 // VECTOR MESH (`4.6–8.0s`)**: Clean white & crimson pen-tool contours with a 6-point red tracking guide skeleton.
- **04A–C // 3-WAVE REFINEMENT (`8.0–15.2s`)**: 40+ cursors refine the photo across 3 waves synced to a 128 BPM beat while two red-bordered `2.2×–2.4×` macro zoom callout cards pop open.
- **05 // CLARITY FLASH (`15.2–17.2s`)**: Clean clarity scan clears all guide lines, labels, zoom cards, and stepped edges into the full-resolution original photo with lookbook title.
- **06 // LOOKBOOK READY (`17.2–19.5s`)**: Cursors glide off-canvas and hold cleanly on the complete original photo.

## Quick Start (2-Step Workflow)

1. Build the offline video bundle in one command (pure Python 3):

```bash
python3 scripts/render.py \
  --image "path/to/photo.jpg" \
  --out "swarm_out" \
  --mode gridpop \
  --theme auto \
  --audio electro \
  --aspect auto \
  --title "LOOK 01 // GOLDEN HOUR"
```

2. Render `swarm_out/bundle` (contains `index.html`, `assets/js/swarm-engine.js`, `assets/audio.wav`, `assets/photo.jpg`, and `hyperframes.json`) to 60fps MP4 via any HyperFrames-compatible HTML video renderer.

## Options

- `--mode`: `gridpop` (default), `polaroid`, `pure`
- `--theme`: `auto` (default), `lilac`, `lemon`, `mint`, `noir`
- `--audio`: `electro` (default 128 BPM beat + UI SFX), `sfx` (pure UI SFX for custom BGM), `mute`
- `--aspect`: `auto` (default), `9:16`, `1:1`, `16:9`

## Repository Structure

```text
├── SKILL.md
├── README.md
├── LICENSE
├── assets/
│   └── js/
│       └── swarm-engine.js
├── references/
│   └── architecture.md
└── scripts/
    └── render.py
```

## License

MIT License — see [LICENSE](./LICENSE).