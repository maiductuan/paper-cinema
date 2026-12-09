# Paper Cinema

Handcrafted **3D/2D pop-up papercraft cinema, dioramas, interactive scenes, and narrated vertical Reels** built with Three.js / Canvas, procedural printed cardstock, soft world-coloured shadows, tilt-shift macro optics, WebCodecs capture, and studio neural TTS voiceover workflows.

## Highlights

- **Tactile paper craftsmanship:** Thin cardstock thickness (`1.5–3%` hero height), layered ink prints (`P.layer`, `P.parts`, `drawnPiece`), one-side lit cut edges, dead-matte shading (`PAPER_CINEMA_PCSS`), and hinged spring rises (`FlapSpring`).
- **Narrated multi-shot filmmaking (`references/narrated-film.md`):**
  - **Narration-first timing:** Generate voiceover first to emit `shots.js` + `timeline.json`, driving every shot cut, pop-up cue, mover, music flourish, and subtitle card on exact timestamps.
  - **Motivated `WS` / `MS` / `MCU` / `CU` coverage:** Cut to hero close-ups (`pxPerUnit >= 72`) whenever the narration highlights characters, mounts, vehicles, or key landmarks; drive tracked cameras and movers from a single `posAt(t)`.
  - **9:16 Reels safe-box & dynamic DOF:** Automatic safe-zone centering (`x: 120–888`, `y: 420–1060`) and distance-adaptive tilt-shift `focusBand` / `maxBlur`.
  - **Restrained effects:** Subtle ambient `paper-life` layers and at most `1–2` earned burst climaxes.
  - **Studio voiceover & `-16 LUFS` mix:** Google Cloud TTS Gemini-family `Chirp3-HD` (`48 kHz LINEAR16`) / Gemini TTS paired with 3-layer FFmpeg sidechain ducking (`loudnorm I=-16`, `TP=-1.5 dBFS`).
- **Deterministic capture & visual QA:** `scripts/capture.py` (GPU WebCodecs MP4 + safe-zone overlay captures), `scripts/measure.py` (luma/chroma/shadow/DOF gate), and `scripts/ab_sheet.py`.

## Install

```bash
npx skills add maiductuan/paper-cinema
```

Or clone directly into your agent skills folder:

```bash
git clone https://github.com/maiductuan/paper-cinema.git ~/.claude/skills/paper-cinema
# or ~/.gemini/config/skills/paper-cinema
```

## Repository Structure

```text
paper-cinema/
├── SKILL.md                  # Core skill instructions & quality checklist
├── references/
│   ├── narrated-film.md      # Multi-shot storytelling, CU/MCU framing, Chirp3-HD TTS & QA
│   ├── motion.md             # Hinges, FlapSpring, camera controllers, paper-life
│   ├── formats.md            # 16:9, 9:16 Reels/Shorts/TikTok safe areas, WebCodecs export
│   ├── sound.md              # Paper flaps, footsteps, felt-piano music & -16 LUFS mix
│   └── ...                   # Look, structures, mechanisms, procedural art, Three.js, 2D UI
├── assets/
│   ├── lib/                  # paperkit-3d.js, paperkit-2d.js, paper-motion.js, paper-music.js, paper-sound.js, paper-life.js
│   ├── templates/            # popup-3d (harness.js) & popup-2d (harness-2d.js) starters
│   ├── examples/             # Reference scene modules
│   └── gallery/              # Style & range frames
└── scripts/
    ├── capture.py            # Deterministic still & WebCodecs video exporter
    ├── measure.py            # Exposure, palette, shadow warmth & tilt-shift audit
    └── ...
```

## Author & License

Maintained by **maiductuan**. Released under the **MIT License** (see [LICENSE](LICENSE)).
