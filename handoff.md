# 交接檔（handoff.md）

> 任何 Agent、任何電腦接手前**必讀**；收工時**必更新**。本檔只放交接必需的精簡資訊，詳細脈絡放 Obsidian（若有 L3）。

## ⏯️ 目前做到哪
1. **第 2 層雲端 AI 正式打通（`gemini-3.8-flash`）**：
   - 於 Google AI Studio 建立專案專屬金鑰 `AACRT-2027`（`…sj6A`）並存入 GAS 指令碼屬性 `GEMINI_API_KEY`。
   - 解決 `gemini-2.5-flash` 對新金鑰回傳 HTTP 404 問題，將 `gas/Code.js` 升級為 `gemini-3.8-flash` 並新增 `testGeminiConnection()` 與 HTTP 錯誤紀錄，已部署至正式端點 **13 版**且實測四國語言 AI 回覆成功。
2. **三重費用與落日保險就緒**：
   - 已於 `gas/Code.js` 新增並執行 `installKeyRevokeTrigger()`，排程於 **2027/04/27 00:30** 自動刪除 `GEMINI_API_KEY` 並寄信通知幹部。
   - 已於 Google Cloud 設定 `Default Gemini Project` × `Gemini API` 強制支出上限 **`NT$2,000`**（優先扣抵 `預付 - AI Studio` 餘額 **`$600.00 TWD`**）。

## 🚦 目前狀態
- **線上正式網址**：`https://suben1204-design.github.io/aacrt-volunteer-app/`（PWA `v2.22`）
- **GAS 後端部署**：已更新至 **13 版**（`AKfycbwfbtyYhEHFLLLSlETnYbIdvsiFcXbRHDk-fG9NkUm_SbAvhscSGAd6-lWXcXjk5wLgBw`，`gemini-3.8-flash` + 60 秒快取 + 2027/04/26 落日 + 2027/04/27 自動刪 Key）。
- **論文測試基準庫**：`docs/abstracts_index.json`（第 59 次年會 217 篇測試資料；正式上線前待置換）。

## ➡️ 下一步可做事項
1. **清理測試紀錄**：刪除 Google 試算表「即時提問紀錄」中幾筆 `source: agent_test` 的連線測試列。
2. **確認 2027/04/27 日曆提醒**：確認已將「刪除 AACRT Gemini API Key」事件儲存至 Google 日曆。
3. **正式 2027 AACRT 資料置換**：待正式 Excel 定稿後放入 `創作庫-內部原創層/1、論文集/2027 AACRT/` 並更新 `docs/abstracts_index.json`。

## ⚠️ 注意事項
- 目前 `docs/abstracts_index.json` 仍為第 59 次年會之測試資料，正式上線前務必置換為 2027 AACRT 正式資料。
- 切勿將 `Default Gemini Project` 的後付計費整個關閉或移除付款方式，以免影響同專案下其他舊金鑰。

## 🕐 最後更新
- 時間：2026-11-25 20:04
- 更新者：Antigravity @ FENGYI
- Git push：✅ 已推（main）
