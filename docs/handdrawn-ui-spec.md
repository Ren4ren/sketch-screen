# 手繪 UI 幾何規格

| 特徵 | 設計方向 |
| --- | --- |
| Outline Drift | 低頻、連續的輪廓偏移。 |
| Stroke Pressure | 單筆畫內的粗細變化，保留落筆與收筆節奏。 |
| Asymmetric Corners | 各角弧度略有差異。 |
| Stroke Overshoot | 接筆處容許微小溢出。 |
| Alignment Variation | 保留整體網格與少量人工對齊誤差。 |
| Fill & Hatching | 用實心墨色、平行線與交叉排線建立重量和層次。 |

線條端點圓潤，筆觸連續果斷。以重疊、大小、粗細和排線做出層次。限制抖動、均勻雙線與重複描線，避開光澤漸層及厚重陰影。觀察原稿時，區分拍攝陰影與手繪墨跡。

| 用途 | 1000px 參考寬度的初始線重 |
| --- | --- |
| 視窗外框 | 6–8px |
| 商品插畫輪廓 | 4–6px |
| 卡片、分頁、輸入框 | 3–5px |
| 分隔線 | 1.5–3px |
| 小文字與圖示 | 1–2px |
| 排線 | 1–1.5px |

```json
{
  "geometry": {
    "outlineDrift": 1.2,
    "strokeVariation": 0.15,
    "cornerVariation": 0.2,
    "alignmentVariation": 1.0,
    "overshoot": 0.5,
    "doubleStroke": false
  },
  "rendering": {
    "animateNoise": false,
    "preserveReadability": true,
    "preserveTextSemantics": true
  }
}
```

初始數值需要實測，若採用 Rough.js，需依視覺結果另外調校參數。

## 實驗路線

- **Image-based UI** 保留現有[圖片式原型](../index.html)作為比較基準。使用概念圖片、`multiply` 混合模式、HTML 文字與百分比定位的可點擊區。
- **Procedural UI** 嘗試以語意 HTML、CSS 版面、SVG 手繪輪廓及固定種子演算法重現特徵。比較原稿和現有原型的筆觸，再決定是否採用 Rough.js。
