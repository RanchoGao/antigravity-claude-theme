<div align="center">

<img src="assets/logo.svg" alt="Warm Parchment Theme Logo" width="76" height="76" />

# Warm Parchment — Claude-Style Theme for Antigravity

**Bring Claude Desktop's calm, warm paper aesthetic to Google Antigravity Desktop.**  
Paired **Warm Parchment (Light)** & **Warm Charcoal (Dark)** UI themes with borderless matte hierarchy and WCAG AA verified syntax highlighting.

[![Version](https://img.shields.io/badge/version-1.2.0-B45637?style=flat-square)](https://github.com/RanchoGao/antigravity-claude-theme/releases)
[![Modes](https://img.shields.io/badge/modes-Light%20%2B%20Dark-252422?style=flat-square)](#color-system)
[![Contrast](https://img.shields.io/badge/contrast-WCAG%20AA-356E4F?style=flat-square)](#color-system)
[![License](https://img.shields.io/badge/license-MIT-6E6459?style=flat-square)](LICENSE)

**English** · [简体中文](docs/README.zh-CN.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md)

</div>

<br />

![Claude Warm Theme Preview — Light Parchment & Dark Charcoal](docs/images/preview-showcase.svg)

---

## Why Warm Parchment?

- **Paper-like Warmth, Zero Glare** — Replaces stark white and harsh true-black with warm parchment (`#F6F3EB`) and matte charcoal (`#252422`), reducing eye fatigue across long agent sessions.
- **Borderless Matte Hierarchy** — Uses ultra-subtle 6%–8.6% hairline borders so panels and composer cards separate by quiet tonal depth rather than noisy lines.
- **Paired Light & Dark Auto-Switch** — Both themes share the single preset label `Warm Parchment`, automatically matching your system or app appearance mode.
- **Low-Saturation Warm Syntax Highlighting** — Custom 18-token Prism palette tuned for readability without overpowering prose; all primary pairings pass **WCAG AA** (`12.43:1` Light / `11.74:1` Dark body contrast).
- **Pure Minimalism** — Zero wallpapers or visual clutter; optional `*Strong` high-contrast tokens are included if you enable Strong Contrast in settings.

---

## Quick Install (Under 15 Seconds)

### Option 1: Ask Your Antigravity Agent to Install It (Easiest)

Copy and paste this prompt directly into **Antigravity Desktop**:

```text
Clone https://github.com/RanchoGao/antigravity-claude-theme into my global Antigravity plugins folder (~/.gemini/config/plugins/warm-parchment-theme), verify it loads, and give me the link to apply the Warm Parchment theme.
```

### Option 2: One-Line Terminal Install (macOS / Linux / Windows)

**macOS / Linux:**

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git ~/.gemini/config/plugins/warm-parchment-theme
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/RanchoGao/antigravity-claude-theme.git "$env:USERPROFILE\.gemini\config\plugins\warm-parchment-theme"
```

### Option 3: Install via Official `agy` CLI

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git /tmp/warm-parchment-theme
agy plugin install /tmp/warm-parchment-theme
```

### Option 4: Manual Download (No Git Needed)

1. Download the latest ZIP from [Releases](https://github.com/RanchoGao/antigravity-claude-theme/releases).
2. Extract it into `~/.gemini/config/plugins/warm-parchment-theme/` (Windows: `%USERPROFILE%\.gemini\config\plugins\warm-parchment-theme\`).

---

## How to Apply

1. Open **Antigravity Desktop** (refresh or restart once if the new plugin does not appear immediately).
2. Go to **Plugins > Installed > Warm Parchment** and click **Apply** under **Themes** — or go directly to **Settings > Appearance > Preset** and choose **`Warm Parchment`**.
3. You can switch back to **`Default`** anytime under **Settings > Appearance > Preset**.

---

## Recommended Settings for the Full Claude Desktop Feel

Color is only half the story. For the authentic editorial reading rhythm, pair this theme with four native Antigravity settings under **Settings (Preferences) > Appearance**:

| Setting | Recommended Value | Why It Matters |
| :--- | :--- | :--- |
| **Font** | **`Inter`** | Removes rounded geometric chrome and pairs cleanly with CJK/Latin mixed text. |
| **Font size** | **`14px`** or **`16px`** | Opens up breathing room on warm paper surfaces. |
| **Conversation width** | **Narrow / Comfortable** *(Advanced Settings)* | Keeps reading lines centered with generous margins, echoing Claude Desktop's editorial column. |
| **Seasonal touches** | **Off** | Preserves a clean, distraction-free workspace. |

---

## Color System

![Claude Warm Color Palette](docs/images/palette-and-syntax.svg)

| Role | Light · Warm Parchment | Dark · Warm Charcoal |
| :--- | :--- | :--- |
| **Canvas** (`background`) | `#F6F3EB` | `#252422` |
| **Sidebar** (`sidebar`) | `#ECE8DC` | `#1E1D1B` |
| **Card / Composer** (`card`) | `#EFECE1` | `#2F2E2B` |
| **Body Text** (`foreground`) | `#322C26` *(12.43:1)* | `#E3E0D6` *(11.74:1)* |
| **Primary Accent** (`primary`) | `#B45637` *(4.78:1 w/ `#FFFDF9`)* | `#D67555` *(5.45:1 w/ `#1B1917`)* |
| **Inline Code** (`codeForeground`) | `#99482C` | `#DF9A7E` |
| **Borders** (`border` / `cardBorder`) | `#2B251F10` / `#2B251F16` | `#ECE9E00F` / `#ECE9E014` |

---

## Plugin Validation

This repository follows the official Antigravity Theme Plugin specification and passes strict validation:

```bash
agy plugin validate --strict .
# skills 0 · agents 0 · rules 0 · hooks 0 · mcpServers 0 · sidecars 0 · themes 2
# ✔ Validation passed
```

---

## Contributing & Feedback

If you enjoy this theme, a **Star** helps more Antigravity users discover it.  
Want a slightly brighter card variant, higher contrast borders, or a custom accent? Feel free to open an [Issue](https://github.com/RanchoGao/antigravity-claude-theme/issues) or submit a PR!

## Disclaimer

This is an independent, community-made UI theme plugin inspired by warm editorial aesthetics. It is **not affiliated with, endorsed by, or officially connected to Anthropic or Google**, and contains no proprietary logos or brand assets.

## License

[MIT](LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
