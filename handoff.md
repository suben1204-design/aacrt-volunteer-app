# 交接檔（handoff.md）

> 任何 Agent、任何電腦接手前**必讀**；收工時**必更新**。本檔只放交接必需的精簡資訊，詳細脈絡放 Obsidian（若有 L3）。

## ⏯️ 目前做到哪
完成「海報／口頭點開看圖、卡片順序重排、6 國語言全面升級（`v2.24`）與行程 Excel 母檔建置」：
1. **點擊海報／口頭卡片於 App 內雙指縮放看圖（`docs/posters/` + `docs/orals/`）**：
   - 升級現有燈箱為通用高清圖片雙指縮放燈箱（`max-w-full max-h-full object-contain`），採「點到哪張才載入」不預載、`onerror` 優雅降級顯示文字摘要。
   - 已放入測試海報 `docs/posters/P-IR-006.jpg`（謝佑忠，**測試用**）。
2. **第一頁卡片順序重排**：
   - 調整為 `1、總議程表` → `2、學術論文摘要即時檢索` → `3、會場平面圖` → `4、大會手冊`，並同步更新 6 語 `i18n` 與第 0/18 題指引。
3. **6 國語言全面升級（新增 🇹🇭 泰語 `th` & 🇻🇳 越南語 `vi`，PWA `aacrt-guide-v2.24`）**：
   - 前端 `index.html` 載入 `Noto Sans Thai`、補齊語系選單、`navigator.language`、Show-to-Guest 彈窗 6 語與 `th-TH`/`vi-VN` 語音輸入朗讀、全部 UI 標籤與 19 題本地大腦（泰文無空格詞彙比對＋越文聲調詞彙）。
   - 後端 `gas/Code.js` 升級 6 語跑馬燈自動翻譯（`ticker_th` / `ticker_vi`）與 Gemini 3.8 Flash 6 語 JSON 回覆，並已更新線上 GAS 部署與實測 GET 回傳成功。
4. **「我的行程」Excel 母檔建置**：
   - 依 `2027 AACRT_1026.pdf` 於 `創作庫-內部原創層/3、我的行程/Excel-我的行程-2027 AACRT.xlsx` 產出 40 筆 3 日官方行程母檔。

## 🚦 目前狀態
- **線上正式網址**：`https://suben1204-design.github.io/aacrt-volunteer-app/`（待本次 commit + push 至 `main` 更新為 `v2.24`）。
- **GAS 後端部署**：已更新為最新 6 語版本（`gemini-3.8-flash` + 6 語跑馬燈自動翻譯 + 60 秒快取 + 2027/04/26 落日 + 2027/04/27 自動刪 Key），實測回傳正常（`version: v2.24`）。
- **論文與海報測試庫**：`docs/abstracts_index.json`（217 篇測試資料）與 `docs/posters/P-IR-006.jpg`（謝佑忠）均為第 59 次年會**測試資料**。

## ➡️ 下一步可做事項
1. **手機實機驗收 `v2.24`**：測試 6 國語言切換、第 2 張論文檢索卡片位置、以及查詢「謝佑忠 / `P-IR-006`」雙指放大看海報。
2. **正式 2027 AACRT 資料置換（重要）**：待正式資料定稿後，清空 `docs/posters/`（移除 `P-IR-006.jpg`）與 `docs/orals/` 測試圖檔，放入正式 `<論文編號>.jpg` 與 2027 論文索引 `docs/abstracts_index.json`。
3. **行程微調同步**：日後直接修改 `Excel-我的行程-2027 AACRT.xlsx` 後，通知 AI 同步回 `index.html`。

## ⚠️ 注意事項
- **嚴禁誤用測試資料**：`docs/abstracts_index.json` 與 `docs/posters/P-IR-006.jpg`（謝佑忠）皆為第 59 次年會測試資料，2027 AACRT 正式上線前務必全部清空置換。
- 切勿將 `Default Gemini Project` 的後付計費整個關閉或移除付款方式，以免影響同專案下其他舊金鑰。

## 🕐 最後更新
- 時間：2026-12-13 19:22
- 更新者：Antigravity @ FENGYI
- Git push：✅ 已推（main）
