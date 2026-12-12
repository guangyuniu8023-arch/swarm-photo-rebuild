---
name: swarm-photo-rebuild
description: >-
  Reconstructs any user-supplied photograph (portraits and lifestyle photos)
  into a punchy ~19.5s 60fps Full HD MP4 video fusing collaborative cursor
  swarms with Digital Grid Pop lookbook aesthetics: 3D perspective color grid,
  stepped pixel cutout frame, 48-cell pixel matrix with 5-color eyedropper,
  clean pen-tool vector contours with red tracking guides, 128 BPM electronic
  beat (or pure UI SFX for custom BGM), 40-cursor 3-wave quadtree refinement
  with two macro zoom callout cards, finishing on the 100% clean complete
  original photo. Use this skill whenever the user wants a "swarm rebuild" /
  "蜂群还原" / "数字网格" / "多光标拼图还原" video for any photo.
---

# Swarm Photo Rebuild — Digital Grid Pop Edition

Turn any portrait or lifestyle photo into a **snappy ~19.5s 60fps Full HD `.mp4` video** (`1080×1920`, `1080×1080`, or `1920×1080` auto-matched) using a single offline Python builder (`scripts/render.py`) and one video render step — no matting/cutout, no extra scripts, and no external network downloads.

## 6-Act Visual Pipeline (~19.5s at 60fps, 128 BPM)

1. **`01 // GRID LOCK` (`0.0–1.4s`)**: 20 colorful cursors with motion trails sweep over an animated **3D perspective pop-grid** (auto-matched Cyber Lilac / Lemon Yellow / Mint Cyber / Noir Lab), dragging out a **stepped pixel cutout frame** with numbered perimeter markers (`01 02 04 07 11 14`) and `FOCAL LOCK` guides.
2. **`02 // PIXEL MATRIX` (`1.4–4.6s`)**: Rapid-fire 48-cell pixel mosaic synced to the beat while eyedropper cursors sample the photo's real 5-color palette bar.
3. **`03 // VECTOR MESH` (`4.6–8.0s`)**: Clean white & crimson pen-tool vector contours draw over the pixel matrix alongside a 6-point red tracking guide skeleton (`FOCUS · 01`, `LIGHT · +0.4`, `TONE · SYNC`).
4. **`04A–C // 3-WAVE REFINEMENT + MACRO ZOOM CARDS` (`8.0–15.2s`)**:
   - `04A // DEPTH SYNC`: Outer background quadtree tiles snap cleanly into photo reality.
   - `04B // DROP SURGE`: Up to 40–44 cursors accelerate through mid-ground structure while **two red-bordered `2.2×–2.4×` Macro Zoom Callout Cards** pop open with leader lines.
   - `04C // FOCAL BLOOM`: Tight finale unveiling the face, eyes, and smile inside `FOCAL LOCK`.
5. **`05 // CLARITY FLASH` (`15.2–17.2s`)**: Clean luminous clarity scan sweeps across to 100% lossless full-resolution pixels, clearing all tracking lines, pills, perimeter markers, and pop-up zoom cards while straightening the stepped frame into the complete original photo and typing the lookbook caption.
6. **`06 // LOOKBOOK READY` (`17.2–19.5s`)**: Shutter snap & chord resolve, cursors glide cleanly off-canvas, holding ~2.0s on the 100% clean complete photo.

## Streamlined 2-Step Workflow

When the user provides a photo (JPG, PNG, WebP, etc.):

### Step 1: Build the Offline Video Bundle (One Single Command)

Pick parameters from the user's request (all optional except the input photo):
- **`--mode`**: `gridpop` (default, 数字网格潮酷), `polaroid` (潮玩拍立得), `pure` (纯净画幅)
- **`--theme`**: `auto` (default smart contrast), `lilac` (电光紫), `lemon` (柠檬黄), `mint` (薄荷绿), `noir` (暗夜黑)
- **`--audio`**: `electro` (default 128 BPM electronic beat + UI foley), `sfx` (pure UI clicks/shutter for custom BGM), `mute`
- **`--aspect`**: `auto` (default), `9:16` (`1080×1920`), `1:1` (`1080×1080`), `16:9` (`1920×1080`)
- **`--title` / `--subtitle`**: Optional lookbook caption (omit to auto-generate)

Run `scripts/render.py` directly once (path relative to this skill directory; zero third-party packages required):

```bash
python3 scripts/render.py \
  --image "<path-to-user-photo>" \
  --out "<output-dir>" \
  --mode gridpop \
  --theme auto \
  --audio electro \
  --aspect auto \
  --title "LOOK 01 // GOLDEN HOUR"
```

*(Also accepts `--config-json '{"source":"...","mode":"gridpop",...}'`.)*

The command finishes in under 1 second and outputs a complete, 100% offline HyperFrames-compatible bundle at `<output-dir>/bundle/` containing:
- `index.html` (`data-composition-id="swarm-rebuild"`, deterministic timeline & `hf-seek` handler)
- `assets/js/swarm-engine.js` (pure offline Canvas2D rendering engine)
- `assets/audio.wav` (synchronized 128 BPM beat or pure UI SFX)
- `assets/photo.jpg` (EXIF-normalized source photo)
- `hyperframes.json` (resolution, 60fps, and 19.5s duration metadata)

Do not write temporary rendering scripts, edit files inside the skill package, or manually take frame screenshots.

### Step 2: Render Bundle to MP4 & Deliver

Pass `<output-dir>/bundle` directly to the platform's built-in HTML/HyperFrames video renderer (`format: "mp4"`, `fps: 60`), wait for rendering to complete, and deliver the final `.mp4` video to the user.

## References

- Timeline gates, colorways, beat structure & architecture: [architecture.md](./references/architecture.md).
