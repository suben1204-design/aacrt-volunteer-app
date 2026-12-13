# 交接檔（handoff.md）

> 任何 Agent、任何電腦接手前**必讀**；收工時**必更新**。本檔只放交接必需的精簡資訊，詳細脈絡放 Obsidian（若有 L3）。

## ⏯️ 目前做到哪
完成「海報發表置頂與卡片全名／檢視鈕微調（`aacrt-guide-v2.26`）」：
1. **海報／口頭查詢區上下互換（`index.html`）**：
   - 上區改為 **1、海報發表 (Poster)**、下區改為 **2、口頭發表 (Oral)**，6 國語言 `i18n` 標題同步更新。
2. **手機版 Poster 卡片精修（Oral 不變）**：
   - 保留 `報告者:` 前綴並以 `flex-1` + `break-words` 完整顯示報告者全名。
   - 左側維持 `編號: <ID>`，右側按鈕改為 `檢視`。
   - PWA 快取推進為 `aacrt-guide-v2.26`（`sw.js?v=2.26`）。
3. **2027 正式圖檔接收與測試保留**：
   - 於 `創作庫-內部原創層/1、論文集/2027 AACRT/` 建置 `1、口頭發表-Oral-JPEG/` 與 `2、海報發表-Poster-JPEG/`。
   - 線上保留 `docs/posters/P-IR-006.jpg`（謝佑忠）與 217 篇測試索引供團隊驗收。

## 🚦 目前狀態
- **線上正式網址**：`https://suben1204-design.github.io/aacrt-volunteer-app/`（PWA `v2.26`）。
- **GAS 後端部署**：維持最新 6 語版本（`gemini-3.8-flash` + 6 語跑馬燈自動翻譯 + 60 秒快取 + 2027/04/26 落日 + 2027/04/27 自動刪 Key）。
- **論文與海報測試庫**：`docs/abstracts_index.json`（217 篇測試資料）與 `docs/posters/P-IR-006.jpg`（謝佑忠）目前保留供測試用，正式上線前待置換。

## ➡️ 下一步可做事項
1. **手機實機確認 `v2.26`**：確認上區 `1、海報發表` 報告者全名與「檢視」按鈕顯示正常。
2. **正式 2027 AACRT 資料置換（重要）**：待 2027 正式 Excel 與圖檔放入 `創作庫-內部原創層/1、論文集/2027 AACRT/` 後，清空 `docs/posters/`（移除 `P-IR-006.jpg`）與 `docs/orals/` 測試檔，統一轉小寫 `.jpg` 並更新 `docs/abstracts_index.json`。
3. **行程微調同步**：日後直接修改 `Excel-我的行程-2027 AACRT.xlsx` 後通知同步回 `index.html`。

## ⚠️ 注意事項
- **嚴禁誤用測試資料**：`docs/abstracts_index.json` 與 `docs/posters/P-IR-006.jpg`（謝佑忠）皆為第 59 次年會測試資料，2027 AACRT 正式上線前務必全部清空置換。
- 切勿將 `Default Gemini Project` 的後付計費整個關閉或移除付款方式，以免影響同專案下其他舊金鑰。

## 🕐 最後更新
- 時間：2026-12-13 19:43
- 更新者：Antigravity @ FENGYI
- Git push：✅ 已推（main）
