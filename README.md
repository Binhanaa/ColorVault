<div align="center">

<img src="docs/logo.png" width="116" height="116" alt="ColorVault Pro macOS Menu Bar Icon" />

# ColorVault Pro — خزنة الألوان

### **Native macOS Menu Bar Color Studio Powered by SwiftUI, Rust & SQLite WAL**  
### **استوديو الألوان وفحص التباين الاحترافي في شريط قوائم الماك**

[![macOS 14+](https://img.shields.io/badge/macOS-14.0%2B%20Apple%20Silicon-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://github.com/Binhanaa/ColorVault/releases)
[![SwiftUI + Rust](https://img.shields.io/badge/Core-SwiftUI%20%2B%20Rust%20FFI-F97316?style=flat-square&logo=rust&logoColor=white)](#systems-architecture)
[![Database: SQLite WAL](https://img.shields.io/badge/Storage-SQLite%20WAL-0284C7?style=flat-square&logo=sqlite&logoColor=white)](#key-capabilities)
[![CI Verified](https://img.shields.io/badge/CI-Build%20Verified-22C55E?style=flat-square)](https://github.com/Binhanaa/ColorVault/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](./LICENSE)

[Download DMG](https://github.com/Binhanaa/ColorVault/releases/latest) · [Capabilities](#key-capabilities) · [الشرح بالعربية](#-خزنة-الألوان-colorvault-pro) · [Architecture](#systems-architecture) · [Build from Source](#building-from-source)

</div>

---

![ColorVault Pro Overview Banner](docs/social-preview.png)

## Overview

**ColorVault Pro** is a zero-cloud, local-first native macOS menu bar studio (`LSUIElement`) engineered for designers and software engineers who sample, organize, audit, and ship colors. Built with **SwiftUI** on top of a compiled **Rust** color-science & **SQLite WAL** core, it delivers `WCAG 2.1 AA/AAA` contrast verification, 1-click contrast auto-fixing, Color Vision Deficiency (`CVD`) simulation, Tailwind `50–950` ramps, and instant code generation across 9 UI frameworks.

---

## Key Capabilities

- **Native Frosted Menu Bar Studio (`LSUIElement = true`):** Lives cleanly in the macOS menu bar with zero Dock clutter and native Sonoma/Sequoia vibrancy.
- **360° Interactive Chromatic Wheel & Native Eyedropper:** Real-time drag-and-pick hue/saturation wheel with direct screen sampling and curated swatches.
- **Permanent Local SQLite WAL Vault:** Every sampled color, custom palette, tag, and permanent favorite is stored locally on your Mac with zero accounts or cloud uploads.
- **Rust-Powered Color Harmonies (`OkLab` / `HSL` / `Delta-E`):** Instant generation of complementary, analogous, triadic, split-complementary, and tetradic chords.
- **WCAG 2.1 Accessibility Auditor & 1-Click Auto-Fix:** Calculates exact `4.5:1` (`AA`) and `7.0:1` (`AAA`) contrast ratios, previews live UI cards, simulates Protanopia / Deuteranopia / Tritanopia / Achromatopsia (`Brettel-Viénot-Mollon`), and algorithmically adjusts shades to pass AA/AAA in one click.
- **Tailwind `50–950` Scale & 9-Format Code Export:** One-click copy for `HEX`, `RGB`, `HSL`, `SwiftUI Color`, `UIKit UIColor`, `CSS Variables`, `Tailwind CSS`, `Jetpack Compose`, `Flutter`, and `Android XML`.
- **True Bilingual (`English LTR` & `العربية RTL`) + Dark/Light Themes.**

---

<div dir="rtl">

## خزنة الألوان (`ColorVault Pro`)

تطبيق أصيل فائق الخفة لشريط القوائم في نظام `macOS` مصمّم للمصممين والمطورين لالتقاط الألوان وحفظها وبناء التدرجات وفحص التباين وتصدير الأكواد البرمجية بضغطة واحدة.

### أبرز المزايا:
- **محرك `Rust` رياضي + قاعدة بيانات `SQLite WAL` محلية بالكامل** بدون أي سحابة أو حسابات خارجية.
- **فاحص تباين `WCAG 2.1` مع إصلاح تلقائي بضغطة واحدة** ومحاكي دقيق لعمى الألوان (`CVD`).
- **توليد سلم ألوان `Tailwind 50–950`** وتصدير الكود فوراً لـ `SwiftUI` و`CSS` و`Tailwind` و`Flutter` و`Jetpack Compose` مع دعم كامل للواجهة العربية (`RTL`) والإنجليزية (`LTR`).

</div>

---

## Systems Architecture

```text
┌────────────────────────────────────────────────────────┐
│           macOS Menu Bar Popover (Frosted HUD)         │
│     SwiftUI (Observation Engine) + Native AppKit       │
└───────────────────────────┬────────────────────────────┘
                            │ C FFI Bridge (RustBridge.swift)
┌───────────────────────────▼────────────────────────────┐
│            Rust Engine (colorvault_core)               │
│  • HSL / RGB / OkLab / Delta-E Color Math              │
│  • WCAG 2.1 Contrast & 1-Click Auto-Fix Algorithms     │
│  • Brettel-Viénot-Mollon CVD Vision Simulator          │
│  • SQLite 3 (WAL Journaling via Rusqlite)              │
└────────────────────────────────────────────────────────┘
```

---

## Installation & Building from Source

### Install Pre-Built Release (`macOS 14.0+`)
1. Download **[ColorVault.dmg](https://github.com/Binhanaa/ColorVault/releases/latest/download/ColorVault.dmg)** from **[Releases](https://github.com/Binhanaa/ColorVault/releases)**.
2. Drag **ColorVault** to `/Applications` and launch it from your menu bar.

### Build from Source
```bash
git clone https://github.com/Binhanaa/ColorVault.git
cd ColorVault
chmod +x scripts/build.sh scripts/create_dmg.sh
./scripts/build.sh
./scripts/create_dmg.sh
```

---

## License

Distributed under the **[MIT License](./LICENSE)** — free for personal, commercial, and open-source use. Maintained by **[Abdallah (`@Binhanaa`)](https://github.com/Binhanaa)**.
