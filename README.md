# EffectCraft Rebound

![Version](https://img.shields.io/badge/Base-EffectCraft%20v0.26.0-18181b?style=flat-square&labelColor=09090b)
![ABI](https://img.shields.io/badge/Android-arm64--v8a-18181b?style=flat-square&labelColor=09090b)
![Orientation](https://img.shields.io/badge/Mode-Landscape%20Only-18181b?style=flat-square&labelColor=09090b)
![Maintainer](https://img.shields.io/badge/By-DJYTOFC%C2%AE-18181b?style=flat-square&labelColor=09090b)
[![Download](https://img.shields.io/badge/Download-Latest%20APK-2563eb?style=flat-square&labelColor=09090b)](https://github.com/Artcraftandroid/effectcraft-rebound/releases/latest)

**EffectCraft Rebound** is a custom, landscape-locked Android build of [EffectCraft](https://github.com/storytold/effectcraft) (`v0.26.0`), built for mobile motion graphics editing with a native Rust (`egui`) virtual mouse, 6-row laptop keyboard, live DPI scaling, and enhanced After Effects `.ffx` preset support.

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
