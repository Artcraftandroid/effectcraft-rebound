# EffectCraft Rebound

<div align="center">

<img src="assets/icon.png" alt="EffectCraft Rebound" width="160" />

<h3>Unofficial Landscape-First Android Build</h3>
<p><em>Motion graphics, VFX, and visual compositing on Android</em></p>

<p>
  <a href="https://github.com/Artcraftandroid/effectcraft-rebound/releases/latest">
    <img src="https://img.shields.io/github/v/release/Artcraftandroid/effectcraft-rebound?style=for-the-badge&logo=android&logoColor=3DDC84&label=RELEASE&color=007ec6" alt="Release" />
  </a>
  <br />
  <img src="https://img.shields.io/badge/PLATFORM-ANDROID%209.0%2B-67b31b?style=for-the-badge&logo=android&logoColor=3DDC84" alt="Platform Android 9.0+" />
  <br />
  <img src="https://img.shields.io/badge/PORT%20BY-DJYTOFC%C2%AE-7b1fa2?style=for-the-badge" alt="Port By DJYTOFC®" />
  <br />
  <img src="https://img.shields.io/badge/LICENSE-MIT%20%2F%20APACHE--2.0-df7327?style=for-the-badge" alt="License MIT / Apache-2.0" />
</p>

<p>
  <a href="https://github.com/Artcraftandroid/effectcraft-rebound/releases">
    <img src="https://img.shields.io/github/downloads/Artcraftandroid/effectcraft-rebound/total?style=for-the-badge&logo=github&label=TOTAL%20DOWNLOADS&color=4c1" alt="Total Downloads" />
  </a>
  <br />
  <a href="https://github.com/Artcraftandroid/effectcraft-rebound/releases/latest">
    <img src="https://img.shields.io/github/downloads/Artcraftandroid/effectcraft-rebound/latest/total?style=for-the-badge&logo=github&label=LATEST%20DOWNLOADS&color=007ec6" alt="Latest Downloads" />
  </a>
</p>

<p>
  <a href="https://github.com/Artcraftandroid/effectcraft-rebound/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD-LATEST%20APK-5865F2?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
  </a>
</p>

</div>

---

## Features

* **Landscape-Only Workspace (`sensorLandscape`):** Enforced in both the Android manifest and Activity runtime so panels, timelines, and toolbars never break on accidental rotation.
* **Native Rust (`egui`) Floating Overlay (`:: | KB | Mouse | DPI`):** Rendered directly on the foreground UI layer above `NativeActivity`—zero Android overlay permissions required, zero watermarks, and zero ads.
* **Floating Virtual Mouse & Touchpad (`Mouse`):**
  * Draggable (`:: Virtual Mouse`) and resizable (`◢`) touchpad window so you can still touch the canvas directly, plus a one-tap **`FullPad`** toggle for full-screen trackpad control.
  * Dedicated **`L`**, sticky **`Grab`**, **`R`**, **`M`** (middle-click pan), and **`^` / `v`** wheel buttons.
  * State-tinted vector cursor (white idle, blue left-click/grab, amber right-click, green middle-click) with adjustable speed and size.
* **6-Row Laptop Keyboard & Compact Bar (`KB`):**
  * Draggable (`:: KB`) and resizable (`◢`) panel with instant **`Laptop` / `Bar`** layout switching.
  * Full 6-row laptop layout (`Esc`, `F1`–`F12`, `Ins`, `Del`, numbers/symbols, full `QWERTY`, `Caps`, `Enter`, wide `Space`, `Home`/`End`/`PgUp`/`PgDn`, arrows) plus a top macro row (`Play`, `Undo`, `Redo`, `Copy`, `Paste`, `Save`, `Split`).
  * 3-state modifiers (`Ctrl`, `Shift`, `Alt`, `Win`): tap once for **Sticky**, tap twice for **Locked** (blue border), tap again to clear; hold-to-repeat on `Bksp`, `Del`, `Space`, and arrows.
* **Live DPI & Layout Persistence (`DPI`):** Instant UI scale (`60%`–`135%` with `70%` / `85%` / `100%` / `115%` presets—no restart required), pointer speed, cursor size, panel opacity, automatic layout saving, and one-tap **Reset Panel Positions & Sizes**.
* **After Effects `.ffx` Preset Support:** Expanded `.ffx` preset container parsing, expression conversion, and effect parameter fallbacks.
* **Custom Branding:** Monochrome top-left **`R`** badge on launcher icons and **EffectCraft Rebound** app identity.

---

## Touchpad & Overlay Controls

| Control / Gesture | Action |
| :--- | :--- |
| Drag `::` / `:: KB` / `:: Virtual Mouse` | Move the floating pill, keyboard, or touchpad anywhere on screen |
| Drag bottom-right `◢` corner | Resize the Keyboard or Virtual Mouse panel live |
| 1-finger drag (inside pad / `FullPad`) | Move virtual cursor |
| 1-finger tap | Left click (`LMB`) |
| Double-tap & hold, then drag | Click-and-drag (`Grab`) for keyframes, layers, and timelines |
| 2-finger tap | Right click (`RMB`) |
| 2-finger slide | Scroll / pan |
| Tap `Ctrl` / `Shift` / `Alt` / `Win` | 1x = Sticky (next key), 2x = Locked, 3x = Off |

---

## Installation

1. Open the [**Releases**](https://github.com/Artcraftandroid/effectcraft-rebound/releases/latest) page and download **`EffectCraft-Rebound-v0.26.0-arm64-v8a.apk`**.
2. Enable **Install from unknown sources** for your file manager if prompted.
3. Install and launch **EffectCraft Rebound** (requires an **ARM64 / `arm64-v8a`** Android device).
4. Tap **`KB`**, **`Mouse`**, or **`DPI`** in the top-right floating pill to customize your workspace.

---

## Credits

* **Rebound Build, Overlay & Maintenance:** **DJYTOFC®**
* **Upstream Project:** [storytold/effectcraft](https://github.com/storytold/effectcraft) (ArtCraft)
