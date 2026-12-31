<div align="center">
  <img src="docs/itch_cover.png" alt="PixelSnap Studio — 1-Click 3D to Pixel Art & 2D Normal Maps" width="630" />

  <h1>PixelSnap Studio v1.0.0</h1>
  <p><strong>Turn Any 3D Model (.blend, .fbx, .glb, .obj) into Crisp Pixel-Art Sprite Sheets, 2D Normal Maps &amp; 360° Turntable GIFs — in One Click.</strong></p>

  <p>
    <a href="https://harshcodde.itch.io/pixelsnap-studio">
      <img src="https://img.shields.io/badge/Download%20Free-itch.io-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white" alt="Download on itch.io" />
    </a>
    <a href="https://github.com/Harshcodde/pixelsnap-studio/releases/tag/v1.0.0">
      <img src="https://img.shields.io/badge/Windows%20.exe-v1.0.0-38BDF8?style=for-the-badge&logo=windows&logoColor=white" alt="GitHub Releases v1.0.0" />
    </a>
  </p>
</div>

---

## Clean macOS-Style Studio Interface

<div align="center">
  <img src="docs/preview_ui.png" alt="PixelSnap Studio Live Interface" width="100%" />
</div>

## Multi-Model Results (Zero Manual Tweaks)

Drop vehicles, buildings, props, or animated characters — **PixelSnap Studio** automatically frames your model, renders studio-lit base passes headlessly through local Blender (`3.x – 5.2`), and lets you tweak pixel style live in milliseconds:

<div align="center">
  <img src="docs/preview_results.png" alt="4-Model 3D to Pixel Art & 2D Normal Map Showcase" width="100%" />
</div>

### Holds Up Even at 3× Integer Zoom (Live Shading Styles)

Switch live between **Pixel Art** (normal-guided edge-preserving cluster cleanup + hue-shifted cel ramps), **Flat Toon** (bold GBA/Into-the-Breach cel shading), and **HD-2D** (micro-textured detail) without re-rendering Blender:

<div align="center">
  <img src="docs/preview_zoom_styles.png" alt="3x Integer Zoom Shading Comparison" width="100%" />
</div>

---

## Key Features

- **1-Click Target Presets:**
  - **RPG 8-Dir Pixel** (`128px · 8 Angles · Pro Detail + 2D Normal Map`)
  - **Isometric HD Prop** (`128px · 4 True Isometric Angles`)
  - **360° Turntable** (`16 Frames · Looping Promo GIF`)
- **Static & Animated 3D Models:** Auto-detects keyframed & NLA animations and packs clean `Angles × Frames` grids automatically.
- **Pixel-Aligned 2D Normal Maps:** Renders camera-space unit-renormalized normal sprite sheets ready for dynamic 2D lighting in **Godot 4** and **Unity URP 2D**.
- **Instant Live Styling:** Cached base renders let you adjust **Sprite Size** (`64 / 96 / 128 / 256`), **Palette** (`Smart Adaptive 32/16`, `Full Color Crisp`, `SNES 32`, `Endesga 32`, `PICO-8`, `Sweetie 16`, `Cyberpunk 16`, `GameBoy 4`), **Shading Style**, **1px Pixel Outline**, **Crisp Detail Lines**, and **Bayer Dithering** live with zero waiting.
- **Drop-In Game Engine Exports:** Exports transparent `_SpriteSheet.png`, `_NormalSheet.png`, `_Preview.gif`, optional individual frame PNGs, `_atlas.json`, and drop-in **Godot 4 `_SpriteFrames.tres`** without ever touching your original 3D files.

---

## Download & Verification (`v1.0.0` — Windows 10/11 64-bit)

Download directly from [**GitHub Releases**](https://github.com/Harshcodde/pixelsnap-studio/releases/tag/v1.0.0) or [**itch.io**](https://harshcodde.itch.io/pixelsnap-studio).

| File | Size | SHA-256 |
|---|---:|---|
| `PixelSnapStudio.exe` | `62.62 MB` | `D7EA5BAF9C773E2598156505BE641DC8D3E7C72FF58F399885168ECC28A23A00` |

> **Requirement:** Local install of free [Blender](https://www.blender.org/) (`3.x`, `4.x`, or `5.x` — auto-detected on startup).

---

## Part of the Free Harshcodde 3D Suite

- **MeshPrep Studio** — 1-Click 3D Batch Optimizer for Roblox, Unity, Godot & Unreal: [itch.io](https://harshcodde.itch.io/meshprep-studio) · [GitHub](https://github.com/Harshcodde/meshprep-studio)
- **TexPack Studio** — 100% Standalone PBR Texture Channel Packer (ORM / Unity Mask Map): [itch.io](https://harshcodde.itch.io/texpack-studio) · [GitHub](https://github.com/Harshcodde/texpack-studio)
- **10+ Free Game-Ready 2K PBR 3D Models (CC BY 4.0):** [harshcodde.itch.io](https://harshcodde.itch.io/)

---

## License

**Proprietary — All Rights Reserved © 2026 Harsh Yadav (Harshcodde).**
Free to download and use for personal and commercial game development — all sprite sheets, normal maps, GIFs, and metadata you create with PixelSnap Studio belong 100% to you. Redistribution, resale, or reverse-engineering of the application itself is prohibited. See [LICENSE](LICENSE).
