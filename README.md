---
title: sketch-screen 製作筆記：字體與手繪風格實驗
created: 2026-12-01
updated: 2026-12-01
tags:
  - sketch-screen
  - typography
  - personal-brand
  - experiment
repo: https://github.com/Ren4ren/sketch-screen
---

# sketch-screen 製作筆記：字體與手繪風格實驗

- **GitHub Repo**：[Ren4ren/sketch-screen](https://github.com/Ren4ren/sketch-screen)
- **個人品牌定位**：左右腦並用的科技藝術家（Left- & Right-Brain Creative Technologist）
- **氣質目標**：出塵、安靜、擺脫遊戲與影視娛樂感
- **第一階段收錄作品**：
  1. [Red Flags Dating](https://github.com/Ren4ren/red-flags-game)
  2. [Slow-n-Stick](https://github.com/Ren4ren/slow-n-stick)
- **參考調性網站**：[Walton Family Foundation — Opportunity](https://opportunity.waltonfamilyfoundation.org/)

---

### Where It All Began

![手繪 Firefox 與 Amazon 介面，紙面下方寫著 Firefox + Amazon](assets/original-sketch.jpg)

*Firefox + Amazon — circa 2010–2012, United Kingdom (estimated).*

A hand-drawn browser interface, probably from my time studying in the UK. Rediscovered in December 2026, it became the starting point for sketch-screen — a small experiment in bringing the subtle imperfections of human handwriting and drawing into digital interfaces through code.

## 研究與原型

[HTML Preview](https://htmlpreview.github.io/?https://github.com/Ren4ren/sketch-screen/blob/main/index.html) 使用概念圖與 HTML 疊字。

- [原始手稿分析](docs/original-sketch-analysis.md)
- [手寫文字微加工規格](docs/handwriting-spec.md)
- [手繪 UI 幾何規格](docs/handdrawn-ui-spec.md)
- [原型開發筆記](docs/development-notes.md)

這是為個人品牌網站開始的小型視覺實驗，探索如何用細微的不規則性保留手寫與手繪的質感。[Slow-n-Stick](https://github.com/Ren4ren/slow-n-stick) 則以 Bionic Reading、良性摩擦、Emoji 替代、詞序異常和動態排版探索閱讀中的停頓。兩個獨立專案都在探索有意識設計的不完美（Intentional Imperfection）。對記憶、注意力或親切感的影響仍待驗證。

---

## 一、配色方案（宣紙 × 深炭墨 × 青瓷）

| 用途 | 色碼 | 說明 |
|---|---|---|
| 主背景（暖調宣紙白） | `#F3F0E8` / `#F4F1EA` | 比純白柔和，帶紙張與空氣感 |
| 次要底色（淡石灰） | `#EBE8E1` / `#EAE5DA` | 輕微區分區塊層次，不靠陰影 |
| 主文字（深炭墨） | `#1B1C19` / `#1E1F1C` | 避免死黑刺眼 |
| 次要文字（霧岩灰） | `#56544E` | 副標與註解 |
| 唯一點綴色（青瓷灰綠） | `#3C5A50` | 像印章或礦物顏料，克制出現 |

---

## 二、手繪視覺拆解（從 `Firefox + Amazon` 手稿歸納）

單靠 `rough.js` 等演算法模擬的線條抖動容易顯得「均勻且機械」，真正讓手稿活起來的五個關鍵是：

1. **粗細懸殊的筆觸**：外框與卡片用粗麥克筆，內部細節與紋理用細筆。
2. **程度不一的圓角**：麥克筆／筆刷繪製幾乎沒有銳利 90° 直角，全是不同弧度的圓角。
3. **略帶不規則四邊形**：搜尋框與視窗不會完全等距平行，帶有機歪斜。
4. **實心塗黑與斜線陰影（Hatching）**：實心黑塊與交叉排線提供墨水重量與立體感。
5. **實作結論**：與其用程式碼硬假裝手繪外框，不如直接以手繪／概念原圖透過 `mix-blend-mode: multiply` 融進宣紙底色，再疊上可點擊區域與清楚文字。

---

## 三、字體測試與候選紀錄

### 1. 付費風格基準（justfont，氣質接近但授權費用高）
- 粉筆體：https://justfont.com/chalkdayfont/
- 字先體：https://justfont.com/tsuhsianti/
- 粒線體：https://justfont.com/lihsianti/

### 2. 已實測之開源／免費字體

| 字體名稱 | 來源 | 實測結論 | 狀態 |
|---|---|---|---|
| **昭源環方（Chiron GoRound TC）** | [chiron-go-round-tc](https://github.com/chiron-fonts/chiron-go-round-tc) | 圓角筆劃與麥克筆外框契合、識別度高，且支援 **Variable Font（可變字重）**，最適合搭配手寫微加工 | **目前首選** |
| **芫荽體（Iansui）** | Google Fonts（SIL OFL） | 識別度高、載入最快，但偏工整硬筆體，不像隨性手寫 | 保留（適合正文） |
| **星光小熊貓體（StarPandaKidsFonts）** | [StarPandaKidsFonts](https://github.com/cyberinkflow/StarPandaKidsFonts/) | 縮小識別度不如前兩者；若只用於較大字級勉強可用 | 觀察中 |
| **辰宇落雁體 Thin** | [chenyuluoyan_thin](https://github.com/Chenyu-otf/chenyuluoyan_thin) | 螢幕縮小後識別度最低 | **已出局** |

### 3. 僅紀錄、尚未實測
- **內海字體（Naikai Font）**：https://github.com/max32002/naikaifont
- **清松手寫體（JasonHandwriting）**：https://github.com/jasonhandwriting/JasonHandwriting

---

## 四、程式化「手寫習慣微加工」實驗（可延伸至 `Slow-n-Stick`）

核心想法：與其花大錢買手寫字型，不如拿高識別度的開源字體（如 `Chiron GoRound TC Variable`），用輕量 JS + CSS 模擬人類書寫的細微慣性，在不破壞可讀性的前提下做出「人手溫度」。

### 六種人手書寫微習慣
1. **基線微飄（Baseline Drift）**：跟著手腕移動緩慢連續起伏（用 `Math.sin` 波浪，不是單字亂跳）。
2. **起筆重、句尾收輕**：段落首字放大約 8–10% 且字重較沉；句尾字微縮、字重變細、墨色略淡。
3. **出墨不均（Ink Density）**：`opacity: 0.84～1.0` 微調，完全不傷識別度卻最有紙上墨跡感。
4. **微傾角（Micro-Tilt）**：控制在 `±1.2°` 以內（超過 `3°` 會顯得凌亂或過度可愛）。
5. **依筆畫多寡微調字距與大小**（待後續實驗）。
6. **標點符號緊貼前字右下角**：逗號、句號微收左距並略下移。

### 目前原型（`index.html`）實作參數
- 採用克制組合：**平滑正弦波基線（`±1.15px`）＋ 墨色濃淡（`0.84–1.0`）＋ `±1.15°` 微傾 ＋ 起筆字重 `490`／句尾字重 `320` ＋ 標點收緊**。
- 使用固定種子偽隨機（deterministic noise），確保重新整理版面穩定不亂跳。

---

## 五、參考素材與生圖 Prompt 留底

- **原始手稿照片**：[original-sketch.jpg](assets/original-sketch.jpg)
- **既有手繪參考檔**：[reference-firefox-sketch.jpg](assets/reference-firefox-sketch.jpg)
- **原型使用的概念視覺圖**：[concept-sketch.jpg](assets/concept-sketch.jpg)
- **保底極簡美術館風草稿**：`drafts/quiet-gallery-v1.html`

### 給生圖模型（ChatGPT 等）用的英文 Prompt
> Based on the exact hand-drawn black felt-tip marker and fine-liner pen style of my sketch, draw an upright 16:9 personal lab website inside a hand-drawn Firefox-style browser window on warm off-white paper (#F4F1EA). Keep imperfect organic quadrilateral shapes, soft rounded marker corners (no sharp 90° angles), thick marker borders vs. thin inner lines, solid black marker fills, cross-hatching shading, and one restrained celadon green (#3C5A50) accent. Top tabs: "Ren4ren", "Red Flags Dating", "Prompts". Address bar: "ren4ren.github.io". Inside: airy editorial layout with title "Ren4ren — Left & Right Brain Lab" and two hand-drawn project cards: "Red Flags Dating" (branching path & tiny flag doodle) and "Prompts" (stacked index cards doodle).

---

## 六、下一步待辦
- [ ] 對照 ChatGPT 產出的手繪概念圖，定案最終主視覺
- [ ] 後續更新概念圖分頁及卡片內的舊字樣 `Prompts`。上方生圖 Prompt 保留原始紀錄。
- [ ] 視需要開啟 GitHub Pages 讓原型可線上檢視
- [ ] 視需要將「手寫習慣微加工」抽成獨立模組或收進 [Ren4ren/slow-n-stick](https://github.com/Ren4ren/slow-n-stick)
