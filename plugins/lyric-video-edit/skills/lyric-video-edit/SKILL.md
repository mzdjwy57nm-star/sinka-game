---
name: lyric-video-edit
description: This skill should be used when the user sends song lyrics and wants a vertical lyric video / edit ("сделай эдит", "сделай видео по тексту", "lyric video", "текст песни для тиктока/рилс"), or asks to restyle, slow down, make sadder, or redo scenes of such an edit. Produces a silent 1080x1920 MP4 with word-by-word captions on colored plates and a unique animated app-screen scene per line.
---

# Lyric video edit

Build a vertical lyric edit from pasted lyrics: one HTML page where every lyric line is a scene, rendered frame-by-frame in headless Chromium and encoded with ffmpeg. The user adds the audio later, so the video is silent.

## Output spec (defaults — the user's words override them)

- MP4, 1080×1920, 30 fps, H.264 crf 17, **no audio**.
- **Caption** at ~14% from the top, CAPS, left-aligned, words appear one by one (pop + blur-in). Key words sit on colored plates; a plate appears together with its word, never earlier. The caption is empty at the start of each line.
- **Scene card** (one single frame, 920×640, at ~38% from the top) under the caption: a generic, unbranded **app-screen mockup** drawn in SVG that acts out the meaning of the line (chat, player, calendar, map, gallery, letter, monitor…). Every line gets a different screen and something must keep moving in it.
- **Background**: per-scene vertical gradient + soft moving glow, sparkles, vignette, cross-faded between scenes. No floating hearts (the user asked to drop them): `hearts(t)` in the square template now draws drifting bokeh, rising light dust, a periodic diagonal light sweep and light film grain.
- Everything is drawn in code (SVG, gradients, glow, shadows). No emoji, no photos, no brand logos or characters. Sounds and laughter are written as text ("пик", "тук", "ха-ха").

## Text rules

- Remove bracketed parts (ad-libs, backing vocals). If the user asks to keep one (e.g. "оставь"), keep it as its own short line without brackets.
- Keep profanity exactly as written; do NOT touch asterisks (`таб**ок`, `за****`).
- Fix obvious typos only, and tell the user which ones.
- Repeated lines get their own, different scene (a second take on the idea), never a copy.
- Lines about suicide, pills, overdose or self-harm keep their caption text, but the picture stays neutral or metaphorical (a gauge, an overload grid, a paused player, a ripple on a map). Never draw pills, blood, bodies or methods. If the user explicitly asks for a specific non-graphic image (e.g. a heartbeat that stops), it is fine to draw it tastefully. If the lyrics or user hint at personal distress, add one warm line offering to talk.

## Workflow

1. Split the lyrics into lines and apply the text rules. Announce the line list and any assumptions in one short message, then build without waiting.
2. Copy `assets/template.html` to a working file. Replace only:
   - `BGS` — one `[top, bottom, glow]` color triple per scene, matching the mood.
   - `SC` — one entry per line: `{d, theme:'dark', t, pc, draw:lt=>svg}`.
   - Timing constants if the user wants a different pace (see `references/timing.md`).
3. Write each `draw(lt)` as a pure function of local time `lt` (seconds since the line started) returning an SVG string in card coordinates (920×640). Use the helpers listed in `references/template-api.md`. Plan a mini-story per scene: setup → change → payoff (e.g. messages arrive → "прочитано" → he starts typing and deletes it).
4. Test: render ~2 frames per scene (at ~35% and ~80% of each line) with `scripts/render.py`, tile them into a contact sheet with ffmpeg, look at it, fix overlaps, overflow, and JS errors (the renderer prints console errors).
5. Full build: `scripts/build.sh work.html out.mp4` (renders all frames in two processes, encodes, writes a contact sheet). Check the sheet, then send the MP4.
6. Send the MP4 with no write-up afterwards: the user does not want scene descriptions. At most one short line if something needs their attention (e.g. a line missing from the audio).

For partial changes (one scene redone), re-render only that scene's frame range into the existing frame folder and re-encode.

## POP style (CURRENT DEFAULT — user's newest reference)

Use `assets/template-pop.html` (1080×1920, VIEW_H=1920). No card: one big flat cartoon object per scene in the upper-middle (drawn around (0,0), placed at (540,700)), solid fills + white highlights + soft floor shadow, it pops in with overshoot and slides out left with blur. Caption under it (top≈1110): heavy CAPS, ~92px, centered, words pop with scale+blur, key words on colored plates (`#WORD`, plate colors pk/ye/vi/cy/rd/gr) that wipe in. Background: dark plum (#0d0710) with a big radial glow in the scene color (`glow`), faint dust; a scene may set `light:true` for a cream background. No progress line at the bottom (user: «убери ползунок»). Optional tiny "♪ artist · title" at the top. Objects animate by meaning (lock opens, toggle flips, drop grows, tape crosses lips, megaphone waves). Foreign-language songs: set `ru:'перевод куска'` on each scene — the original chunk stays as the main caption (no forced caps), a smaller Russian line appears under it.
Scenes change often: split lyrics into SHORT chunks (1–3 words: «во мне» / «вино,» / «я с тобой,»), one scene per chunk, the caption shows only that chunk — never the full line.

## FORMAT: vertical 9:16 again (user's latest choice)

Use `assets/template-dark-vert.html` (1080×1920, render with VIEW_H=1920): caption at ~240px, card 920×640 at translate(80 730), player at the bottom (y≈1760), glow centered on the card. NO tilts anywhere: no card rotation, no rotated floatCards — everything straight.

## Minimal style — dark variant preferred

The user switched back to a DARK theme but wants everything else from the minimal reference (small sentence-case caption with focus-in, high scene frequency, now-playing badge, sparing red accents, card or frameless widgets). Use `assets/template-dark-min.html` (scenes: theme:'dark', text #f4f4f8, sub #8a8a96, fields #1e1e28, cards #16161e). `assets/template-light.html` is the same thing on light grey.

Dark-minimal extras (from the user's latest reference, all in `template-dark-min.html`):
- Per-scene colored glow behind the card with drifting sparks: set `glow:'#hex'` on a scene (defaults cycle through GLOW).
- NO 3D corner objects: the user asked to remove them (obj3d is no longer called; don't add `obj`).
- No grain/vignette. Strong per-scene color glow (like the reference). Caption big (~68px): the whole line is visible faint+blurred from the start, sung words light up. Small pill player at the bottom center (icon, artist/title or 'Lyrics · Now Playing', equalizer, progress, time) instead of the top-left badge. Use `odo()` for odometer-style rolling numbers on counters. Red stretch accents stay (sparingly). Transitions blur+scale.

### Light variant details

Use `assets/template-light.html` (square 1080×1080, render with `VIEW_H=1080`):
- Plain light-grey background (#efeff2), no particles, no glow, no hearts, no vignette, no progress bar.
- Caption: small (~40px) black text, normal sentence case (write `t` in normal case, not caps), top center; each word focuses in from blur; the next word shows faint and blurred just before it is sung.
- Keep: "now playing" badge top-left (dark text) and the red stretch-from-a-line accent words (`#WORD`).
- Card: white card with soft shadow by default; set `frame:false` on a scene to float the UI element directly on the background (do this sometimes).
- Scenes are clean, realistic app widgets with micro-interactions (swipe-to-delete, poll bar filling with motion, search typing with suggestions dropping in, camera shutter, toggles, chips). Draw texts dark (`fill:'#111'`, secondary `#8a8a96`), accents red #ff3b4a, white surfaces, #f0f0f4 fields.
- Motion: card floats and tilts slightly; scene changes via blur + scale; small zoom punch on accent hits.
- Red accent words sparingly: ~1 per 3–4 scenes, only on punch words (not every line).
- Pace: change scenes often like the reference — split lyric lines into half-phrases (~1–1.6 s per scene, even 0.5 s for a single punch word), FADE ≈ .22.

## Square format (default since the user asked for it)

- Use `assets/template-square.html`: 1080×1080 canvas, centered caption at the top, card scaled to 0.82 at y≈262, a progress bar with elapsed/remaining time under it, and a small "now playing" badge top-left (animated equalizer bars + `artist · title`). Set `NP={artist,title}` (escape `&` as `&amp;`). The SC array there ends right before the `/* ---- now playing` block.
- Render with `VIEW_H=1080` (render.py reads it for the viewport height).
- Ask for the artist and title if the user didn't give them.

## Effects style (from the user's reference — use this instead of random shaking)

- Caption words: white, heavy, soft white glow (`text-shadow` 14px + 38px); each word pops in with blur 10→0 and scale 1.35→1 in ~0.14 s. No colored plates.
- Accent words (`#WORD` in `t`): a huge red (#ff2a3a) glowing copy of the word behind the caption, condensed (scaleX .86), that stretches in from a thin horizontal line (scaleY .04→1, smeared copies) on the word, holds until the next accent or line end, then collapses back into a red line and vanishes. Small white flash + 3.5% card zoom punch on the hit.
- Card transitions: zoom 1.08→1 with blur in, slight shrink + blur out. Background: slow push-in per line + tiny beat breathe. No rotation/jitter/glitch bars.
- Reference implementation: `accentFx` + `renderAt` in `lyric-video/tools/adiki/work.html`.

## When the user sends the track (video or audio)

1. Extract audio: `ffmpeg -i in.mp4 -vn -ac 1 -ar 16000 song.wav`.
2. Word timestamps with faster-whisper (`medium`, `language="ru"`, `word_timestamps=True`, the lyrics as `initial_prompt`). Feed audio as a numpy array if PyAV refuses the file. Models come from huggingface.co: if blocked, propose adding the HF hosts to the environment.
3. Words come from the user's text, only the times from audio. A line missed by whisper: transcribe that slice alone with the line as prompt.
4. Set each scene's `d` so scenes start ~0.12 s before their first word, and pass `ws` for every line. Total = song length + short tail.
5. Deliver the silent MP4; optionally also a copy muxed with the track for checking.

## Environment notes

- If the Python playwright's own browser is missing, set `PW_CHROME` to a Chromium binary (e.g. `/opt/pw-browsers/chromium`); `render.py` passes it as `executable_path`.
- Fonts: Fira Sans (`mozilla/Fira` ttf, Heavy = 900) and Lora Italic (`google/fonts` ofl/lora) into `~/.local/share/fonts`, then `fc-cache -f`.
- Plate colours in `PL` must exist for every `pc` key you use.

## Style variations the user asks for

See `references/moods.md` for concrete settings: slower pace, sadder (muted palette, rain, broken hearts), brighter/hype, purple glass cards.

## Additional resources

- `references/template-api.md` — page structure, caption markup (`#WORD`, `+WORD`), helpers, plate colors.
- `references/timing.md` — durations, word speed, fades, test-frame formula.
- `references/scene-ideas.md` — tested scene recipes mapped to typical lyric themes.
- `references/moods.md` — mood presets.
- `assets/template.html` — the working template (last version: sad, slow, 9 scenes).
- `scripts/render.py`, `scripts/build.sh` — renderer and one-shot build. Requires python3 + playwright (chromium) + ffmpeg; fonts: Fira Sans (UI, Cyrillic) and Lora italic (handwriting).
