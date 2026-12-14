# 交接檔（handoff.md）

> 任何 Agent、任何電腦接手前**必讀**；收工時**必更新**。本檔只放交接必需的精簡資訊，詳細脈絡放 Obsidian（若有 L3）。

## ⏯️ 目前做到哪
完成「依據 12/09 最新官方議程更新行程 Excel 並同步回 APP（`aacrt-guide-v2.27`）」：
1. **行程 Excel 母檔更新（`創作庫-內部原創層/3、我的行程/Excel-我的行程-2027 AACRT.xlsx`）**：
   - 依據 `2027 AACRT_12.09.docx` 全面更新三日議程共 **48 筆**（舊版已備份至 `創作庫-內部原創層/_archive/Excel-我的行程-2027 AACRT_20261214備份.xlsx`）。
   - 納入 Day 1 調整後時段與台日 CT 高峰會 8 位講者、Day 2 重編會議室代號（701A+701B、701E～701H、702/703）與 7 廳個別廠商午間演講、Day 3 上午 6 廳整合與下午 13:00–15:30 專場／會員大會／閉幕改至 701E（16:00–17:00）。
2. **APP 行程同步與版本推進（`index.html`、`sw.js`）**：
   - 將最新 48 筆 `CONFERENCE_SESSIONS` 寫入 `index.html`，PWA 快取推進為 `aacrt-guide-v2.27`（`sw.js?v=2.27`），並已推送至 GitHub Pages。

## 🚦 目前狀態
- **線上正式網址**：`https://suben1204-design.github.io/aacrt-volunteer-app/`（PWA `v2.27`）。
- **GAS 後端部署**：維持最新 6 語版本（`gemini-3.8-flash` + 6 語跑馬燈自動翻譯 + 60 秒快取 + 2027/04/26 落日 + 2027/04/27 自動刪 Key）。
- **論文與海報測試庫**：`docs/abstracts_index.json`（217 篇測試資料）與 `docs/posters/P-IR-006.jpg`（謝佑忠）目前保留供測試用，正式上線前待置換。

## ➡️ 下一步可做事項
1. **手機實機確認 `v2.27`**：確認「我的行程」分頁 4/23～4/25 共 48 筆最新議程、會議室代號與模擬時間顯示正常。
2. **正式 2027 AACRT 資料置換（重要）**：待 2027 正式 Excel 與圖檔放入 `創作庫-內部原創層/1、論文集/2027 AACRT/` 後，清空 `docs/posters/`（移除 `P-IR-006.jpg`）與 `docs/orals/` 測試檔，統一轉小寫 `.jpg` 並更新 `docs/abstracts_index.json`。
3. **後續行程微調**：若日後再有新版議程，先更新 `Excel-我的行程-2027 AACRT.xlsx` 再同步回 `index.html`。

## ⚠️ 注意事項
- **嚴禁誤用測試資料**：`docs/abstracts_index.json` 與 `docs/posters/P-IR-006.jpg`（謝佑忠）皆為第 59 次年會測試資料，2027 AACRT 正式上線前務必全部清空置換。
- 切勿將 `Default Gemini Project` 的後付計費整個關閉或移除付款方式，以免影響同專案下其他舊金鑰。

## 🕐 最後更新
- 時間：2026-12-14 08:58
- 更新者：Antigravity @ FENGYI
- Git push：✅ 已推（main）
