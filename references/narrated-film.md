# Narrated Films and Reels in Papercraft

Multi-shot vertical (9:16) and widescreen (16:9) storytelling works when voiceover timing drives every camera cut, fold cue, character zoom, music beat and paper subtitle card. Read after `motion.md` section 11, `formats.md` and `sound.md`.

## 1. Narration-first pipeline (`audio -> shots.js -> scene.js -> composite`)

Never guess narration pacing inside `scene.js`. Generate the spoken narration first so every visual cut lands cleanly on spoken meaning:

1. **Synthesize per-line speech clips** -> probe exact durations -> pack per-shot windows with short natural pauses (`~0.35–0.70 s` before act changes, `~0.15–0.35 s` inside acts) -> pad or trim cleanly to target length (`120.000 s` for a 2-minute Reel).
2. **Export `shots.js` + `timeline.json`**:
   - `shots.js` exports `ACTS` and `SHOTS`: each shot holds `{ id, act, start, end, speechStart, speechEnd }`.
   - `timeline.json` holds act plaques (`acts`) and 1–2 line timed subtitle chunks (`subtitles`).
3. **Wire `scene.js` + `score.js` to `SHOTS` / `ACTS`**: fold cues (`H.cue`), movers (`onStep`), music flourishes/bells and `checkContinuity(..., { cuts: SHOTS.slice(1).map(s => s.start) })` all read from the exact same shot table so no animation or edit cue ever drifts from the voiceover.

## 2. Motivated shot coverage (WS / MS / MCU / CU)

One wide shot per act feels distant and repetitive. Plan **2–4 shots per act** (`4–9 s` per shot; **12–20 shots** for a 2-minute Reel). Whenever narration names a hero, landmark, vehicle or turning-point prop, cut directly to that subject rather than staying wide.

| Shot type | `dist` (9:16) | `pitchDeg` | `azim` / move | Narrative role |
|---|---|---|---|---|
| **WS** (Wide Establishing) | `38–48` | `40–46` | Crane in/up or slow arc | Geographic context, act reveal, solemn finale boom-up |
| **MS** (Medium Scene) | `28–36` | `37–41` | Push-in or rally sweep | Group confrontation, citadel assault, march preparation |
| **MCU** (Medium Close-Up) | `23–28` | `35–38` | Orbit (`±0.24 rad`) or tracking truck | Altar ritual, village harvest, fleet landing, gate pass-by |
| **CU** (Hero Close-Up) | `18–23` | `32–36` | Tight dolly-in or pan | **Named heroes**, fleeing boat, watchtower lookout, water lanterns |

Rules for tight shots in a tabletop world:
- **Zero sky or horizon leaks:** Keep foreground backdrop clusters / karst ridges / trees stacked behind the zone so pitches down to `32 deg` still fill 100 % of the top frame edge with printed world.
- **Single-source-of-truth motion (`posAt(t)`):** Any moving hero, mount, or vehicle that the camera tracks MUST compute `(x, z, yaw)` from one shared pure function called by both `H.onStep` (mover) and `camEval` (tracking shot). Hardcoding a separate approximation in `camEval` causes the camera to miss the subject mid-shot.
- **Vertical 9:16 safe-box centering:** Offset the look-at target slightly forward so the hero sits cleanly inside the universal 9:16 safe box (`x: 120–888`, subject `y: 420–1060`):
  ```js
  const zOff = dist * 0.088; // 0.085..0.092
  const tgt = [fx, fy * 0.78, fz + zOff];
  const foc = [fx, fy, fz];
  ```
- **Dynamic per-shot DOF:** Narrow camera `dist` narrows the crisp depth band. Scale `focusBand`, `ramp` and `maxBlur` smoothly per frame so close-ups keep heads, banners and tall props sharp while still softening far edges:
  ```js
  const cu = Math.max(0, Math.min(1, (36 - c.dist) / 14));
  ctx.post.o.focusBand = 0.34 + 0.09 * cu;
  ctx.post.o.ramp      = 0.30 + 0.05 * cu;
  ctx.post.o.maxBlur   = 16 - 4 * cu;
  ```
- **Close-up print resolution:** Hero characters, mounts, boats and flagship landmarks seen in `CU`/`MCU` need `pxPerUnit: 72–88` with legible facial ink lines, patterned tack/banners, crisp wake ripples and lit panes (`H.glowing`) so zoomed frames stay tactile.

## 3. Restrained effects & editorial taste (anti-overuse)

Every effect should serve the story, never show off the renderer:
- Keep **3–5 subtle ambient `paper-life` layers** tuned to the world and time of day (e.g., drifting leaves, warm sunlit dust motes, distant bird flock, chimney smoke, night fireflies over water).
- Cap `life.bursts` (petals, confetti, sparks) to **at most 1–2 earned narrative climaxes** per film (for example, a citadel banner swap or festival release).
- **Ban in 3D paper-cinema:** camera shake, lens flares, whip-pans, particle storms filling the sharp band, flashy digital wipes/zoom-blurs, or glowing neon overlays.
- Use clean straight cuts (`checkContinuity(..., { cuts })`) paired with gentle post-production fades at the outer bookends only (`fade=t=in:st=0:d=0.45`, `fade=t=out:st=L-0.9:d=0.9`).

## 4. Studio-quality voiceover (Gemini / Cloud TTS `Chirp3-HD`) & `-16 LUFS` mix

Prefer natural studio neural voices over robotic free synthesizers (`gTTS`, `espeak`, monotonic SAPI):

1. **Google Cloud TTS Gemini-family `Chirp3-HD` (recommended):**
   - Endpoint: `https://texttospeech.googleapis.com/v1/text:synthesize`
   - Encoding: `LINEAR16` at `48000 Hz`, with native `speakingRate` (`0.96–1.10`) for gentle pacing control without pitch artifacts.
   - Auth: `gcloud auth print-access-token` + billing header `X-Goog-User-Project: <PROJECT_ID>`.
   - Verified studio voices: Vietnamese `vi-VN-Chirp3-HD-Sulafat`, `vi-VN-Chirp3-HD-Aoede`, `vi-VN-Chirp3-HD-Leda`; English equivalents `en-US-Chirp3-HD-*`.
2. **Gemini native TTS API:** Probe first when a standard AI Studio `GEMINI_API_KEY` is configured. Note that `AQ.`-prefixed keys can fail on `generativelanguage.googleapis.com` with `ACCESS_TOKEN_TYPE_UNSUPPORTED` — fall straight through to Cloud TTS `Chirp3-HD` with `gcloud` OAuth rather than retrying failing endpoints.
3. **Basic local/free TTS:** Use only as a last resort if cloud credentials/APIs are unavailable, and disclose the fallback honestly.

**3-layer FFmpeg audio mix (`-16 LUFS`, true peak `<= -1.5 dBFS`):**
Mix the clean voiceover stem (`[1:a]`, e.g. `audio/narration.wav`) against the captured score + paper-foley bed (`[0:a]`) via FFmpeg sidechain ducking so narration always leads cleanly over felt piano and paper flaps:
```text
[1:a]asplit=2[vo][vo_sc];
[0:a]volume=0.72[bed_pre];
[bed_pre][vo_sc]sidechaincompress=threshold=0.022:ratio=5.0:attack=35:release=380[bed_duck];
[vo][bed_duck]amix=inputs=2:duration=first:normalize=0,loudnorm=I=-16:TP=-1.5:LRA=11[aout]
```
Encode AAC at `192k`, `48000 Hz` stereo alongside `H.264 High`, `yuv420p`, `bt709`, `+faststart`.

## 5. Paper UI overlays, WebCodecs fast path & 2-stage QA

- **Preserve GPU WebCodecs fast path:** Keep HTML overlays (`.hint`) auto-removed during `?capture`, and run full-length renders **without `--safe` or `--ss`**, so `capture.py` uses WebCodecs H.264 on GPU (~30–60 fps instead of slow screenshot loops).
- **Composite paper typography in FFmpeg post:** Render fibrous cardstock chapter plaques (sleek `~700x92 px` at top `y ~ 294`, centered on safe center `x = 504`) and 1–2 line subtitle cards (warm umber ink on soft cream stock, bottom `y <= 1236`, centered `x = 504`) strictly inside the universal safe box (`x: 120–888`, `y: 288–1248`). Never paint across the lower caption zone (`y > 1248`) or right reaction column (`x > 888`).
- **Mandatory 2-stage QA before and after full export:**
  1. *Pre-render shot stills:* Capture mid-shot stills with `--size reel --safe all` covering every key `CU`/`MCU`/`WS` **plus** clean mood stills (`storybook`, `dusk`, `night`) for `measure.py`. Inspect every close-up first to confirm `0 WARN`, zero console `checkContinuity` warnings, zero horizon leaks, and full subject containment inside the red safe box before spending minutes on the full video pass.
  2. *Final composite audit:* Verify the finished MP4 with `ffprobe` (exact width/height, `bt709`, `30/60 fps`, exact frame count) and `ebur128` (`~-16 LUFS`, peak `<= -1.5 dBFS`), then inspect a **3×3 (9-frame) QA contact sheet** extracted from the final MP4 across wide, close-up and finale shots.
