<div align="center">

<img src="../assets/logo.svg" alt="Claude Warm 테마 로고" width="76" height="76" />

# Claude Warm 테마 · Antigravity 데스크톱

**Claude 데스크톱 특유의 따뜻하고 차분한 종이 질감을 Google Antigravity에 그대로 담았습니다.**  
**웜 파치먼트(라이트)** 와 **웜 차콜(다크)** 페어링 모드, 경계선을 최소화한 매트 레이어, WCAG AA 인증 코드 하이라이팅을 제공합니다.

[![Version](https://img.shields.io/badge/version-1.1.0-B45637?style=flat-square)](https://github.com/RanchoGao/antigravity-claude-theme/releases)
[![Modes](https://img.shields.io/badge/modes-Light%20%2B%20Dark-252422?style=flat-square)](#컬러-시스템)
[![Contrast](https://img.shields.io/badge/contrast-WCAG%20AA-356E4F?style=flat-square)](#컬러-시스템)
[![License](https://img.shields.io/badge/license-MIT-6E6459?style=flat-square)](../LICENSE)

[English](../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

</div>

<br />

![Claude Warm 테마 미리보기 — 라이트 및 다크 모드](images/preview-showcase.svg)

---

## 주요 특징

- **눈이 편안한 매트 페이퍼 톤**: 눈부신 순백과 답답한 순흑 대신 따뜻한 양피지(`#F6F3EB`)와 차분한 웜 차콜(`#252422`)을 사용해 장시간 작업에도 눈의 피로를 줄입니다.
- **경계선을 줄인 부드러운 계층 구조**: 6%–8.6%의 미세한 투명 테두리를 적용해 선이 아닌 표면 명도 차이만으로 사이드바·대화창·입력창을 자연스럽게 구분합니다.
- **라이트 / 다크 자동 페어링**: 두 모드 모두 **`Claude Warm`** 프리셋 이름으로 등록되어 시스템 또는 앱의 테마 전환에 맞춰 자동으로 바뀝니다.
- **저채도 웜 톤 코드 하이라이팅**: 18개 Prism 문법 토큰을 조화롭게 설계했으며, 본문 및 주요 버튼 모두 **WCAG AA** 명암비 기준을 충족합니다(라이트 `12.43:1` / 다크 `11.74:1`).
- **미니멀 솔리드 구성**: 불필요한 배경 이미지 없이 깔끔하며, 고대비 모드(Strong contrast) 사용자를 위한 `*Strong` 토큰도 함께 포함되어 있습니다.

---

## 15초 빠른 설치

### 방법 1: Antigravity 에이전트에게 바로 설치 요청 (가장 간편)

아래 프롬프트를 **Antigravity 데스크톱** 채팅창에 그대로 붙여 넣으세요:

```text
https://github.com/RanchoGao/antigravity-claude-theme 저장소를 내 Antigravity 전역 플러그인 폴더(~/.gemini/config/plugins/antigravity-claude-theme)에 클론하고, 정상 로드를 확인한 뒤 Claude Warm 테마를 적용할 수 있는 링크를 알려줘.
```

### 방법 2: 터미널 한 줄 설치

**macOS / Linux:**

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git ~/.gemini/config/plugins/antigravity-claude-theme
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/RanchoGao/antigravity-claude-theme.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-claude-theme"
```

### 방법 3: 공식 `agy` CLI로 설치

```bash
git clone https://github.com/RanchoGao/antigravity-claude-theme.git /tmp/antigravity-claude-theme
agy plugin install /tmp/antigravity-claude-theme
```

### 방법 4: ZIP 수동 설치 (Git 불필요)

1. [Releases](https://github.com/RanchoGao/antigravity-claude-theme/releases)에서 최신 ZIP 파일을 내려받습니다.
2. `~/.gemini/config/plugins/antigravity-claude-theme/` (Windows: `%USERPROFILE%\.gemini\config\plugins\antigravity-claude-theme\`) 경로에 압축을 풉니다.

---

## 테마 적용 방법

1. **Antigravity 데스크톱**을 엽니다(새 플러그인이 바로 보이지 않으면 새로고침하거나 앱을 한 번 재시작하세요).
2. **Plugins > Installed > Claude Warm Theme**의 **Themes** 카드에서 **Apply**를 누르거나, **Settings > Appearance > Preset**에서 **`Claude Warm`**을 선택합니다.
3. 언제든 **Settings > Appearance > Preset**에서 **`Default`**로 되돌릴 수 있습니다.

---

## Claude 데스크톱 감성을 완성하는 추천 설정

**Settings(Preferences) > Appearance**에서 아래 4가지를 함께 맞추면 훨씬 자연스럽습니다:

| 설정 항목 | 추천 값 | 이유 |
| :--- | :--- | :--- |
| **Font** | **`Inter`** | 한영 혼용 환경에서도 깔끔하고 중립적인 UI 균형을 유지합니다 |
| **Font size** | **`14px`** 또는 **`16px`** | 따뜻한 배경 위에서 글자가 답답하지 않고 여유롭게 읽힙니다 |
| **Conversation width** | **적당히 좁게 조정** *(Advanced Settings)* | 중앙 정렬 여백을 살려 Claude 특유의 에디토리얼 읽기 리듬을 구현합니다 |
| **Seasonal touches** | **끄기** | 방해 요소 없는 미니멀한 작업 환경을 유지합니다 |

---

## 컬러 시스템

![Claude Warm 컬러 팔레트](images/palette-and-syntax.svg)

| 역할 | 라이트 · Warm Parchment | 다크 · Warm Charcoal |
| :--- | :--- | :--- |
| **배경** (`background`) | `#F6F3EB` | `#252422` |
| **사이드바** (`sidebar`) | `#ECE8DC` | `#1E1D1B` |
| **카드 / 입력창** (`card`) | `#EFECE1` | `#2F2E2B` |
| **본문 텍스트** (`foreground`) | `#322C26` *(12.43:1)* | `#E3E0D6` *(11.74:1)* |
| **포인트 컬러** (`primary`) | `#B45637` *(4.78:1)* | `#D67555` *(5.45:1)* |
| **인라인 코드** (`codeForeground`) | `#99482C` | `#DF9A7E` |
| **미세 테두리** (`border` / `cardBorder`) | `#2B251F10` / `#2B251F16` | `#ECE9E00F` / `#ECE9E014` |

---

## 안내 및 라이선스

본 프로젝트는 커뮤니티가 제작한 비공식 UI 테마 플러그인이며, **Anthropic 또는 Google과 어떠한 공식 제휴·승인 관계도 없습니다**.

[MIT](../LICENSE) © 2026 [RanchoGao](https://github.com/RanchoGao)
