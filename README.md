# 流感流行預警（研究試作版）

網頁：https://drhao.github.io/flu-epidemic-warning/

**這是研究試作，不是疾病管制署的正式宣布。** 頁面上的「流行期（已宣布）」「達到宣布條件」，是這套試作規則自己的判定，不代表官方已宣布進入或結束流行期。流行期定義、宣布線與資料都是暫行版本，未經專家確認。

## 內容

- [本週預警](https://drhao.github.io/flu-epidemic-warning/index.html)：每週的全國流感流行機率、狀態與判定規則。
- [回測結果](https://drhao.github.io/flu-epidemic-warning/backtest.html)：把同一套規則放回過去的資料，與固定 11%、MEM、成長率法比較。
- `weekly_status.csv`：逐週的機率與狀態。

## 規則

流行機率連續 2 週 ≥ 75% 且近 3 週流感陽性率 ≥ 2% → 達到宣布條件；連續 2 週 < 55% → 達到結束條件。
機率是模型分數（0 到 100），過線才算，不代表「有幾成把握」。

## 資料來源

- 流行機率、陽性率、急診類流感百分比：[forecast-teller](https://github.com/drhao/forecast-teller) 公開的全國週面板（實驗室自動通報系統 LARS 的流感陽性件數與檢驗件數、急診即時監測 RODS 的類流感就診人次與急診總人次）。
- 回測頁的對照（MEM 用的健保門診類流感、年齡分層、流感併發重症確定病例）：[疾病管制署開放資料](https://data.cdc.gov.tw)。

頁面不定期手動更新；兩頁都是單一檔案，資料嵌在檔案裡，不連外部網站。
