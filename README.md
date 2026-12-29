# m3-canonical-layouts

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

這是一份整理自 Google 官方 **Material Design 3 — Canonical Layouts（經典自適應版面範例）**（`m3.material.io/foundations/layout/canonical-examples/overview`、`window-size-classes`、`pane-layouts`）與 Android Jetpack Compose Material 3 Adaptive 文件的 AI Agent Skill，專門用來協助設計、實作與審查跨手機、摺疊機、平板與桌面的自適應多窗格版面。

> **定位與分工：** 本 Skill 專注於**巨觀版面結構、斷點（Window Size Classes）、多窗格幾何與自適應導覽**。若同時需要視覺風格、配色系統或非 Material 的網頁美術方向，建議搭配對應的視覺設計 Skill 一起使用。

### 收錄內容

```text
m3-canonical-layouts/
├── SKILL.md                          # 核心工作流程、三種經典版面選型矩陣、斷點與導覽規則、設計審查檢核表
└── references/
    ├── canonical-patterns.md         # List-Detail、Feed、Supporting Pane 跨斷點細節、Pane 類型、Drag Handle 無障礙與摺疊機轉軸規範
    └── implementation.md             # Jetpack Compose Material 3 Adaptive 官方 API 與 Web CSS 結構對照表
```

### 核心重點
- **三種經典版面選型（Pattern Selection）**：
  - **List-Detail（清單－詳情）**：適用於父子／項目瀏覽關係（信箱、聊天、檔案總管、設定）；Compact 單窗格切換，Expanded+ 左右雙窗格（Large+ 可擴充第 3 窗格）。
  - **Feed（動態牆／格狀瀏覽）**：適用於探索與卡片瀏覽（新聞、相簿、商品牆）；Compact 單欄滿寬堆疊，Medium+ 擴展為多欄彈性格線並支援重點卡片跨欄。
  - **Supporting Pane（主畫面＋輔助面板）**：適用於輔助資訊**僅在搭配主內容時有意義**的場景（文件編輯＋留言/大綱、影片＋待播清單、畫布＋檢視器）；Compact/Medium 置於下方（常用 Bottom Sheet），Expanded+ 固定側欄（`360dp` / `412dp`）。
- **以視窗尺寸驅動適配（Window Size Classes）**：
  - **寬度 5 級斷點**：Compact（`<600dp`）、Medium（`600–839dp`）、Expanded（`840–1199dp`）、Large（`1200–1599dp`）、Extra-large（`>=1600dp`），對應切換 Bottom Navigation Bar → Navigation Rail → Expanded Rail / Drawer。
  - **高度 3 級斷點**：Compact（`<480dp`）、Medium（`480–899dp`）、Expanded（`>=900dp`），確保橫向手機或短分割視窗下垂直 chrome 不會擠壓內容。
- **嚴格對應官方幾何與互動規則**：
  - 邊距（Compact `16dp`、Medium+ `24dp`）、窗格間距 Spacer（`24dp`）、固定窗格與吸附寬度（Expanded `360dp`、Large+ `412dp`），且每個版面必含至少一個 Flexible Pane。
  - 縮放狀態保留（2 窗格縮為 1 窗格時保留目前 Detail/Focus 畫面）與單點替代 Drag Handle（點按／雙擊／長按即可切換吸附狀態）。
  - 摺疊機轉軸（Hinge）避讓與 Book／Tabletop 姿態對齊。

### 安裝方式

#### 使用 Skills CLI
```bash
npx skills add mila8584/m3-canonical-layouts
```

#### 手動安裝
將 `SKILL.md` 與 `references/` 複製到您的 AI Agent Skills 目錄：

- **Antigravity（全域）**：`~/.gemini/config/skills/m3-canonical-layouts/`
- **Claude Code（全域）**：`~/.claude/skills/m3-canonical-layouts/`
- **專案專屬**：`.agents/skills/m3-canonical-layouts/`

---

## English

An AI Agent Skill distilling Google's **Material Design 3 — Canonical Layouts** (`m3.material.io/foundations/layout/canonical-examples/overview`, `window-size-classes`, `pane-layouts`) and Jetpack Compose Material 3 Adaptive guidelines for designing, building, and auditing responsive multi-pane layouts across phones, foldables, tablets, and desktops.

> **Scope split:** This skill governs **macro-layout structure, window size classes, multi-pane geometry, and adaptive navigation**. Pair it with a styling or design-system skill when you also need color tokens, typography scales, or non-Material web art direction.

### What's Included

```text
m3-canonical-layouts/
├── SKILL.md                          # Core workflow, canonical pattern selection matrix, breakpoints, and audit checklist
└── references/
    ├── canonical-patterns.md         # List-Detail, Feed, and Supporting Pane breakpoint specs, pane taxonomy, drag handles, and foldables
    └── implementation.md             # Jetpack Compose M3 Adaptive APIs + Web CSS structural equivalents
```

### Highlights
- **Canonical pattern selection**:
  - **List-Detail** for parent-child collections (inbox + message, chat, file browser): single pane on Compact, side-by-side 2-pane on Expanded+ (optional 3rd extra pane on Large+).
  - **Feed** for discovery and browsing (news, galleries, catalogs): single-column stack on Compact expanding to multi-column responsive grids with featured spans on Medium+.
  - **Supporting Pane** for primary focus + contextual companion content meaningful only alongside the primary pane (editor + comments, player + queue): bottom sheet/below stack on Compact/Medium, fixed side pane (`360dp` / `412dp`) on Expanded+.
- **Window-driven breakpoints & adaptive navigation**:
  - Width classes (`<600`, `600–839`, `840–1199`, `1200–1599`, `>=1600dp`) driving Navigation Bar → Navigation Rail → Expanded Rail / Drawer transitions.
  - Height classes (`<480`, `480–899`, `>=900dp`) protecting vertical content space on landscape phones and short split windows.
- **Official M3 geometry & posture rules**:
  - Margins (`16dp` Compact / `24dp` Medium+), `24dp` inter-pane spacers, `360dp` (Expanded) / `412dp` (Large+) fixed & snap pane widths, and at least one flexible pane per layout.
  - State continuity on 2-pane → 1-pane shrink, single-pointer accessible drag handles, and foldable hinge alignment for book and tabletop postures.

### Installation

#### Via Skills CLI
```bash
npx skills add mila8584/m3-canonical-layouts
```

#### Manual Installation
Copy `SKILL.md` and `references/` into your agent's skills directory:

- **Antigravity (Global):** `~/.gemini/config/skills/m3-canonical-layouts/`
- **Claude Code (Global):** `~/.claude/skills/m3-canonical-layouts/`
- **Project-local:** `.agents/skills/m3-canonical-layouts/`

## Provenance

Content is distilled from Google's official Material Design 3 Layout documentation (`canonical-examples`, `window-size-classes`, `pane-layouts`, `parts-of-layout`) and Android Developers Jetpack Compose Material 3 Adaptive guides. Material Design and Android are trademarks of Google LLC. This repository is an independent agent-skill reference and is not affiliated with Google.
