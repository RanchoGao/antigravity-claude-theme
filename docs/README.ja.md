<div align="center">

<img src="../assets/logo.svg" alt="Claude Warm テーマロゴ" width="76" height="76" />

# Claude Warm テーマ · Antigravity デスクトップ版

**Claude デスクトップのような温かみのある紙面デザインを Google Antigravity に。**  
**ウォームパーチメント（ライト）** と **ウォームチャコール（ダーク）** のペアテーマ。極薄ボーダーのマットな階層表現と WCAG AA 準拠のシンタックスハイライトを備えています。

[![Version](https://img.shields.io/badge/version-1.1.0-B45637?style=flat-square)](https://github.com/RanchoGao/antigravity-claude-theme/releases)
[![Modes](https://img.shields.io/badge/modes-Light%20%2B%20Dark-252422?style=flat-square)](#カラーシステム)
[![Contrast](https://img.shields.io/badge/contrast-WCAG%20AA-356E4F?style=flat-square)](#カラーシステム)
[![License](https://img.shields.io/badge/license-MIT-6E6459?style=flat-square)](../LICENSE)

[English](../README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

</div>

<br />

![Claude Warm テーマプレビュー（ライト＆ダーク）](images/preview-showcase.svg)

---

## 主な特徴

- **目に優しい紙面トーン**：まぶしい純白や重すぎる真っ黒を避け、柔らかな羊皮紙トーン（`#F6F3EB`）と落ち着いた暖色チャコール（`#252422`）で長時間の作業でも疲れにくい設計です。
- **ボーダーレスな階層美**：枠線の透過率を 6%〜8.6% に抑え、硬い罫線ではなく面同士の繊細な明度差でサイドバー・チャット領域・入力欄を自然に分離します。
- **ライト / ダーク自動切替対応**：両モードで共通のプリセット名 **`Claude Warm`** を登録しているため、OS やアプリの外観モードに合わせて自動で切り替わります。
- **低彩度ウォーム・シンタックスハイライト**：18 種類の Prism トークンを独自調整。本文の邪魔をせず高い可読性を確保し、主要テキストはすべて **WCAG AA** 基準をクリアしています（ライト `12.43:1` / ダーク `11.74:1`）。
- **ミニマルで純粋な作業空間**：壁紙や余計な装飾を省いたソリッド構成。高コントラスト設定（Strong contrast）用の `*Strong` トークンも同梱しています。

---

## 15 秒インストール

### 方法 1：Antigravity エージェントにそのまま頼む（いちばん簡単）

以下のプロンプトを **Antigravity デスクトップ** のチャット欄に貼り付けてください：

```text
https://github.com/RanchoGao/antigravity-claude-theme をグローバルプラグインディレクトリ（~/.gemini/config/plugins/antigravity-claude-theme）にクローンして、読み込みを確認したうえで Claude Warm テーマの適用リンクを教えてください。
```

### 方法 2：ターミナルから 1 行で導入

**macOS / Linux:**

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git ~/.gemini/config/plugins/antigravity-claude-theme
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/RanchoGao/antigravity-claude-theme.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-claude-theme"
```

### 方法 3：公式 `agy` CLI を使う

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git /tmp/antigravity-claude-theme
agy plugin install /tmp/antigravity-claude-theme
```

### 方法 4：ZIP を手動配置（Git 不要）

1. [Releases](https://github.com/RanchoGao/antigravity-claude-theme/releases) から最新の ZIP をダウンロードします。
2. `~/.gemini/config/plugins/antigravity-claude-theme/`（Windows の場合は `%USERPROFILE%\.gemini\config\plugins\antigravity-claude-theme\`）に展開します。

---

## 適用手順

1. **Antigravity デスクトップ** を開きます（すぐ表示されない場合は再読み込みまたは再起動してください）。
2. **Plugins > Installed > Claude Warm Theme** を開き、**Themes** カードの **Apply** をクリックします（または **Settings > Appearance > Preset** から **`Claude Warm`** を選択）。
3. いつでも **Settings > Appearance > Preset** から **`Default`** に戻せます。

---

## より Claude 風に仕上げるおすすめ設定

**Settings（Preferences）> Appearance** で以下を合わせると、さらに完成度が高まります：

| 設定項目 | おすすめ値 | 効果 |
| :--- | :--- | :--- |
| **Font** | **`Inter`** | 日本語・英語混在でもクセが少なく、落ち着いたインターフェースに整います |
| **Font size** | **`14px`** または **`16px`** | 暖色の背景にゆとりを生み、長文の読みやすさを高めます |
| **Conversation width** | **やや狭めに調整** *（Advanced Settings）* | 中央に余白ある読みやすいカラム幅を再現できます |
| **Seasonal touches** | **オフ** | ミニマルで集中しやすい画面を保てます |

---

## カラーシステム

![Claude Warm カラーパレット](images/palette-and-syntax.svg)

| 要素 | ライト · Warm Parchment | ダーク · Warm Charcoal |
| :--- | :--- | :--- |
| **背景** (`background`) | `#F6F3EB` | `#252422` |
| **サイドバー** (`sidebar`) | `#ECE8DC` | `#1E1D1B` |
| **カード / 入力欄** (`card`) | `#EFECE1` | `#2F2E2B` |
| **本文テキスト** (`foreground`) | `#322C26` *(12.43:1)* | `#E3E0D6` *(11.74:1)* |
| **アクセント** (`primary`) | `#B45637` *(4.78:1)* | `#D67555` *(5.45:1)* |
| **インラインコード** (`codeForeground`) | `#99482C` | `#DF9A7E` |
| **極薄ボーダー** (`border` / `cardBorder`) | `#2B251F10` / `#2B251F16` | `#ECE9E00F` / `#ECE9E014` |

---

## 免責事項・ライセンス

本プラグインはコミュニティによる非公式の UI テーマであり、**Anthropic 社および Google 社とは一切関係ありません**。独自のロゴ・配色のみで構成されています。

[MIT](../LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
