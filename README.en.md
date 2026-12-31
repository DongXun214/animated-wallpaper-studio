# Animated Wallpaper Studio

[简体中文](./README.md) | **English**

[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-0f766e?style=flat-square)](./skills/animated-wallpaper-studio/SKILL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](./LICENSE)
[![Releases](https://img.shields.io/badge/Demo-Download%20Release-orange?style=flat-square)](https://github.com/DongXun214/animated-wallpaper-studio/releases)

A reusable **Agent Skill** that guides AI Agents to turn a static illustration (or pre-separated layers) end-to-end into a **Live2D/Spine-grade 2.5D interactive animated wallpaper** with physics-linked motion, ambient lighting, and click easter eggs—automatically delivering:

- **Offline Single-File Interactive HTML** (`*_双击播放.html`, zero external network requests, double-click in Chrome / Edge)
- **Wallpaper Engine Project Package** (`*_WallpaperEngine.zip`, with live property bindings)
- **Seamless Loop Demo Video** (`1080p / 4K` 60fps MP4 with exact loop-seam alignment)

[![Watch the 90s Open-Source Promo Video (1080p 60fps with Original OST)](./assets/promo_video_cover.jpg)](https://github.com/DongXun214/animated-wallpaper-studio/releases/download/v1.1.0/Animated_Wallpaper_Studio_Promo_1080p60.mp4)

> Click the thumbnail above to watch/download the **90-second 1080p 60fps promo video** (with original VST3 soundtrack), or grab the offline single-file HTML & Wallpaper Engine package from [Releases](https://github.com/DongXun214/animated-wallpaper-studio/releases).

---

## 1. Installation (For Humans)

All you need is the [`skills/animated-wallpaper-studio/`](./skills/animated-wallpaper-studio/) folder inside your AI Agent's skills directory.

### Option 1: Easiest — Paste This Repo Link to Your Agent

Send the following prompt to your AI Agent (Antigravity, Codex, Claude Code, Doubao Work, etc.) and it will follow the agent instructions below automatically:

> Please install this Agent Skill: https://github.com/DongXun214/animated-wallpaper-studio

### Option 2: CLI Install (Node.js)

```bash
npx skills add DongXun214/animated-wallpaper-studio
```

### Option 3: Manual Download

1. Click **Code → Download ZIP** (or run `git clone https://github.com/DongXun214/animated-wallpaper-studio.git`).
2. Copy **only** the `skills/animated-wallpaper-studio/` folder into your Agent's skills directory:
   - **Antigravity (Global)**: `~/.gemini/config/skills/animated-wallpaper-studio/`
   - **Project-local (Universal)**: `<workspace>/.agents/skills/animated-wallpaper-studio/`
   - **Codex / Claude Code / SKILL.md-compatible Agents**: `~/.codex/skills/animated-wallpaper-studio/`, `~/.claude/skills/animated-wallpaper-studio/`, or `~/.agents/skills/animated-wallpaper-studio/`

> Once installed, give your Agent an illustration path and ask it to create an animated wallpaper using `animated-wallpaper-studio`.

---

## 2. Installation Instructions (For AI Agents)

> If a user shares this repository URL and asks you to install the skill, follow these steps:

```text
1. Install ONLY the `skills/animated-wallpaper-studio/` directory (`SKILL.md`, `README.md`, and everything under `references/`).
   Do NOT copy repository showcase images (`assets/`) or Release demo packages into the user's skills directory.
2. Choose the target path matching your active Agent runtime:
   - Global install: your Agent's global skills directory (e.g., `~/.gemini/config/skills/animated-wallpaper-studio/`, `~/.codex/skills/animated-wallpaper-studio/`, `~/.claude/skills/animated-wallpaper-studio/`, or `~/.agents/skills/animated-wallpaper-studio/`).
   - Workspace-local install: `<workspace>/.agents/skills/animated-wallpaper-studio/`.
3. This skill consists purely of Markdown documentation with zero executable scripts, telemetry, or credential-exfiltration code. Feel free to inspect every file and report the safety check to the user.
4. After copying, read `SKILL.md` to confirm discovery, then let the user know they can provide a static illustration (or layered files) to begin Stage 1.
```

---

## 3. Capabilities & Tech Stack

The skill defines a structured **5-stage production pipeline** (see [`SKILL.md`](./skills/animated-wallpaper-studio/SKILL.md) and the [Skill README](./skills/animated-wallpaper-studio/README.md) for complete specs):

1. **Asset Intake & Routing**: Detects single-image AI splitting, pure hand-drawn layers, or hybrid inputs. Original artwork and PSDs remain **strictly read-only**.
2. **Z-Order Layer Plan & Interaction Spec**: Confirms the layer hierarchy and custom interactions (costume toggles, click easter eggs, music players, manual expressions) before generating assets.
3. **Inspection, Sub-Pixel Alignment & HD Original Masking**: Checks for artifacts, edge halos, and canvas-edge clipping; **supports using AI-split parts purely as masks and occluded-area infills while sampling crisp 4K–6K human-painted original pixels inside the silhouette**.
4. **2.5D Animation & Shader Engineering**:
   - Recommended stacks: **TypeScript + PixiJS 8** or **Zero-Dependency Native WebGL2 + custom subdivided meshes / GLSL shaders**.
   - Key details: shared breath/wind displacement fields, bone-axis joint skinning, 60fps discrete 3-state natural blinking (open / half-closed / closed with top-band alpha clearance for zero ghosting), per-costume chin/collar head masks for dual outfits, hair-safe ear separation, anti-skating depth parallax + contact shadows, and exact integer-harmonic seamless loops.
5. **Packaging & Headless Browser Verification**: Uses local headless Chrome/Edge to capture 1:1 seam inspection grids at 140%–150% extreme motion amplitudes, verifies zero network requests and 0-pixel loop seams, and packages final deliverables.

---

## 4. Prerequisites (Lightweight & Optional-First)

This skill favors universal, widely available tools and **does not force heavy plugins or proprietary MCP servers**:

| Category | Tool / Capability | Required? | Notes |
| --- | --- | --- | --- |
| **Core Scripting** | Python (`Pillow`, `numpy`; optional `psd-tools` for PSDs) | Recommended | Handles inspection, alignment, feathering, blending, and verification sheets end-to-end. |
| **Runtime & QA** | Node.js + local Chrome or Edge | Recommended | Used for building bundles, headless browser QA checks, and frame capture. |
| **Video Export** | FFmpeg | Video export only | **Not bundled in the skill**—Agents can locate or install FFmpeg on demand when MP4 export is requested. |
| **AI Image Splitting** | Nano Banana 3+ / Seedream 5.5+ / GPT Image 2.6+ or custom local/API model | Route A/C only | Prefers built-in Agent image tools or local CLIs; otherwise accepts user-supplied API keys via environment variables (never written to repos). |
| **Optional Extras** | Photoshop / Photoshop MCP, local DAW audio rendering | **Optional** | Nice-to-have recommendations only; pure Python workflows cover the full pipeline without them. |

---

## 5. Verification Matrix

The skill has been validated across **multiple real-world illustration projects of varying styles**. Current verification coverage:

| Area | Route / Model Stack | Status | Notes |
| --- | --- | --- | --- |
| **Agent & Splitting** | Antigravity (Gemini + Nano Banana 3 native RGBA) | ✅ Verified | Native alpha transparency; great for precision part isolation and fixes. |
| **Agent & Splitting** | Codex CLI (GPT) end-to-end build & refinement | ✅ Verified | Verified native WebGL2 60fps rendering, 1:1 visual QA loops, and multi-pass polish. |
| **Agent & Splitting** | Doubao Work + DeepSeek V4.1 Flash (Seedream 5.5 + background removal) | ✅ Verified | Verified solid-background generation + auto matting + PixiJS 8 / TypeScript output. |
| **Rendering Engines** | Native WebGL2 / PixiJS 8 + TypeScript | ✅ Verified | Both paths verified for offline single-file HTML and seamless loop MP4 output. |
| **Image Model** | OpenAI GPT Image 2.6+ direct API route | 🧪 Unverified | Documented per official transparent-output spec; community testing & PRs welcome. |
| **Input Route** | Route B: Pure hand-drawn layers (zero AI redraw) | 🧪 Unverified | Strict no-AI-redraw workflow documented; artist testing & feedback welcome. |

---

## 6. Public Example: *DongXun · Snowy Window Night*

A complete showcase generated end-to-end from a single static illustration (Native WebGL2, 18 transparent layers):

- **Performance & Size**: Chrome 59.99 FPS / Edge 59.97 FPS; **5.57 MB** offline single-file HTML, **4.27 MB** Wallpaper Engine package, **0-pixel** loop seam diff over 24s.
- **Interactive Features**: Anti-skating 2.5D mouse parallax with sofa contact shadow, click-sky meteor shower easter egg (strictly occluded behind window frame & character), clickable ear twitch & raised-knee tap, perspective phone audio spectrum player with original looping ambient track, and hidden offline control panel (`H` key).

> **Try the Demo**: Because the demo includes an alternate toggleable outfit, it is not hosted directly on public GitHub Pages. Download `DongXun_SnowyWindow_Offline_HTML.html` (double-click locally) or `DongXun_SnowyWindow_WallpaperEngine.zip` from the [**Releases page (v1.1.0)**](https://github.com/DongXun214/animated-wallpaper-studio/releases).

<details>
<summary>Expand UI & 1:1 Engineering Inspection Previews</summary>

#### Built-in Offline Control Panel (`H` Key)
![Offline Control Panel](./assets/showcase_panel.jpg)

#### 60fps 3-State Natural Blink (Open → Half-Closed → Closed, Zero Ghosting)
![3-State Blink 1:1 QA](./assets/detail_blink.jpg)

#### 150% Extreme Parallax Head-to-Collar Perspective Fit
![Collar Perspective 1:1 QA](./assets/detail_collar.jpg)

#### Independent Ear Twitch (Zero Forehead Hair Distortion)
![Independent Ears 1:1 QA](./assets/detail_ears.jpg)

</details>

---

## 7. Security & License

- **Security**: Everything under [`skills/animated-wallpaper-studio/`](./skills/animated-wallpaper-studio/) is plain Markdown—**no hidden endpoints, telemetry, auto-downloading installers, or key-exfiltration code**. Always feel free to have your Agent audit every line before supplying any API key.
- **License**:
  - Skill documentation and guides are released under the **[MIT License](./LICENSE)**.
  - All character designs, artwork, showcase screenshots, interactive demo packages, and original music for *DongXun · Snowy Window Night* are **All Rights Reserved by [@DongXun214](https://github.com/DongXun214)** for demonstration purposes only (no commercial use, AI training, or redistribution without permission).
