# TEMPO GRID 3D

![TEMPO GRID 3D Cover](./cover.svg)

A 50-level multi-layer 3D spatial movement logic puzzle built with Three.js, Tailwind CSS, and procedural Web Audio.

**[Play Online on GitHub Pages](https://cosmic-ian.github.io/tempo-grid-3d/)**

## 5-Act Campaign (50 BFS-Verified Levels · 150 Stars)

Every level in the campaign is mathematically verified solvable by a 3D Breadth-First Search solver:

| Act | Levels | Theme | Grid Scale | Key Additions |
| :--- | :---: | :--- | :---: | :--- |
| **Act I** | 1 – 10 | Foundations | `4×4×2` – `5×5×4` | Accelerating Stride, Vertical Shafts, Anchors, Cracked Glass, CW Bumpers |
| **Act II** | 11 – 20 | Master & 5-Layer Sectors | `4×4×4` – `5×5×5` | Deep 5-layer routing, precision bumper chains & glass traps |
| **Act III** | 21 – 30 | Sentinel Gauntlet | `4×4×3` – `5×5×5` | Patrolling **Crimson Sentinels** (1–4 enemies) with synchronized turn steps |
| **Act IV** | 31 – 40 | Abyssal Singularity | `5×5×4` – `6×6×5` | **Quantum Warps (`W`)**, **CCW Bumpers (`L`)**, up to 5 Sentinels |
| **Act V** | 41 – 50 | Transcendental Oblivion | `5×5×5` – `6×6×6` | **Hyper-Cubes**, **Surge Pads (`+2 Stride`)**, **Dual Warps (`W` & `X`)**, up to 6 Sentinels |

## Core Mechanics & Tiles

Navigate stacked 3D voxel layers to reach the golden Exit portal:

- **6-Direction 3D Movement**: Move horizontally (North, South, East, West) or ascend/descend vertically through stacked energy-rail shafts.
- **Accelerating Stride**: Your stride starts at `1` and increases by `+1` after every move (`1 → 2 → 3 → 4…`).
- **Anchors (`⚓`)**: Resets your stride back to `1`.
- **Surge Pads (`⚡`)**: Instantly boosts your stride by `+2` on landing.
- **Cracked Glass (`❖`)**: Shatters as soon as you leave it, blocking future horizontal and vertical transit through that cell.
- **Turn Bumpers (`↱` / `↰`)**: Deflect horizontal movement `90°` clockwise or counter-clockwise mid-stride.
- **Quantum Warps (`W` Violet / `X` Teal)**: Teleport instantaneously across layers to the paired portal node.
- **Crimson Sentinels**: Patrol along deterministic routes each turn — avoid colliding with or crossing into their path.

## Features

- **5-Tier 3D Chrono-Eggs**: Every sector hides a collectible 3D Egg (**Bronze 10**, **Silver 25**, **Gold 50**, **Diamond 100**, **Platinum 250** Tokens). Sweep through or land on it and clear the level to bank its tokens and unlock Prestige Rank tiers.
- **Invite a Friend & Referral Challenges**: Share personalized **Beat My Score**, **This Level**, or **Today's Daily** challenge links via Copy, Native Share, WhatsApp, Email, or X. Friends receive **+25 Welcome Bonus Tokens** and jump straight into your challenge, while you earn **+50 Vault Tokens** per referral and unlock the **[FLEET CAPTAIN]** Global Title.
- **Daily Cosmic Challenge**: A deterministic UTC date-seeded, 3D BFS-verified puzzle shared worldwide every 24 hours—with live run timer, Daily Streaks (`🔥`), `+35` Daily Bonus Tokens, Daily Cosmic Egg, and a dedicated **Today's Daily** tab on the Global Leaderboard.
- **15 Trophies, Flawless Mastery Crowns & Global Pilot Titles**: Unlock 15 achievements for bonus Vault Tokens and 14 equippable Global Pilot Titles (`[STRIDER]`, `[VOID WALKER]`, `[DAILY CHAMPION]`, `[SINGULARITY LORD]`, etc.) displayed beside your name on the live Global Leaderboard, plus gleaming **👑 Flawless Crowns** on perfected campaign levels.
- **Reward Vault (3D Avatar Cores & Arena Themes)**: Spend banked Egg Tokens on 6 custom 3D Player Skins (*Cyan Pulse*, *Solar Flare*, *Emerald Nexus*, *Crimson Nova*, *Void Prism*, *Platinum Sovereign*) and 5 cosmic Arena Themes (*Act Adaptive*, *Obsidian Gold*, *Aurora Frost*, *Crimson Eclipse*, *Celestial Singularity*) without ever reducing your Leaderboard Score.
- **5-Act Atmospheric Identity & Transmissions**: Dynamic Act-synced 3D arena lighting, starfield, and halo rings with cinematic Act Transmission lore banners and 3D crystal particle bursts.
- **Global Online Leaderboard (Midnight EST Reset & Archive)**: Powered by Supabase Postgres (`pg_cron` scheduled at `12:00 AM EST / 05:00 UTC`) with Row-Level Security and server-verified scoring. Automatically archives the top 25 winners every midnight into **Past Winners** before resetting the board, with a live countdown timer and **Today's Daily** tab.
- **Cloud Pilot Auth, 2FA & Account Recovery**: Powered by Supabase Auth (`@supabase/supabase-js`) with Email + optional Recovery Phone, **Authenticator App TOTP 2FA (QR Code + database-enforced `aal2` RLS)**, **6-Digit Email/Phone OTP** for Username recovery, and **Forgot Password** email reset—while keeping Quick Local Offline Pilots intact.
- **Interactive Title / Splash Screen**: Widescreen `TEMPO ⬡ GRID 3D` cover art with instant Play / Resume CTA, Pilot Login, Global Leaderboard, Level Select, and Music controls.
- **Adaptive 5-Act Procedural Music**: Synthesized Web Audio soundtrack that shifts tempo (`92–126 BPM`) and harmonic mood across Acts I–V, with an independent Music toggle (`M`).
- **Pilot Login & Persistent Auto-Resume**: Local multi-pilot accounts with PIN protection that automatically save your campaign progress, stars, current level, and live mid-level board state—plus JSON Save Export/Import.
- **3D Voxel Level Editor**: Design custom `4×4×3` up to `6×6×6` puzzles using every tile type, validate solvability with the built-in 3D BFS solver, test-play live, and export/import level JSON.

## Controls

- **Mouse / Touch**: Drag to orbit 360°, scroll to zoom, click glowing 3D targets to move.
- **Keyboard**:
  - `WASD` / `Arrow Keys`: Move horizontally (camera-relative)
  - `E` / `Space` / `PageUp`: Ascend layer
  - `Q` / `Shift` / `PageDown`: Descend layer
  - `X`: Cycle layer X-Ray transparency mode (`SMART`, `ALL`, `FOCUS`)
  - `V`: Reset camera view
  - `Z`: Undo move
  - `R`: Restart level
  - `H`: Show optimal 3D BFS hint
  - `L`: Open Global Leaderboard
  - `T`: Open Trophies & Pilot Titles
  - `U`: Open Reward Vault (Skins & Themes)
  - `I`: Invite a Friend
  - `M`: Toggle procedural background music

## Running Locally

Open `index.html` directly in any modern browser (uses CDN links for Three.js r128, Tailwind CSS, and Google Fonts).

## GitHub Pages Distribution

This repository is structured for zero-build static hosting on GitHub Pages from the `main` branch root (`/`):

- `index.html` — Self-contained 3D game with Open Graph / Twitter metadata, favicon, and manifest links
- `cover.svg` — 1920×1080 widescreen cover artwork
- `favicon.svg` — Vector cube emblem icon
- `manifest.webmanifest` — Web app manifest
- `.nojekyll` — Disables Jekyll preprocessing for direct static delivery
