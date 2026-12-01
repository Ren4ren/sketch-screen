# 手寫文字微加工規格

用具有連續性的細微變化，模擬手腕移動、筆壓與出墨的節奏。以安靜、克制、易讀為目標。

| 特徵 | 初始做法 |
| --- | --- |
| Baseline Drift | 低頻正弦波或平滑雜訊，振幅 ±0.045em。依字級與實際換行調整，讓基線緩慢起伏。 |
| Pressure Envelope | 可選的平滑曲線。試驗起筆較重、收筆較輕，透過字重、大小與墨色表現。 |
| Ink Density | 固定種子的透明度變化，初始範圍 0.87–1.0。透明度影響整體墨色，筆畫內部墨跡需另行模擬。驗證文字對比。 |
| Micro-Tilt | 低頻連續變化搭配微量亂數，初始 ±1.2°，預設上限 ±2°。 |
| Glyph Complexity | 研究不同字形適用的字距與大小。中文簡單字形是否需要縮小仍待實驗。 |
| Punctuation | 微調與前字的距離及垂直位置，尊重中文標點禁則與閱讀習慣。關閉效果時完整恢復標準排版。 |

預設只啟用 Baseline Drift、Ink Density、Micro-Tilt。各效果能獨立開關與調整強度。以下數值是待驗證的起點。

```json
{
  "seed": 42,
  "typography": {
    "baselineDriftEm": 0.045,
    "baselineFrequency": 0.35,
    "rotationDeg": 1.2,
    "inkOpacity": [0.87, 1.0],
    "scaleVariation": 0,
    "spacingVariation": 0,
    "punctuationOffset": false
  }
}
```

## 字體與可讀性

- 以昭源環方 Chiron GoRound TC Variable 為首選，保留芫荽體 Iansui 比較與 [README 的字體測試紀錄](../README.md)。
- 長文降低強度，短標題、按鈕及標籤可提高強度。
- 若需拆分文字，驗證英文 kerning、字元組合、實際換行、選取、複製和輔助科技讀取。
- 使用固定種子，讓重新渲染時字形與輪廓位置穩定。以瀏覽器確認實際載入的字體及字重。
