---
name: sentireels
description: >-
  Creates 9:16 vertical product-demo and GitHub-showcase Instagram Reels in the
  @by.uddish visual style, with dedicated reference specs for Senti
  (uddish-collab/sys-sentinel) and a reusable motion-graphics foundation for
  future project reels. Use when the user asks to design, script, animate, or
  render a Senti reel or any @by.uddish-style vertical tech/repo reel.
---

# SentiReels — Vertical Product & Repo Reel System

This skill defines the **@by.uddish 9:16 motion-graphics foundation** (reusable across any project or GitHub repo) plus the **Senti (`sys-sentinel`) reference specification** derived from the `@by.uddish` Instagram reels.

---

## Part 1: Reusable Reel Foundation (For Any Project)

### 1. Canvas & Export Specs
- **Resolution:** `1080 × 1920` (9:16 vertical).
- **Frame Rate:** `60 fps` (or `30 fps` minimum for smooth UI transitions).
- **Duration:** `15–30 seconds` total; keep each scene `2.5–4.5 seconds`.
- **Instagram Safe Zones:**
  - Keep key headlines, UI cards, and CTAs inside `x: 72–1008px`, `y: 220–1580px` so Instagram's top header, bottom caption, and right-side action buttons never cover content.

### 2. Visual & Typography Language
- **Backgrounds:**
  - *Product/HUD Dark:* Deep obsidian-to-cyan radial/linear gradient (`#05080d` → `#0a131f` with subtle radial glow matching the active accent).
  - *Editorial/Repo Dark:* Deep space/starfield canvas (`#05070c`) with subtle amber/gold (`#f5b942`) or cyan (`#38bdf8`) accent pills.
- **Surfaces:** Glassmorphic/dark-slate cards (`#0c121b` / `rgba(15, 23, 34, 0.88)`), `1px` crisp inner border (`rgba(255, 255, 255, 0.08)`), soft outer glow on active/focused elements.
- **Typography:**
  - **Kicker (Eyebrow):** Tracked uppercase monospace/sans (`12–14px` scaled to 1080w → `~22–26px`, `letter-spacing: 0.18em`, muted accent color, e.g. `WINDOWS 10/11 • DYNAMIC GAZE TRACKING`).
  - **Headline:** Bold geometric sans-serif (`~58–72px`, tight line-height `1.1`, crisp white `#f8fafc`).
  - **Telemetry / Badges:** Monospace uppercase (`JetBrains Mono` / `Consolas` / `Cascadia Mono`), pill-shaped badges with subtle border + accent dot.

### 3. Reusable Scene Archetypes
Mix and match these 4 building blocks for any reel:
1. **Cold-Open Hook (`1.5–2.5s`):**
   - Minimal dark frame with a single relatable visual trigger (e.g., PowerShell window opening, Task Manager contrast, or bold 1-line hook) that transitions directly into the main UI.
2. **Interactive UI Showcase (`4–8s`):**
   - Kicker + Headline at upper third; live/simulated UI centered below.
   - Use an animated cursor with click ripple + active focus ring to demonstrate real state changes (e.g., clicking tabs, rotating a dial, hovering metrics).
3. **Data / Stack Breakdown (`3–5s`):**
   - Animated horizontal bar chart (e.g., library usage `26/26`) or `2×N` module/feature card grid with staggered entrance.
4. **Branded Outro End-Card (`3–4s`):**
   - Centered glowing app icon + App Title + Subtitle.
   - `CREATED BY UDDISH` pill badge.
   - `Open source on GitHub • uddish-collab/<repo>` card.
   - Bottom row of tech/license pill badges (e.g., `PYTHON 3.10+`, `MIT LICENSE`).

### 4. Rendering & Verification Pipeline
1. **Build Scene Timeline:** Author deterministic HTML/CSS/JS (or Canvas/SVG) at `1080×1920` where animation progress is driven by a controllable timeline/clock (or real-time Playwright capture).
2. **Capture Frames / Video:** Use Playwright (`1080×1920` viewport, `deviceScaleFactor: 1`) to capture sequential PNG frames or WebM video.
3. **Encode & Mix Audio (FFmpeg):**
   - Encode MP4 with universal Instagram compatibility:
     `ffmpeg -y -framerate 60 -i frame_%04d.png -i audio_mix.wav -c:v libx264 -pix_fmt yuv420p -profile:v high -movflags +faststart -c:a aac -b:a 192k output_reel.mp4`
4. **Verify Before Delivery:**
   - Check output dimensions (`1080×1920`), duration, `yuv420p` pixel format, and visually inspect key frames at start, mid-action, and outro for safe-zone clipping.

---

## Part 2: Senti Reference (`uddish-collab/sys-sentinel`)

Use these exact visual, UI, and audio references when creating new reels for **Senti** (`D:\Repos\sys-sentinel`):

### 1. Brand & Outro Card Spec
- **Title:** `S E N T I`
- **Subtitle:** `WINDOWS 10/11 DESKTOP COMPANION`
- **Creator Pill:** `CREATED BY UDDISH`
- **Repo Line:** `Open source on GitHub • uddish-collab/sys-sentinel`
- **Tech Pills:** `PYTHON 3.10+` | `PYSIDE6` | `ZERO BLOAT` | `MIT LICENSE`
- **Icon:** Glowing cyan-eyed Senti mascot inside rounded dark-obsidian squircle (`D:\Repos\sys-sentinel\assets\senti.ico` / SVG).

### 2. Signature UI Components to Mirror
- **Dynamic Island HUD Pill:** Top-center floating pill with Senti mascot on the left + 2-row telemetry grid (`CPU`, `RAM`, `GPU`, `NET`, `DISK`, `TEMP`, `SYS`, `SET`/`CONFIG`), active pill highlighted with cyan/theme-accent border.
- **Workstation Theme Matrix (`ROTARY DIAL` + `LIVE SENTI`):**
  - Left card: `01–05` rotary dial with active channel indicator (`CHANNEL 01 / 05 — CYBERPUNK CYAN`, `CHANNEL 02 / 05 — STEALTH OBSIDIAN`, etc.).
  - Right card: Live Senti mascot preview updating colors in real time.
- **Subsystem Deep-Dive Card:** Expanded panel below the island (`SYS-SENTINEL // <SUBSYSTEM> MONITOR`, e.g., Memory, CPU per-core sparklines, GPU, Network, Storage, Thermals, Battery, Workstation Settings).

### 3. Real Senti Features Available for Future Reels
When creating new Senti reels, pull **only real implemented features** from `D:\Repos\sys-sentinel`:
- **5 Expressive Reaction States + Physics VFX:** Left-click Senti to cycle Shocked, Annoyed, Wink, Loved, Dizzy with mood glows & procedural VFX (lightning, smoke, hearts, stars).
- **Undockable Floating Companion & Desktop Orb:** Left-click & drag Senti out of the island; middle-click to morph into compact metallic Desktop Orb; double-click to fire thrusters back into the dock; system tray minimize.
- **8-Panel Diagnostic Matrix:** Live per-core CPU sparklines, RAM, GPU, Network, Storage, Thermals, Battery, Workstation Settings.
- **Senti Comms AI Terminal:** Natural-language telemetry interrogation console.
- **1-Click In-App Auto-Updater:** Checks GitHub releases and updates seamlessly in-app.
- **Polyphonic Glass Marimba Sound Design:** Real `.wav` assets located in `D:\Repos\sys-sentinel\assets\sounds\` (`blip.wav`, `hover.wav`, `open.wav`, `pop.wav`, `tick.wav`, `work.wav`, `greeting.wav`, `wink.wav`, `love.wav`, `annoyed.wav`, `dizzy.wav`, `approval.wav`, `attach.wav`, `close.wav`).

### 4. Caption & Hashtag Style
- Short punchy opening line (e.g., *"Software shouldn't feel dead."* / *"5 custom themes. One rotary dial."*).
- 2–3 concise paragraphs explaining the *why* and the *real interaction*.
- CTA: `Source & v1.0.0 Windows installer linked in bio.` (or `github.com/uddish-collab/sys-sentinel`).
- Hashtags: `#python #windows11 #opensource #pyside6 #qt6 #designengineer`
