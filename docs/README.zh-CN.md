<div align="center">

<img src="../assets/logo.svg" alt="Claude Warm 主题图标" width="76" height="76" />

# Claude Warm 主题 · Antigravity 桌面端

**将 Claude 桌面端的温润纸感与克制美学带入 Google Antigravity。**  
内置 **暖羊皮纸（浅色）** 与 **暖炭灰（深色）** 配对双模式，采用去线化柔和层级与 WCAG AA 校验暖调代码高亮。

[![Version](https://img.shields.io/badge/version-1.1.0-B45637?style=flat-square)](https://github.com/RanchoGao/antigravity-claude-theme/releases)
[![Modes](https://img.shields.io/badge/modes-浅色%20%2B%20深色-252422?style=flat-square)](#核心色板)
[![Contrast](https://img.shields.io/badge/contrast-WCAG%20AA-356E4F?style=flat-square)](#核心色板)
[![License](https://img.shields.io/badge/license-MIT-6E6459?style=flat-square)](../LICENSE)

[English](../README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

</div>

<br />

![Claude Warm 主题浅色羊皮纸与深色暖炭灰双版本预览](images/preview-showcase.svg)

---

## 核心特性

- **纸面漫反射质感，久看不累眼**：告别刺眼纯白与压抑死黑，浅色采用温润羊皮纸（`#F6F3EB`），深色采用沉静暖炭灰（`#252422`），适合高强度长对话与代码评审。
- **去线化柔和层级**：将边框透明度克制在 6%～8.6%，弱化生硬线条切割感，靠细腻的表面明度阶梯自然区分侧边栏、主画布与输入框。
- **明暗双版自动配对**：浅色与深色共用预设名 **`Claude Warm`**，随系统或客户端明暗模式自动无缝切换。
- **低饱和暖调代码高亮**：定制全套 18 项 Prism 语法高亮配色，与正文和谐共融不刺眼；正文及核心按钮全部通过 **WCAG AA** 可读性对比度校验（浅色 `12.43:1` / 深色 `11.74:1`）。
- **纯色极简无干扰**：不叠加杂乱壁纸与视觉噪点；如你在客户端开启了高对比度模式（Strong contrast），也已内置配套的 `*Strong` 强化色阶。

---

## 15 秒快速安装

### 方式一：发一句话，让你的 Antigravity 自动安装（最省事）

直接复制下面这句话发给你的 **Antigravity 桌面客户端**：

```text
请把 https://github.com/RanchoGao/antigravity-claude-theme 克隆到我的 Antigravity 全局插件目录（~/.gemini/config/plugins/antigravity-claude-theme），确认加载成功后把应用 Claude Warm 主题的快捷链接发给我。
```

### 方式二：终端一行命令安装

**Windows（PowerShell）：**

```powershell
git clone https://github.com/RanchoGao/antigravity-claude-theme.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-claude-theme"
```

**macOS / Linux：**

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git ~/.gemini/config/plugins/antigravity-claude-theme
```

### 方式三：通过官方 `agy` CLI 安装

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git /tmp/antigravity-claude-theme
agy plugin install /tmp/antigravity-claude-theme
```

### 方式四：无 Git 直接下载压缩包

1. 前往 [Releases](https://github.com/RanchoGao/antigravity-claude-theme/releases) 下载最新 ZIP 压缩包。
2. 解压到全局插件目录：
   - Windows：`%USERPROFILE%\.gemini\config\plugins\antigravity-claude-theme\`
   - macOS / Linux：`~/.gemini/config/plugins/antigravity-claude-theme/`

---

## 如何启用

1. 打开 **Antigravity 桌面客户端**（若刚放入目录暂未刷出，刷新界面或重启客户端一次即可）。
2. 前往 **Plugins > Installed > Claude Warm Theme**，点击 **Themes** 卡片上的 **Apply**；或直接进入 **Settings > Appearance > Preset** 选择 **`Claude Warm`**。
3. 随时可在 **Settings > Appearance > Preset** 一键切回 **`Default`**。

---

## 搭配建议：把 Claude 桌面端手感拉满

配色只是第一步，建议同步在 **Settings（Preferences）> Appearance** 调整这 4 项原生设置，整体观感会再提升一个档次：

| 设置项 | 推荐配置 | 原因 |
| :--- | :--- | :--- |
| **Font（字体）** | **`Inter`** | 去掉 `Google Sans` 的圆润谷歌品牌感，中英混排时与系统黑体最协调 |
| **Font size（字号）** | **`14px`** 或 **`16px`** | 放大一档字号，让暖色纸面和中文字符更舒展清晰 |
| **Conversation width（对话宽度）** | **适度收窄** *（Advanced Settings 内）* | 居中窄栏留白是 Claude 杂志级阅读体验的核心秘密 |
| **Seasonal touches（节日装饰）** | **关闭** | 保持极简纯净、无干扰的沉浸式界面 |

---

## 核心色板

![Claude Warm 明暗色板对照](images/palette-and-syntax.svg)

| 界面位置 | 浅色 · 暖羊皮纸 | 深色 · 暖炭灰 |
| :--- | :--- | :--- |
| **主画布**（`background`） | `#F6F3EB` | `#252422` |
| **左侧栏**（`sidebar`） | `#ECE8DC` | `#1E1D1B` |
| **卡片 / 输入框**（`card`） | `#EFECE1` | `#2F2E2B` |
| **正文文字**（`foreground`） | `#322C26` *（对比度 12.43:1）* | `#E3E0D6` *（对比度 11.74:1）* |
| **陶土橙主强调色**（`primary`） | `#B45637` *（配 `#FFFDF9` 达 4.78:1）* | `#D67555` *（配 `#1B1917` 达 5.45:1）* |
| **行内代码**（`codeForeground`） | `#99482C` | `#DF9A7E` |
| **微弱边框**（`border` / `cardBorder`） | `#2B251F10` / `#2B251F16` | `#ECE9E00F` / `#ECE9E014` |

---

## 欢迎 Star 与反馈

如果这套主题让你的 Antigravity 更好看了，欢迎点一颗 **Star**，让更多同好看到！  
如果你想要亮白卡片变体、更强对比度或其他衍生暖色方案，欢迎提 [Issue](https://github.com/RanchoGao/antigravity-claude-theme/issues) 或 PR。

## 免责声明

本项目为独立的开源社区主题插件，致敬温润的纸感阅读美学，**与 Anthropic 及 Google 无任何官方隶属或背书关系**，且不包含任何受版权保护的品牌标识或受限字体。

## 开源协议

[MIT](../LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
