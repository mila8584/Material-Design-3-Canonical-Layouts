# Material Design 3 — Canonical Layouts

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

這是一份**非官方、由社群獨立整理**的 AI Agent Skill，參考整理自 [Google 官方 Material Design 3 — Canonical Layouts（經典自適應版面範例）](https://m3.material.io/foundations/layout/canonical-examples/overview)（涵蓋 `window-size-classes`、`pane-layouts`、`parts-of-layout` 與 [Android Developers Jetpack Compose Material 3 Adaptive](https://developer.android.com/develop/ui/compose/layouts/adaptive) 指南）。當您用 AI 設計 Android / 跨平台 App、規劃多窗格桌面與平板介面，或審查響應式版面斷點時，它能讓 Agent 直接依循 M3 的版面架構與幾何規格工作，而不是把手機畫面硬拉寬成大螢幕。

> **定位與分工：** 本 Skill 專注於**巨觀版面結構、Window Size Classes 斷點、多窗格幾何（Panes / Spacers / Drag Handles）、摺疊機適配與自適應導覽**。若同時需要視覺風格、品牌配色或非 Material 的網頁美術方向，建議搭配對應的視覺設計 Skill 一起使用。

> **聲明：** 本專案為獨立整理之參考用 Skill 與原創線框示意圖，**並非 Google LLC 官方出品，亦無任何關聯或背書**。Material Design、Android 與 Jetpack Compose 皆為 Google LLC 之註冊商標；完整權威規範請以 [Material Design 3 官方文件](https://m3.material.io/foundations/layout/canonical-examples/overview) 為準。本儲存庫之原創內容採 [MIT License](./LICENSE) 釋出。

---

### 為什麼需要這份 Skill？

多數 AI 在實作「自適應／多窗格版面」時，常把手機單欄直接拉寬撐滿桌面、混淆「List-Detail」與「Supporting Pane」的語意，或在視窗縮窄時把使用者踢回列表而遺失狀態。這份 Skill 把 Material Design 3 版面基礎拆成 **5 步驟設計工作流 + 可逐項核對的 Layout Audit 檢核表**，讓 AI 每次設計或審查都對齊同一套標準：

1. **選擇正確的 Canonical Pattern**：依資訊關係區分 **List-Detail**、**Feed** 或 **Supporting Pane**。
2. **映射 Window Size Classes**：以可用視窗寬度（5 級）與高度（3 級）驅動斷點，而非寫死裝置類型。
3. **配置導覽與窗格幾何**：依斷點切換導覽元件（Bar → Rail → Expanded Rail / Drawer），套用官方邊距（`16dp` / `24dp`）、`24dp` Spacer 與固定窗格寬度（`360dp` / `412dp`）。
4. **套用版面細節與摺疊機規範**：載入 [`references/canonical-patterns.md`](./references/canonical-patterns.md)，確保縮放狀態延續、無障礙 Drag Handle 與轉軸避讓。
5. **執行 Layout Audit**：輸出前逐項核對所有斷點、窗格、返回行為與低高度安全區。

---

### 核心概念示意圖

#### 1. 三大經典自適應版面（List-Detail × Feed × Supporting Pane）

Material Design 3 將跨裝置常見畫面歸納為三種經典結構，並用清晰的語意界線決定選型：
- **List-Detail（清單－詳情）**：呈現父子／同級集合瀏覽關係（如信箱、聊天、檔案總管）；Compact 單窗格切換，Expanded+ 雙窗格並排（Large+ 可擴充第 3 窗格）。
- **Feed（動態牆／格狀瀏覽）**：呈現可快速掃描的探索型卡片（如新聞、相簿、商品牆）；由單欄堆疊擴展為多欄彈性格線，並支援重點卡片跨欄（Span）。
- **Supporting Pane（主畫面＋輔助面板）**：次要內容**僅在搭配主畫面時才有意義**（如文件＋留言/大綱、影片＋待播清單）；Compact/Medium 常以 Bottom Sheet 置於下方，Expanded+ 轉為 `360dp` / `412dp` 固定側欄。

![Material Design 3 三大經典自適應版面示意圖](./assets/canonical-patterns.svg)

---

#### 2. Window Size Classes 斷點 × 自適應導覽演進

在平板多工、桌面自由縮放與摺疊機展開環境下，版面必須由**可用視窗尺寸（dp）**驅動，而非判斷硬體機型：
- **寬度 5 級斷點**：`Compact (<600dp)`、`Medium (600–839dp)`、`Expanded (840–1199dp)`、`Large (1200–1599dp)`、`Extra-large (>=1600dp)`，讓導覽元件自然從 **Navigation Bar** → **Navigation Rail** → **Expanded Rail / Drawer** 演進。
- **高度 3 級斷點**：`Compact (<480dp)`、`Medium (480–899dp)`、`Expanded (>=900dp)`，在橫向手機或短分割視窗時自動收斂頂部與底部垂直空間。

![Window Size Classes 寬高斷點與導覽切換示意圖](./assets/window-size-classes.svg)

---

#### 3. 多窗格幾何規格 × 互動縮放與狀態延續（Pane Anatomy & Resizing）

- **必備至少 1 個 Flexible Pane**：每個多窗格版面都須有彈性窗格吸收剩餘寬度；固定窗格預設為 `360dp`（Expanded）或 `412dp`（Large+），這兩組數值同時也是可調窗格的推薦吸附寬度。
- **無障礙 Drag Handle**：嵌於 `24dp` Spacer 內的拖曳手把不可只依賴拖曳手勢，必須提供單點替代操作（點擊／雙擊／長按）來循環切換吸附寬度或收合狀態。
- **縮放狀態延續**：由 2 窗格縮窄為 1 窗格時，保留目前閱讀中的 **Detail / Focus 窗格**，不將使用者強制重置回清單。

![多窗格幾何規格、Drag Handle 與縮放狀態延續示意圖](./assets/pane-anatomy-resizing.svg)

---

#### 4. 摺疊機轉軸避讓 × 雙姿態適配（Book & Tabletop Postures）

摺疊裝置的實體轉軸（Fold / Hinge）是天然的窗格分隔線：
- **Book Posture（垂直轉軸）**：左右半螢幕自然對應 **List-Detail** 或 **Supporting Pane**，將 Spacer 對齊轉軸，避免互動按鈕或卡片被摺痕切斷。
- **Tabletop Posture（水平轉軸）**：上半螢幕專注顯示主內容（影音、畫布、簡報），下半螢幕承載播放控制、留言或待播清單。

![摺疊機 Book 與 Tabletop 雙姿態轉軸避讓示意圖](./assets/foldable-postures.svg)

| 視窗寬度斷點 | 寬度範圍 | 預設邊距 | 預設窗格數 | 固定欄預設寬度 | 主要導覽元件 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Compact** | `< 600dp` | `16dp` | `1` | — | Navigation Bar（底部 3–5 項） |
| **Medium** | `600 – 839dp` | `24dp` | `1`（密集可 `2`） | — | Navigation Rail（前導 3–7 項） |
| **Expanded** | `840 – 1199dp` | `24dp` | `2`（`24dp` Spacer） | `360dp` | Navigation Rail / Drawer |
| **Large** | `1200 – 1599dp` | `24dp` | `2 – 3` | `412dp` | Expanded Navigation Rail / Drawer |
| **Extra-large** | `>= 1600dp` | `24dp` | `2 – 3` | `412dp` | Expanded Navigation Rail / Drawer |

---

### 檔案結構

```text
m3-canonical-layouts/
├── SKILL.md                          # 核心 5 步驟工作流、選型矩陣、斷點規則與 Layout Audit 檢核表
├── LICENSE                           # MIT License
├── assets/
│   ├── canonical-patterns.svg        # List-Detail、Feed、Supporting Pane 三大經典版面與選型界線示意圖
│   ├── window-size-classes.svg       # 5 級寬度斷點、3 級高度斷點與自適應導覽演進示意圖
│   ├── pane-anatomy-resizing.svg     # 邊距、24dp Spacer、360/412dp 固定欄、Drag Handle 與縮放狀態延續示意圖
│   └── foldable-postures.svg         # 摺疊機 Book / Tabletop 雙姿態與轉軸避讓示意圖
└── references/
    ├── canonical-patterns.md         # 三大版面跨斷點細則、Pane 分類、無障礙拖曳與摺疊機詳解（按需載入）
    └── implementation.md             # Jetpack Compose Material 3 Adaptive API 與 Web CSS 結構對照表
```

---

### 安裝與使用方式

#### 使用 Skills CLI
```bash
npx skills add mila8584/Material-Design-3-Canonical-Layouts
```

#### 手動安裝
將 `SKILL.md` 與 `references/` 複製到您的 AI Agent Skills 目錄：

- **Antigravity（全域）**：`~/.gemini/config/skills/m3-canonical-layouts/`
- **Claude Code（全域）**：`~/.claude/skills/m3-canonical-layouts/`
- **專案專屬**：`.agents/skills/m3-canonical-layouts/`

#### 常見用法範例
- 「幫我用 `m3-canonical-layouts` 規劃這個信箱 App 在手機、摺疊機與平板上的 List-Detail 雙窗格結構」
- 「幫我審查這個頁面的多窗格斷點、Drag Handle 無障礙操作與縮放狀態保留是否符合 M3 規範」
- 「用 Jetpack Compose Material 3 Adaptive 實作一個 Supporting Pane 文件編輯器＋留言側欄」

---

## English

An **unofficial, independent** AI Agent Skill distilling [Google's Material Design 3 — Canonical Layouts](https://m3.material.io/foundations/layout/canonical-examples/overview) (`window-size-classes`, `pane-layouts`, `parts-of-layout`) and [Jetpack Compose Material 3 Adaptive](https://developer.android.com/develop/ui/compose/layouts/adaptive) documentation. It equips coding and design agents with a repeatable **5-step adaptive layout workflow** and an exhaustive **Layout Audit checklist** for phones, foldables, tablets, and desktops.

> **Scope split:** This skill governs **macro-layout structure, window size classes, multi-pane geometry, foldable posture handling, and adaptive navigation**. Pair with a styling or design-system skill when you also need color tokens, typography scales, or non-Material web art direction.

### Core Principles at a Glance

1. **Canonical Pattern Selection** — Choose **List-Detail** for parent-child collections, **Feed** for scannable multi-column discovery grids, and **Supporting Pane** strictly when secondary content is only meaningful alongside a primary focus workspace (see [Canonical Patterns diagram](#1-三大經典自適應版面list-detail--feed--supporting-pane)).
2. **Window-Driven Breakpoints & Navigation** — Drive layout transitions from 5 width classes (`<600`, `600–839`, `840–1199`, `1200–1599`, `>=1600dp`) and 3 height classes (`<480`, `480–899`, `>=900dp`), smoothly evolving Navigation Bar → Navigation Rail → Expanded Rail / Drawer (see [Window Size Classes diagram](#2-window-size-classes-斷點--自適應導覽演進)).
3. **Multi-Pane Geometry & Continuity** — Keep at least one flexible pane per layout, pair `16dp`/`24dp` margins with `24dp` inter-pane spacers and `360dp`/`412dp` fixed & snap pane widths, provide single-pointer accessible drag handles, and preserve the active detail/focus pane when shrinking from 2 panes to 1 (see [Pane Anatomy diagram](#3-多窗格幾何規格--互動縮放與狀態延續pane-anatomy--resizing)).
4. **Foldable Hinge & Posture Awareness** — Align pane boundaries to physical folds in **Book** (vertical hinge) and **Tabletop** (horizontal hinge) postures so interactive controls and focal content never straddle a hinge or cutout (see [Foldable Postures diagram](#4-摺疊機轉軸避讓--雙姿態適配book--tabletop-postures)).

### Installation

```bash
npx skills add mila8584/Material-Design-3-Canonical-Layouts
```

Or copy `SKILL.md` and `references/` manually into:
- **Antigravity (Global):** `~/.gemini/config/skills/m3-canonical-layouts/`
- **Claude Code (Global):** `~/.claude/skills/m3-canonical-layouts/`
- **Project-local:** `.agents/skills/m3-canonical-layouts/`

## Provenance & License

Content is an independent distillation based on [Google's Material Design 3 Layout documentation](https://m3.material.io/foundations/layout/canonical-examples/overview) (`canonical-examples`, `window-size-classes`, `pane-layouts`, `parts-of-layout`) and Android Developers Jetpack Compose Material 3 Adaptive guides, accompanied by original wireframe SVG diagrams. Material Design, Android, and Jetpack Compose are trademarks of Google LLC. This repository is an unofficial community agent-skill reference and is not affiliated with or endorsed by Google LLC.

Original skill files, documentation, and SVG diagrams in this repository are released under the [MIT License](./LICENSE).
