# AACRT-志工APP工具（專案藍圖）

> 本檔為跨 Agent 通用的專案藍圖（AGENTS.md 開放標準）。任何 Agent 的每個 session 都應先讀本檔＋`handoff.md`。

## 專案簡介
2027 年第 26 屆亞澳區醫事放射師學術國際會議（The 26th AACRT）與中華民國醫事放射學會第 60 次年會（TWSRT 60th Annual Meeting）之「多語言智慧大腦 Web App（PWA）」。為大會志工及外國來訪學者、學生提供零延遲會議資訊查詢（地點、時間、議程場次、會議室代號、試片室、海報展區、學分證明、晚宴接駁、交通與生活指引）、英/日/韓/繁中四國語言支援。架構採「60/40 混合式」（60% 快捷 FAQ + 40% Gemini Flash 智能對答），提問即時同步至獨立監控 Google Sheets，特殊求助推播至 LINE 幹部群組，具備「三層遞進式國際禮賓外交哲學」與善意寬容推定原則，未知問題精確導流至「大會諮詢台」，支援離線地圖快取、Show-to-Guest 全螢幕大字體三語朗讀，並在後端設定 $50 美元預算上限防護牆與 2027/04/26 12:00 自動落日關閉機制。

- **線上網址（GitHub Pages）**：https://suben1204-design.github.io/aacrt-volunteer-app/
- **GitHub 儲存庫**：https://github.com/suben1204-design/aacrt-volunteer-app（公開發佈 Pages）

## 關鍵時程
- **大會日期**：2027 年 4 月 24 日（六）至 4 月 25 日（日）
- **大會地點**：台北南港展覽館 2 館（TaiNEX 2）
- **落日截止**：2027 年 4 月 26 日（一）12:00 準時自動停止服務並轉為閉幕紀念頁

## 目標與路線圖
- [x] 階段一：完成 RDQ 需求探索訪談並鎖定 $50 美元預算防護牆與善意寬容原則（`revisions: 9`，含禁菸法規與過敏領餐）
- [x] 階段二：完成 L1 本地標準骨架 + L2 GitHub 私有庫 + L3 Obsidian 駕駛艙初始化
- [x] 階段三：建置多語言大會大腦（`aacrt_brain.json` v1.5，含四大國際學術公版、八大營運實務模組、放射四語字典、GDPR 規範、台北時鐘、CJK 萬國字體）、創作庫自動封存夾 `_archive/` 與一鍵提煉腳本 `scripts/compile_brain.py`
- [x] 階段四：開發雙用官方版前端 Web App（`index.html`，具備 60/40 雙分頁、四語切換、語音輸入、「Show-to-Guest 三語即時朗讀」、防刷冷卻、救命級禁菸/過敏快速過濾與 2027/04/26 自動落日感謝卡），並於 `產出-成果層/` 產出名牌背卡 QR Code 向量印刷檔
- [x] 階段五：建置獨立 Google 試算表與 GAS 雲端中繼（提問非同步記錄、即時跑馬燈同步、特殊求助推播通報）
- [x] 階段六：完成 GitHub Pages 正式發佈（https://suben1204-design.github.io/aacrt-volunteer-app/），並提供 $50 美元預算配額硬性防護牆設定指引
- [x] 階段七：全面重構升級大腦 v1.04（大會核心文件專區、會場地圖雙指縮放燈箱、個人化行程收藏與當前進行中動態卡片、混合雙層 AI 架構、英文單字邊界防誤判與歷史對話即時四語切換）
- [x] 階段八：升級大腦至 v1.06（修正本地題庫判斷順序徹底解決第 2 題提前攔截 Bug、擴充英/日/韓自然語言關鍵字、新增第 12 題海報展區四語回答、修復「我的行程」與收藏按鈕多語系連動、補齊跑馬燈與 UI 標籤 i18n，完成 GAS 與 Google 試算表同步實測）
- [x] 階段九：升級大腦至 v1.07（修復熱門按鈕 #1 與 #2 在四國語言下的誤判與漏接、擴充第 4 題口頭發表 10 分鐘響鈴規定、新增第 13 題報到註冊與名牌領取四語問答、補齊 AI 氣泡「Show-to-Guest」與狀態標籤多語系切換、移除重複渲染呼叫，升級 PWA 快取為 aacrt-guide-v2.09）
- [x] 階段十：升級大腦至 v1.08（依 2027 AACRT Day 1 官方日程將大會擴充為 3 日並納入 4/23 七大核心時段、前端大會文件分頁啟用「論文摘要快速檢索卡」支援 195 篇學術論文多維檢索與 Show-to-Guest 大字體四語展示、PWA 快取推進為 aacrt-guide-v2.10）
- [x] 階段十一：論文檢索雙獨立專區重構與多語/防呆強化（Excel 217 篇測試資料提煉、口頭 6 欄／海報 2 欄上下雙獨立查詢區、精簡智慧對談熱門提問至單排 2 格並修正單引號跳脫與外語隔離、放寬免括號論文編號查詢、新增第 14 題三日總日程與開放時間、補齊四語殘留標籤與 Tailwind v3 陰影樣式，PWA 快取推進為 `aacrt-guide-v2.16`）
- [x] 階段十二：高併發快取與雲端 Gemini 2.5 Flash 串接修復（修復 `index.html` 與 `gas/Code.js` 回傳欄位 `status === 'success'` 不一致導致雲端 AI 降級的 Bug、消除 `ask_ai` 重複寫入 Log、放寬超時至 10 秒、`gas/Code.js` 升級 `gemini-2.5-flash` 並加入 `CacheService` 60 秒高併發快取，PWA 快取推進為 `aacrt-guide-v2.17`）
- [x] 階段十三：四語題庫精準路由、跑馬燈外語隔離與現場服務擴充（修復第 1 題 Keynote 過度排除、調整第 14 題至第 2 題前並納入開閉幕關鍵字、將第 2 題移至第 17 題後防提前攔截、新增第 15～17 題行李／茶歇充電／醫護遺失物四語題庫與第 0 題無資料兜底、補齊跑馬燈外語隔離及地圖燈箱／時段按鈕／頁尾版本四語切換，PWA 快取推進為 `aacrt-guide-v2.19`）
- [x] 階段十四：頂部公告列改為平滑跑馬燈並移除右上角 Taiwan 時鐘（移除 `#taiwan-clock` 與 `updateClock()` 騰出完整寬度、實裝 `.animate-ticker` 純 CSS 左右滾動跑馬燈與觸碰暫停閱讀，PWA 快取推進為 `aacrt-guide-v2.20`）
- [x] 階段十五：跑馬燈四語自動翻譯同步與題庫／iOS 體驗微調（`gas/Code.js` `doGet()` 導入 `LanguageApp.translate` 自動輸出 `ticker_en`/`ticker_ja`/`ticker_ko` 並部署至 GAS `10 版`、前端跑馬燈改為雲端文字保底同步、修復第 9 題日韓出席證明關鍵字、調整第 10 題交通順序並排除第 4 題筆電充電誤攔截、優化 `#oral-search-input`/`#poster-search-input` 16px 防 iOS 放大，PWA 快取推進為 `aacrt-guide-v2.21`）
- [x] 階段十六：優化問答分廳路由、新增第 18 題摘要檢索指引與秀給外賓長文防誤觸（將第 3 題移至第 14 題後防提前攔截試片室/海報、新增第 18 題四語論文摘要檢索指引、`#show-guest-modal` 改為 `max-h-[72dvh]` 可滾動且 `stopPropagation()` 防誤觸關閉、口頭發表搜尋納入題目與會議室、冷卻縮短至 `1500ms` 並四語化，PWA 快取推進為 `aacrt-guide-v2.22`）
- [x] 階段十七：打通第 2 層雲端 Gemini 3.8 Flash 實戰對話與三重費用落日保險（建立 AI Studio 專屬金鑰 `AACRT-2027` 並設定 Google Cloud 強制支出上限 `NT$2,000`＋確認預付餘額 `$600 TWD`、將 `gas/Code.js` 從 `gemini-2.5-flash` 升級為 `gemini-3.8-flash` 並部署至 GAS `13 版`實測四語回覆成功、新增 `installKeyRevokeTrigger` / `revokeGeminiKey` 排程於 2027/04/27 00:30 自動刪除 `GEMINI_API_KEY` 與 `testGeminiConnection` 診斷函式）
- [x] 階段十八：海報／口頭點開看圖、卡片重排、6 國語言全面升級與行程 Excel 母檔建置（建立 `docs/posters/` 與 `docs/orals/` 並支援通用雙指縮放燈箱點圖預覽與無圖降級；將論文摘要檢索卡片移至第 2 張並順延序號；新增泰語 `th` 與越南語 `vi` 升級 6 國語言含 Google Fonts、語音輸入朗讀、19 題大腦與 GAS 6 語跑馬燈/Gemini 實測通過；依 `2027 AACRT_1026.pdf` 產出 40 筆 `Excel-我的行程-2027 AACRT.xlsx` 母檔，PWA 快取推進為 `aacrt-guide-v2.24`）
- [x] 階段十九：海報發表置頂微調與 12/09 最新三日行程同步（將海報發表置頂並微調卡片全名與「檢視」按鈕為 `v2.26`；依 `2027 AACRT_12.09.docx` 更新 `Excel-我的行程-2027 AACRT.xlsx` 至 48 筆並同步回 `index.html` `CONFERENCE_SESSIONS`，PWA 快取推進為 `aacrt-guide-v2.27`）

## 資料夾結構
```text
AACRT-志工APP工具/
├── AGENTS.md                          # 跨 Agent 靜態專案藍圖與技術規範
├── handoff.md                         # 跨電腦／跨 Agent 當下交接檔
├── index.html                         # 雙用官方 Web App 前端（四語/語音/Show to Guest/雙指縮放/混合雙層AI）
├── manifest.json                      # PWA 設定檔
├── sw.js                              # PWA Service Worker 離線快取（v2.06）
├── .gitignore                         # Git 忽略規則
├── docs/                              # 前端展示用實體檔案目錄（總議程PDF、地圖JPG/PDF、手冊PDF）
│   ├── 1_agenda.pdf
│   ├── 2_floor_map.pdf
│   ├── 2_floor_map_7f.jpg
│   ├── 3_handbook.pdf
│   ├── orals/                         # 口頭發表摘要 JPG 圖檔（<論文編號>.jpg，點到才載入）
│   └── posters/                       # 海報發表 JPG 圖檔（<論文編號>.jpg，點到才載入）
├── scripts/
│   └── compile_brain.py               # 創作庫多檔案一鍵自動提煉編譯腳本（含舊版歸檔）
├── Clipping-外部素材層/                # 外部參考（南港 2 館動線圖、北捷/機捷外語指引）
├── 創作庫-內部原創層/                  # 大會官方議程、手冊草案、志工 SOP 母檔（神聖唯讀）
│   ├── 常見 Q&A」/                    # 使用者即時置放與更新之大會最新原檔母庫
│   └── _archive/                      # 舊版本自動封存區（防版本衝突）
├── 知識庫-AI 提煉層/                  # AI 提煉之大會精華大腦（aacrt_brain.json v1.04）
├── 產出-成果層/                       # 交付成果、名牌背卡 QR Code 向量印刷圖檔
├── APP 修改版本/                      # APP 版本演進比較圖與修改紀錄（以當日日期 YYYY-MM-DD 命名）
├── assets/                            # 多媒體資產（images / audio / video）
└── rdq/                               # RDQ 需求探索規格卡
```

## 同步層級（本專案初始化至第 3 層級）

| 層級 | 平台 | 位置 | 讀取時機 |
|------|------|------|---------|
| L1 | 本地（雲端硬碟資料夾） | `AGENTS.md`＋`handoff.md` | 每個 session |
| L2 | GitHub | `suben1204-design/aacrt-volunteer-app`（私有） | 指定時 |
| L3 | Obsidian | `AACRT-志工APP工具/專案工作流程.md` | 有需要時 |

## 工作約定
- 任何 Agent、任何電腦：**開工先讀 `handoff.md`，收工必更新 `handoff.md`**
- 產出「APP 版本比較圖／修改紀錄」時，一律直接存放於 `APP 修改版本/` 資料夾，檔名使用當日日期（例如 `2026-11-26.md`）
- 修改共用檔案前先讀最新內容，避免覆蓋其他 Agent 的變更
- 所有回應與文件使用繁體中文
- 修改前先確認計畫，優先保留原有資料結構

## 安全與隱私（不可違反）
- **不把 API key、密碼、憑證寫進 repo**，也不要貼進 `AGENTS.md`／`handoff.md`；一律放 `.env` 並列入 `.gitignore`
- **絕不讓外部 Web App 直接存取私人 Google Drive**，一律由 Agent 提煉成公開大腦後發布
