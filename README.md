# 研習登錄與審核系統

> 臺北市立中崙高中（`@zlsh.tp.edu.tw`）· 學校資訊系統整合平台 · 第五個子系統

以 Google Apps Script 建構的研習登錄與審核系統。提供「年度研習任務進度追蹤」功能，讓教師清楚掌握學年度各項應修研習的完成狀態；支援線上登錄研習紀錄、上傳研習證明，並由各處室管理者進行審核與退件。審核通過的紀錄定時彙整至整合平台 Hub，提供全校年度研習時數儀表板。

---

## 功能概覽

### 教師端
- **年度任務進度儀表板**：首頁依緊急程度顯示所有應修研習任務（過期 / 緊急 / 一般 / 已完成），每項任務顯示進度條與已核准時數
- 瀏覽各處室推薦的研習課程（含必修標記）
- 選擇推薦課程或自訂課程進行登錄；可在登錄時標記「完成哪項年度任務」
- 上傳研習證明（PDF / JPG / PNG / GIF，上限 8MB）
- 即時查詢審核狀態（待審核 / 已通過 / 已退件）
- 退件時顯示原因，可一鍵重新送出；若證明檔案無誤可選擇「沿用上次上傳的證明」，避免重複上傳
- **一次登錄多門課程**：同任務底下有 2 門以上推薦課程時，可勾選多門一次送出，支援「共用同一份證明」或「每門課各自上傳」
- **跨學年紀錄查詢**：「已匯入」與「年度進度」支援 110 學年度起逐年查詢；年度選擇器隨學年自動更新，歷史學年任務進度照常計算但不顯示逾期標籤
- **自由研習歸屬提示**（v3.28）：選「自由研習」而研習名稱命中某任務關鍵字、或所選目錄課程本身掛有任務時，送出前提示是否改選該任務（只提示不強制）

### 管理者端（需 `training_admin` 權限，v3.23 起可依 `training_scope` 收斂為處室管理者；v3.28 起處室管理者只看得到明確屬於自己處室的任務、課程與待審紀錄，查不到處室者僅全權管理者可見；v3.33 起可再以 `TASK:<系列代號>` 指派**任務管理者**，只管指定的年度任務系列）
- **年度任務管理**：新增、編輯、封存各學年度的研習任務；一鍵複製到下學年（自動順延截止日，含比對關鍵字與分眾時數規則，**限全權管理者**）；負責處室採受控下拉選單（教務處／學務處／輔導室／圖書館，v3.22 起前後端白名單驗證，**v3.28 起必填**，處室管理者僅能選自己處室）
- **任務管理者**（v3.33～v3.34）：全權管理者可指派某位行政人員只管某個年度任務系列（跨學年自動延續，不必每年重設）。任務管理者可以審核該系列紀錄、管理該系列課程、編輯任務、看該系列統計並收到通知；不能新增任務、封存任務或改主責處室。目前由 Hub `systemAccess.training_scope` 設定（如 `["TASK:RS002"]`），名冊系統設定介面另案進行
- **任務系列代號**（v3.32）：每個年度任務有跨學年穩定的系列代號（`RS001`…），學年複製時沿用；全權管理者新增任務時可選擇歸入既有系列（例如任務拆成上、下學期仍由同一人管理）
- 新增、編輯、封存所屬處室的推薦研習課程（v3.28 起處室管理者新增課程須掛本處室任務）
- **待審歸屬與改歸屬**（v3.29）：待審清單每筆顯示歸屬任務；全權管理者可將任一待審紀錄改歸屬到同學年 ACTIVE 任務（AuditLog 留痕），自由研習紀錄另依任務關鍵字提示「疑似屬於」
- 批次審核教師上傳的研習證明（核准 / 退件並附理由）
- 匯出研習紀錄報表（CSV）
- 預覽並手動觸發通知（即時掌握待通知教師名單）
- **研習統計分析**（**v3.27 起限全權管理者**，處室管理者看不到此分頁）：多來源研習資料匯入（全國進修網 + 臺北市研習網；v3.40 起匯入一律增補：檔案裡沒有的既有紀錄（如離職人員）全數保留，勾選「取代」時會先預覽刪除筆數再確認；匯入時不再把目前在職名單追加進歷史學年名冊；v3.38 起 CSV 依 RFC 4180 解析，支援欄位內換行，選到 xlsx 會提示另存 CSV；v3.39 起 ImportedData 開著篩選器時匯入會中止並提示，批次匯入逐年列出失敗原因）、人事名冊多學年管理（含一鍵從 Hub 全量覆蓋目前學年度名冊）、政策指標達成率儀表板（累積/當年度，跨裝置快取）、未達成教師矩陣總覽（指標 checkbox 篩選 + CSV 匯出）、批次預計算、**已結案學年達成率封存**（v3.42 起，儀表板按鈕手動封存，封存後指標規則或兼課開關改動都不影響該學年數字；要更正時先解除封存再重新封存；CSV 與簽呈維持即時計算）、**兼課教師計入統計母數可切換**（後台開關，同時影響 Hub 同步與催辦通知範圍，實習老師永久排除不受開關影響）
- **年度任務達成率**：依身分分眾統計各任務達標率；計算區間採硬性學年/學期邊界（整學年 8/1–7/31、上學期 8/1–1/31、下學期 2/1–7/31），截止日期僅作催辦提醒
- **任務達成狀況**（v3.30，處室管理者可用）：年度任務分頁的可收合區塊，顯示本處室任務的達成率儀表板（全校／高中部／國中部／其他）與未達成教師矩陣（可依部別與任務篩選），可匯出含教師帳號、姓名、學校 email 的 CSV 供另行寄信提醒；處室管理者只看得到本處室任務
- **課程完成狀況**（v3.31，處室管理者可用）：研習目錄分頁的可收合區塊，顯示掛有年度任務的課程之已完成／審核中／退件人數（分部別）與已登錄名單，可依部別／課程／狀態篩選並匯出含學校 email 的 CSV；依課程所屬處室計算，與年度任務統計可能不同
- **報告匯出**：雙欄審查 CSV 與 Google 簽呈文件（公文範本存於 Drive，可直接以 Google Docs 維護內文；校長姓名於後台「報告設定」填寫）
- **資料健檢**（v3.28 起限全權管理者）：學年切換前檢查任務資料/欄位/Hub 同步時效/名冊快照，以及任務主責單位空白、課程未掛任務、待審紀錄查不到處室；簽呈匯出前檢查教師名單一致性/ImportedData 品質/審核狀態列舉值，警示式不阻擋流程

### 自動通知（學校 Gmail）
系統透過 GAS `MailApp` 使用管理者的學校 Gmail 自動寄送三種通知信：

| 情境 | 觸發條件 | 收件者 | 寄送方式 |
|---|---|---|---|
| **到期前提醒**（N1） | 必修課程距截止日 1～7 天，教師該課程沒有已通過的紀錄（待審或退件仍會收到） | 教師本人 | 分組 BCC（同課程同天數合併一封） |
| **逾期未完成**（N2） | 必修課程已過截止日，無通過審核的紀錄 | 教師本人 ＋ 所屬處室管理者 | 教師分組 BCC；管理者每日彙整一封 |
| **待審逾時**（N3） | PENDING 紀錄超過 3 天未被審核 | 所屬處室管理者 | 管理者每日彙整一封 |

> v3.10 起改為分組 BCC + 管理者每日彙整，避免逐人逐課寄信塞爆寄件備份；寄件顯示名稱與回信地址統一（`SYSTEM_MAIL_NAME` / `MAIL_REPLY_TO`）。
> v3.33 起「所屬處室管理者」擴充為「所屬處室管理者 ＋ 該任務系列的任務管理者」；回信對象優先指向任務管理者。

---

## 技術架構

| 項目 | 技術 |
|---|---|
| 後端 | Google Apps Script（clasp 管理） |
| 資料庫 | Google Sheets（研習紀錄試算表 7 張工作表：`TRAINING_REQUIREMENT`／`TRAINING_CATALOG`／`TRAINING_RECORD`／`ImportedData`／`TeacherSnapshot`／`StatsCache`／`StatsArchive`） |
| 檔案儲存 | Google Drive（依年份 / 教師 ID 分層管理） |
| 身分驗證 | TRAIN 原生 Token（教師帳號 + 身分證後六碼，帳號字元集 `[A-Za-z0-9._-]`、1～30 字元，多數為 `txxxx` 格式但不限；密碼比對由 `SchoolPortalLib.verifyUserPassword` 處理，CacheService `train_` Token）；向後相容 SchoolPortalLib |
| 前端 | HTML / CSS / Vanilla JS（GAS HtmlService） |
| 檔案上傳 | FileReader → Base64 → `google.script.run`（單次上傳，上限 8MB） |
| 圖片壓縮 | Canvas API 前端壓縮（JPG/PNG 自動壓縮至 2MB 以下再上傳，防手機大圖逾時） |
| 併發保護 | `LockService.getScriptLock()` 保護登錄、審核、研習目錄與年度任務的寫入（`Record.gs`／`Review.gs`／`Catalog.gs`／`Requirement.gs`）；研習統計模組（匯入、名冊快照、統計快取）與每晚同步未加鎖 |
| 通知寄送 | GAS `MailApp`，分組 BCC + 管理者每日彙整（v3.10），統一寄件識別（`name`/`replyTo` 讀 Script Properties `MAIL_REPLY_TO`），1,500 人次/日配額 |
| Email 來源 | Hub `UserStatusCache`（通知與權限判斷直接讀取，本系統試算表不重複儲存 email）；例外：上傳證明檔時授權教師本人唯讀，email 由 `SchoolPortalLib.getUser()` 取得（`Drive.gs`） |

---

## 資料庫 Schema

### TRAINING_REQUIREMENT（年度研習任務）

| 欄位 | 說明 |
|---|---|
| `requirementId` | 任務編號，格式 `RQ{學年度}{3位序號}`，如 `RQ114001` |
| `academicYear` | 民國學年度（如 `114`） |
| `name` | 任務名稱 |
| `endDate` · `requiredHours` | 截止日期（YYYY/M/D）、規定時數（0 = 依公文確認） |
| `hoursNote` | 分層時數說明，如「特教師18h｜普通班6h」 |
| `deliveryType` · `semesterSplit` | 研習方式、計算區間（空=整學年／上學期／下學期，達成率硬區間依此推算） |
| `owner` | 負責處室，受控清單（教務處／學務處／輔導室／圖書館），v3.22 起白名單驗證，v3.28 起新增／編輯必填（既有空值由健檢列出補正） |
| `audienceRules` · `matchKeywords` | 分眾時數規則（JSON）、匯入紀錄比對關鍵字（JSON）— Phase 7 新增 |
| `isRecurring` | 每學年延續（`TRUE` = 複製到下學年時包含） |
| `status` | `ACTIVE` / `ARCHIVED` |
| `seriesId` | 任務系列代號（`RS` 加 3 位數），跨學年穩定、不可編輯；學年複製沿用，任務管理者授權綁此代號（v3.32） |

### TRAINING_CATALOG（研習目錄）

| 欄位 | 說明 |
|---|---|
| `catalogId` | 課程編號，格式 `C{年份}{4位序號}` |
| `title` · `hours` · `organizer` | 課程名稱、時數、主辦單位 |
| `department` · `createdBy` | 推薦處室、建立者（教師帳號） |
| `startDate` · `endDate` | 研習日期區間（格式 `YYYY/M/D`） |
| `targetAudience` | 研習對象（如「全體教師」、「導師」）；留空表示不限 |
| `link` | 研習公文 URL 或報名頁面；前端顯示為可點擊超連結 |
| `isRequired` | 是否必修（TRUE / FALSE） |
| `requirementId` | 所屬年度任務編號（可選）；教師端登錄頁依此分組顯示「推薦課程」 |
| `status` | `ACTIVE`（可選）/ `ARCHIVED`（封存） |

### TRAINING_RECORD（登錄紀錄）

| 欄位 | 說明 |
|---|---|
| `recordId` | 紀錄編號，格式 `R{年份}{6位序號}` |
| `userId` | 教師帳號（多數為 `txxxx`，亦有非 txxxx 帳號，字元集 `[A-Za-z0-9._-]`） |
| `catalogId` · `isCustom` | 關聯課程（自訂課程時 catalogId 為空） |
| `title` · `hours` · `trainingDate` | 研習名稱、時數、日期 |
| `fileId` · `fileName` | Google Drive 檔案 ID 與原始檔名 |
| `status` | `PENDING` / `APPROVED` / `REJECTED` |
| `reviewedBy` · `reviewNote` · `reviewedAt` | 審核者、退件原因、審核時間 |
| `submittedAt` | 送出時間 |
| `resubmitOf` | 若為退件後重送，記錄原始退件紀錄的 `recordId`；初次送出為空字串 |

---

## API 路由

前端一律透過 `google.script.run` 呼叫 `handleRequest`（`程式碼.gs`）分派。

### 公開路由（不需 Token）

| action | 說明 |
|---|---|
| `train/getUserName` | 登入步驟 1：以帳號查姓名 |
| `train/loginWithIdSuffix` | 登入步驟 2：驗證身分證後六碼／自訂密碼，換發 `train_` Token |
| `train/redeemHandoff` | 兌換門戶核發的一次性 SSO 交換碼（v3.15） |
| `logout` | 登出 |

### 教師端（Level 1：Token 驗證）

| action | 說明 |
|---|---|
| `v1/getRequirements` | 取得指定學年（`academicYear` 選填，預設當前學年）ACTIVE 任務 + 個人完成進度 |
| `v1/getCatalog` | 取得 ACTIVE 研習目錄 |
| `v1/getMyRecords` | 取得自己的登錄紀錄與審核狀態 |
| `v1/submitRecord` | 送出研習登錄（含 Base64 檔案，可附 requirementId） |
| `v1/deleteRecord` | 刪除自己的 PENDING 紀錄 |
| `v1/getMyImportedRecords` | 取得自己在全國／臺北市研習網的匯入紀錄（「已匯入」頁） |
| `v1/checkImportedBeforeSubmit` | 選定任務後查詢是否已有符合該任務的匯入紀錄（送出前提醒） |

### 管理者端（Level 2：Token + `training_admin` 角色）

| action | 說明 |
|---|---|
| `v1/admin/getAllRequirements` | 取得所有任務（含封存，可篩選學年度；非全權只回本處室任務） |
| `v1/admin/addRequirement` · `editRequirement` · `archiveRequirement` | 年度任務 CRUD |
| `v1/admin/renewRequirements` | 複製 isRecurring=TRUE 任務到下學年（自動順延截止日） |
| `v1/admin/addCatalog` · `editCatalog` · `archiveCatalog` | 課程目錄管理 |
| `v1/admin/getPendingReviews` | 取得待審清單 |
| `v1/admin/reviewRecord` | 核准或退件（退件原因必填） |
| `v1/admin/getFileUrl` | 取得研習證明暫時存取 URL |
| `v1/admin/exportRecords` | 匯出研習紀錄 CSV |
| `v1/admin/getCatalogAdmin` | 管理端研習目錄（非全權只回掛本處室任務的課程，v3.28） |
| `v1/admin/getCatalogStats` | 研習目錄課程統計（每課三種狀態人數＋已登錄名單，非全權只回任務主責單位屬本處室的課程，v3.31） |
| `v1/admin/reassignRecordRequirement` | 待審紀錄改歸屬任務（限全權，v3.29） |
| `v1/admin/runHealthCheck` | 資料健檢（`scope=yearSwitch`／`preExport`），回傳問題清單（v3.28 起限全權） |
| `v1/admin/previewNotification` | 預覽待寄通知名單（非全權只看得到自己相關的項目） |
| `v1/admin/triggerNotification` | 立即寄出通知（限全權） |

### 研習統計模組（Level 2，`TrainingReport.gs`）

| action | 說明 |
|---|---|
| `report_import` · `report_snapshot` · `report_snapshot_batch` · `report_get_roster_sources` | 研習資料匯入、人事名冊快照與來源查詢 |
| `report_calc` · `report_batch_calc` · `report_get_stats_cache` | 指標達成率計算、批次預計算、讀取統計快取 |
| `report_archive_year` · `report_unarchive_year` | 已結案學年達成率封存／解除封存（需輸入學年度確認，寫 AuditLog） |
| `report_export_csv` · `report_export_doc` | 雙欄審查 CSV、Google 簽呈文件 |
| `report_get_settings` · `report_save_settings` | 報告設定（公文範本、校長姓名） |
| `get_indicators` · `save_indicator` · `delete_indicator` | 政策指標規則 |
| `get_identity_rules` · `save_identity_rules` · `get_stats_settings` · `save_stats_settings` | 身分分類規則、統計設定（如兼課教師是否計入） |
| `report_req_stats` | 年度任務達成率（處室管理者與任務管理者可用，依權限過濾任務） |

> 本節除 `report_req_stats` 外，v3.27 起都限全權管理者。

---

## Google Drive 資料夾結構

```
研習證明根目錄/（限制存取，僅管理者）
├── 2025/
│   ├── t0001/    ← 個人資料夾：管理者讀寫，本人唯讀
│   └── t0023/
└── 2026/
    └── …
```

**檔案命名規則**：`{年份}_{教師帳號}_{課程名稱}_{研習日期YYYYMMDD}.{副檔名}`
> 例：`2026_t0023_Google試算表進階應用_20260515.pdf`

---

## 與整合平台的關係

本系統是[學校資訊系統整合平台](https://github.com/chen-hwei/school-portal-gas)的第五個子系統。

```
研習登錄系統
  │
  ├─ 身分驗證 ──────→ TRAIN 原生 Token（train/getUserName + train/loginWithIdSuffix）
  │                    （教師帳號 + 身分證後六碼／自訂密碼；向後相容 SchoolPortalLib.verifyToken()）
  │                    SSO 交換碼兌換（train/redeemHandoff，v3.15）：門戶已登入教師點卡片免重複登入
  │
  ├─ 使用者資訊 ────→ Hub.UserStatusCache（唯讀，取得部門資料）
  │
  └─ 統計回寫 ──────→ Hub.TrainingStats（每晚定時同步）
                       └─ 提供主門戶儀表板「年度研習人時彙整」KPI
```

| 依賴方向 | 對象 | 說明 |
|---|---|---|
| 唯讀依賴 | `Hub.UserStatusCache` | 取得教師所屬處室，供統計分組使用 |
| 單向寫入 | `Hub.TrainingStats` | 彙整本學年 APPROVED 時數與必修達成數 |
| 無關聯 | `Hub.EquipmentRegistry` | 研習不涉及設備資產，不接入設備鎖定機制 |

---

## 專案結構

```
研習登錄系統/
├── 程式碼.gs        # doGet / handleRequest 路由（`task_52660e35` 起移除 doPost）
├── Schema.gs        # SHEET_SCHEMA 定義與系統常數（含 TRAINING_REQUIREMENT）
├── Requirement.gs   # 年度研習任務 CRUD（getRequirements_ / renewRequirements_ / backfillSeriesIds）
├── Catalog.gs       # 研習目錄 CRUD
├── Record.gs        # 登錄紀錄與 Base64 檔案上傳
├── Review.gs        # 審核流程（核准 / 退件 / 匯出）
├── Drive.gs         # Google Drive 資料夾與授權管理
├── Sync.gs          # 每晚同步 TrainingStats → Portal Hub
├── Notify.gs        # 通知系統（N1/N2/N3）+ 防重複寄送 + 處室管理者查詢
├── TrainingReport.gs # 研習統計分析模組（匯入/名冊快照/指標計算/StatsCache/匯出）
├── CatalogStats.gs  # 研習目錄課程統計（getCatalogStats_：課程 × 審核狀態 × 部別）
├── TrainAuth.gs     # 原生登入與 Token（帳號查詢 / 後六碼驗證 / SSO 交換碼兌換 / Session 驗證）
├── HealthCheck.gs   # 資料健檢（學年切換前、簽呈匯出前）
├── Index.html       # 教師端首頁（年度任務進度儀表板 + 公告課程列表）
├── Submit.html      # 選課與上傳頁面（Step ① 任務選擇 → Step ② 研習資訊）
├── Records.html     # 教師端個人研習紀錄查詢（PENDING / APPROVED / REJECTED 分頁）
├── Admin.html       # 管理者後台（待審核 + 研習目錄 + 通知預覽 + 年度任務管理）
├── style.html       # 系統識別色 3 個變數 + SchoolPortalLib.getSharedCSS() 注入共用 CSS + 系統專屬 CSS
└── config.html      # 共用 JS（api() bridge / Token / Base64 工具）
```

---

## 開發狀態

| 階段 | 說明 | 狀態 |
|---|---|---|
| 架構設計 | Schema / API / Drive 結構確認 | ✅ 完成（2026-05-29） |
| Phase 0 | 基礎建設（試算表 + Drive 資料夾 + clasp + SchoolPortalLib） | ✅ 完成（2026-05-30） |
| Phase 1 | 後端骨架（Schema / 路由 / 上傳）— **MVP 核心** | ✅ 完成（2026-05-30） |
| Phase 2 | 審核流程（Review.gs + 管理者 Catalog API）— **MVP 完成** | ✅ 完成（2026-05-30） |
| Phase 3 | 前端介面（Index / Submit / Records / Admin）— 擴展 | ✅ 完成（2026-05-30） |
| Phase 4 | 整合收尾（Hub 同步 / 觸發器 / 通知系統）— 維運就緒 | ✅ 完成（2026-05-30） |
| **UAT** | 端對端驗收測試（T1–T9）— 全部通過 ✅ | ✅ 完成（2026-05-31） |
| **Phase 5A** | 年度任務後端（Requirement.gs + Schema 擴充 + 8 支 API） | ✅ 完成（2026-05-31） |
| **Phase 5B** | 年度任務前端（Index 改版 + Submit 任務選擇 + Admin 第四分頁） | ✅ 完成（2026-05-31） |
| **共用 CSS 抽離** | SchoolPortalLib.getSharedCSS() + style.html 精簡（458 → 86 行） | ✅ 完成（2026-05-31） |
| **Phase 6** | 個人身分證後六碼登入（TRAIN 原生 Token，SHA-256，防暴力破解） | ✅ 完成（2026-06-11） |
| **Phase 7** | 研習統計分析模組（多來源匯入 / 人事名冊快照 / 儀表板 / 未達成矩陣） | ✅ 完成（2026-06-27） |
| **v3.1 修正** | 特教研習分眾任務身分分類修正；交通安全上下學期重複計入修正 | ✅ 完成（2026-07-01） |
| **v3.2 修正** | 匯入去重日期正規化：修正全國/臺北來源日期格式不一致導致同筆研習重複匯入 | ✅ 完成（2026-07-03） |
| **v3.3** | 歷史學年度任務回溯（110–113 seed，共 52 筆）＋ 115 學年整備（getRequirements 年度參數 / 動態年度選擇器 / renewRequirements 補關鍵字與分眾欄位 / 歷史學年不顯逾期） | ✅ 完成（2026-07-03） |
| **v3.3.1** | 技術債清理：toAcademicYear_ 改 regex 解析（消除 GAS 日期字串解析與時區地雷）；.claude/CLAUDE.md 欄名 approvalStatus→status 修正 | ✅ 完成（2026-07-03） |
| **v3.4** | 報告匯出功能完成（簽呈公文 Google 文件範本＋校長姓名後台設定）；年度任務達成率改依硬性學年/學期區間計算，與截止日期脫鉤 | ✅ 完成（2026-07-04） |
| **v3.5** | 觸發器安裝防重複（setupSyncTrigger/setupNotifyTriggers）；WEB_APP_BASE_URL 改讀 Script Properties，重新部署免改碼 | ✅ 完成（2026-07-04） |
| **v3.6** | 年度任務進度口徑統一：公告課程 Tab 改計入匯入時數（effectiveHours = max(核准, 匯入)），修正純匯入型教師被誤標未開始/逾期 | ✅ 完成（2026-07-04） |
| **v3.7** | GAS 優化任務單第 3 批：handleRequest 錯誤留痕 + 通知失敗留痕，接入中央 AuditLog（`SchoolPortalLib.logAction`） | ✅ 完成（2026-07-05） |
| **v3.8** | GAS 優化任務單第 10 批：五系統密碼機制統一，登入改呼叫 `SchoolPortalLib.verifyUserPassword`，修改密碼後全系統即時生效 | ✅ 完成（2026-07-05） |
| **v3.9** | GAS 優化任務單第 6 批：Hub.TrainingStats 口徑升級（含匯入時數/學年篩選/分眾覆寫/部別欄），登入密碼格式放寬為 4-8 碼英數 | ✅ 完成（2026-07-06） |
| **v3.10** | GAS 優化任務單第 8 批：通知信改分組 BCC 群發 + 管理者每日彙整 + 統一寄件識別（`SYSTEM_MAIL_NAME`/`MAIL_REPLY_TO`） | ✅ 完成（2026-07-07） |
| **v3.11** | GAS 優化任務單第 4 批：資料健檢模組（學年切換檢查＋簽呈匯出前檢查，警示式，`HealthCheck.gs` 新檔） | ✅ 完成（2026-07-10） |
| **v3.12** | Hub 名冊覆蓋按鈕 UI 化＋`VALID_DEPT` 口徑收斂（PR #9） | ✅ 完成（2026-07-11） |
| **v3.13** | 可移植性 P1-a：組態集中，`TRAINING_SS_ID`/`TRAINING_DRIVE_ROOT_FOLDER_ID`/`HUB_SPREADSHEET_ID` 改讀 Script Properties（fallback 兜底），移除零引用死碼 `LOG_SPREADSHEET_ID` | ✅ 完成（2026-07-19） |
| **v3.14** | SSO 階段0/R5③：移除公開路由 `action:login`／`getTeachers`（全 repo 零呼叫的公開曝露入口，殘餘風險：門戶 `v1/login` 共用 PIN 通道仍在線，待 R5④ 完成才真正關閉） | ✅ 完成（2026-08-06） |
| **v3.15** | SSO 方案 B Stage 2：新增 `train/redeemHandoff` 公開路由與前端 `_bootPage()`，接收門戶交換碼免重複登入（[PR #20](https://github.com/chen-hwei/training-registration-gas/pull/20)／[PR #21](https://github.com/chen-hwei/training-registration-gas/pull/21)） | ✅ 完成（2026-08-10） |
| **v3.16** | 年度任務欄位修復批：owner／關鍵字／適用對象寫入失敗修正＋新增教師公告欄＋推薦連結多條化（[PR #23](https://github.com/chen-hwei/training-registration-gas/pull/23)） | ✅ 完成（2026-08-30） |
| **v3.17** | 研習日期輸入防呆＋健檢新增日期年份異常偵測（[PR #24](https://github.com/chen-hwei/training-registration-gas/pull/24)） | ✅ 完成（2026-09-04） |
| **v3.18** | 通知信管理者依部別分流失效改為全寄 training_admin（[PR #25](https://github.com/chen-hwei/training-registration-gas/pull/25)） | ✅ 完成（2026-09-04） |
| **v3.19** | 收斂全校統計母數判定（六路徑統一）＋新增兼課教師計入統計後台開關（[PR #26](https://github.com/chen-hwei/training-registration-gas/pull/26)） | ✅ 完成（2026-09-05） |
| **v3.20** | 研習目錄新增所屬任務欄位，教師端「推薦課程」分組恢復可用（[PR #28](https://github.com/chen-hwei/training-registration-gas/pull/28)） | ✅ 完成（2026-09-06） |
| **v3.21** | 教師端一次登錄多門課程（合併勾選清單＋共用或各自證明＋逐筆送出）（[PR #29](https://github.com/chen-hwei/training-registration-gas/pull/29)） | ✅ 完成（2026-09-06） |
| **v3.22** | 處室權限三級化 Stage A：owner 欄位收斂為受控清單，前後端白名單驗證（[PR #31](https://github.com/chen-hwei/training-registration-gas/pull/31)） | ✅ 完成（2026-09-09） |
| **v3.23** | 處室權限三級化 Stage B：`training_scope` 權限模型＋34 支管理路由依處室過濾，處室管理者僅能操作/檢視自己處室資料（[PR #33](https://github.com/chen-hwei/training-registration-gas/pull/33)） | ✅ 完成（2026-09-09） |
| **v3.24** | 處室權限三級化 Stage D：通知收件者改綁任務所屬處室，彙整信 Reply-To 依處室動態化，跨處室或查無管理者退回系統信箱（[PR #35](https://github.com/chen-hwei/training-registration-gas/pull/35)） | ✅ 完成（2026-09-10） |
| **v3.25** | 登入步驟1帳號格式檢查前後端同步放寬為非 txxxx 格式（原後端已放寬、前端仍卡舊 regex 導致形同虛設），已用真實非 txxxx 帳號驗證修復（[PR #36](https://github.com/chen-hwei/training-registration-gas/pull/36)） | ✅ 完成（2026-09-11） |
| **v3.26** | 登入步驟1帳號格式檢查補上 `.` 與 `-` 字元，對齊教職員名冊 Y1 信箱前綴帳號字元集（`mary.chen`／`wu-ming` 類帳號可登入）（[PR #39](https://github.com/chen-hwei/training-registration-gas/pull/39)） | ✅ 完成（2026-09-12） |
| **v3.27** | 處室統計視圖 Stage 1：研習統計分頁與 8 支讀取／重算路由收斂為全權管理者專用（[PR #42](https://github.com/chen-hwei/training-registration-gas/pull/42)） | ✅ 完成（2026-09-28） |
| **v3.28** | 處室統計視圖 Stage 2a：查不到處室的資料改僅全權可見、課程須掛本處室任務、主責單位必填、健檢限全權並新增空值檢查、管理端清單依處室過濾、教師端自由研習歸屬提示（[PR #43](https://github.com/chen-hwei/training-registration-gas/pull/43)） | ✅ 完成（2026-09-28） |
| **v3.29** | 處室統計視圖 Stage 2b：待審清單關鍵字建議＋全權管理者改歸屬任務（學年／狀態檢查、AuditLog 留痕）（[PR #44](https://github.com/chen-hwei/training-registration-gas/pull/44)） | ✅ 完成（2026-09-28） |
| **v3.30** | 處室統計視圖 Stage 3：年度任務統計改任務層過濾（處室管理者只看本處室任務）、補部別拆分與學校 email，年度任務分頁新增任務達成狀況儀表板＋未達成矩陣＋CSV（[PR #46](https://github.com/chen-hwei/training-registration-gas/pull/46)、[PR #47](https://github.com/chen-hwei/training-registration-gas/pull/47)） | ✅ 完成（2026-09-29） |
| **v3.31** | 處室統計視圖 Stage 4：新增研習目錄課程統計路由 `getCatalogStats`（審核狀態優先序抽成共用 helper）與研習目錄分頁課程完成狀況（課程卡片＋已登錄名單＋CSV）（[PR #48](https://github.com/chen-hwei/training-registration-gas/pull/48)、[PR #49](https://github.com/chen-hwei/training-registration-gas/pull/49)） | ✅ 完成（2026-09-29） |
| **v3.32** | 依年度任務指派管理者 Stage 1a：年度任務新增任務系列代號（回填 80 筆）；`training_scope` 格式錯誤改為無權限（fail-closed）；維運函式加部署者守衛（[PR #52](https://github.com/chen-hwei/training-registration-gas/pull/52)） | ✅ 完成（2026-09-30） |
| **v3.33** | Stage 1b：`TASK:<系列代號>` 任務管理者權限接入審核／課程／任務／統計路由；通知新增任務管理者收件與回信對象；系列代號已發最高號紀錄（[PR #53](https://github.com/chen-hwei/training-registration-gas/pull/53)） | ✅ 完成（2026-10-01） |
| **v3.34** | Stage 1c：管理後台支援任務管理者畫面；新增任務可歸入既有系列；新增任務截止日期前端檢查（[PR #54](https://github.com/chen-hwei/training-registration-gas/pull/54)） | ✅ 完成（2026-10-02） |
| **v3.35** | 公開函式曝露修正：handler／helper 共 70 支改結尾底線、23 支維運函式加部署者守衛、觸發器入口驗 `triggerUid`、`handleRequest` 型別守衛、移除 `doPost`；匿名已無法以 `google.script.run` 直呼後端（[PR #57](https://github.com/chen-hwei/training-registration-gas/pull/57)，GAS 125 版） | ✅ 完成（2026-11-13） |
| **v3.36** | 維運函式下架：刪除 9 支一次性 seed／修正／診斷函式（含會覆寫手調資料的 `fixSemesterEndDates114`、`seedMatchKeywords114`），`ensureSheetHeaders` 改私有；部署者瀏覽器也叫不到這些函式（[PR #58](https://github.com/chen-hwei/training-registration-gas/pull/58)，GAS 126 版） | ✅ 完成（2026-11-13） |
| **v3.37** | 追加匯入生效：同學年分次匯入改為合併去重，新增「取代所選學年」選項（預設不勾、勾選先確認）；匯入日期 Date 正規化、同來源重複不標 both（[PR #60](https://github.com/chen-hwei/training-registration-gas/pull/60)，GAS 127 版） | ✅ 完成（2026-11-14） |
| **v3.38** | 研習／名冊 CSV 解析改 RFC 4180：支援引號欄位內換行與 `""` 跳脫，救回 `Sch_Teacher_…` 中 279 筆被切成殘片的紀錄；選到 `.xls`／`.xlsx` 時提示另存 CSV（[PR #61](https://github.com/chen-hwei/training-registration-gas/pull/61)，GAS 128 版） | ✅ 完成（2026-11-14） |
| **v3.39** | 匯入篩選器防呆：ImportedData 開著篩選器時匯入直接中止（避免被篩掉的列掉日期造成重複），寫入後讀回日期欄比對；批次匯入逐年回報失敗原因、進度列即時標 ❌（[PR #62](https://github.com/chen-hwei/training-registration-gas/pull/62)，GAS 129 版） | ✅ 完成（2026-11-15） |
| **v3.40** | 研習匯入改增補：檔案缺漏的既有列保留、全國改用課程代碼比對（同前綴不同場次不再誤併）、無日期列可補日期；取代前 dryRun 預覽；匯入加鎖；匯入不再追加名冊快照（[PR #63](https://github.com/chen-hwei/training-registration-gas/pull/63)，GAS 130 版） | ✅ 完成（2026-11-18） |
| **v3.41** | 歷史學年名冊重建：以 110～114 學年人事一覽表覆蓋名冊快照（移除測試帳號與後到職人員）；快照另保留行政人員與留職停薪（不計入母數）；匯出前健檢與簽呈範例表只看計入母數的教師；名冊來源分列「名冊筆數／教師人數」（[PR #64](https://github.com/chen-hwei/training-registration-gas/pull/64)，GAS 131 版） | ✅ 完成（2026-11-19） |
| **v3.42** | 已結案學年達成率封存：儀表板新增「封存此學年／解除封存」，已封存學年改讀 `StatsArchive` 分頁，指標規則與兼課開關改動不再影響；匯入後清除該學年及之後的統計快取（修正累積模式只清當學年）；110～114 學年已封存（[PR #65](https://github.com/chen-hwei/training-registration-gas/pull/65)，GAS 132 版） | ✅ 完成（2026-11-20） |
| **v3.43** | 資料安全：教師送出研習紀錄、管理者新增課程改為只寫新增那一列，不再清空整張表重寫；刪除待審核紀錄只上移刪除點以下的列。工作表欄數不足時直接中止，不會動到既有資料（[PR #66](https://github.com/chen-hwei/training-registration-gas/pull/66)，GAS 133 版） | ✅ 完成（2026-12-11） |

### 已部署系統常數
| 常數 | 說明 |
|---|---|
| `TRAINING_SS_ID` | `1Wx9ccA2rfH5HB1kVB4QlUIvTS7zVmbcklHFOJI6Xj6Y`（v3.13 起優先讀 GAS 指令碼屬性，此值為 fallback 保底） |
| `TRAINING_DRIVE_ROOT_FOLDER_ID` | `1YoGvcZqlHFZdqyZdNlIuoo3a0wQ_Z1um`（同上） |
| `HUB_SPREADSHEET_ID` | `10CkSP4jGDh6Tfitljl69AJ256gV46TdGnaN170gE6BQ`（同上） |
| `SchoolPortalLib ID` | `1nAG4tkI8tlHbmrMpdvmIHdA47SFkPwO8zMujGH11rOhjteYieMxzpVFS` |
| `WEB_APP_BASE_URL` | `https://script.google.com/a/macros/zlsh.tp.edu.tw/s/AKfycbx9kbkwBcxy8XnoqIBuiUF36UGUKjaTWOA87BoKK72JO_hvE4kqxfotLmEHadWkOXAu6g/exec`（v3.5 起優先讀 GAS 指令碼屬性，此值僅作 fallback 保底） |

### ⚠️ 正確的系統網址（Google Workspace 域專用）

```
https://script.google.com/a/macros/zlsh.tp.edu.tw/s/AKfycbx9kbkwBcxy8XnoqIBuiUF36UGUKjaTWOA87BoKK72JO_hvE4kqxfotLmEHadWkOXAu6g/exec
```

> **必須使用含 `/a/macros/zlsh.tp.edu.tw/` 的 Workspace 域 URL**，才能讓頁面導覽（`?page=admin` 等相對路徑）停在 `script.google.com` 域下，避免被轉址至 `googleusercontent.com` 造成 localStorage Token 失效（白屏問題）。

### 🐛 UAT 修復紀錄（2026-05-30 ~ 2026-05-31）

UAT 期間發現並修復下列問題：

| 症狀 | 根本原因 | 修復位置 |
|---|---|---|
| 點選導覽連結後白屏，URL 變 `googleusercontent.com` | `window.top.location.href = '?page=X'` 使用相對路徑，當 `window.top` 在 `googleusercontent.com` 時仍留在錯誤域 | `config.html` 新增 `_navigate()`，從 `doGet()` 注入絕對 `APP_BASE_URL` |
| 資料載入後內容空白，API 靜默失敗 | `getValues()` 對日期格式儲存格回傳 JS `Date`，`google.script.run` postMessage 無法序列化，`withSuccessHandler` 收到 `null` | `Schema.gs` `parseSheetData_` 加入 `instanceof Date` 檢查，以 `Utilities.formatDate()` 轉字串 |
| 管理後台回傳 FORBIDDEN | `SchoolPortalLib.getUser().systemAccess` 可能已是 JS Object，`JSON.parse(Object)` 拋 SyntaxError，catch 後誤判無權限 | `程式碼.gs` Level 2 改為先 `typeof sa === 'object'` 判斷再決定是否 parse |
| 導覽列出現兩個「管理後台」連結 | `Admin.html` 靜態 `<a>` 缺 `data-admin-link="1"`，`_renderAdminNav()` 重複插入 | `Admin.html` 靜態連結補上屬性 |
| 送出成功後頁面不跳轉 | GAS iframe `allow-top-navigation-by-user-activation` 屬性，`setTimeout` 非同步回呼無使用者手勢，瀏覽器封鎖導覽 | `Submit.html` 改為成功後按鈕變「前往我的紀錄 →」由使用者點擊觸發 |
| 按鈕點擊報 `SyntaxError: Unexpected end of input` | `JSON.stringify(id)` 產生帶雙引號字串嵌入 `onclick=""` 屬性，HTML 解析截斷 | 所有 inline onclick 改用單引號包純 ID；複雜物件改從全域陣列查詢 |
| 退件後靜默失敗 | `confirmReject()` 先呼叫 `closeRejectModal()` 清空了 `_rejectTargetId`，再讀取時已為空 | 先儲存 `var targetId = _rejectTargetId` 再關 Modal |
| Hub.TrainingStats 工作表不存在時 null pointer | `getSheetByName()` 回傳 null，直接 `clearContents()` 爆錯 | `Sync.gs` 改為工作表不存在時自動建立 |
| 管理者信箱收到大量 Drive 共用通知 | `file.addViewer(email)` 預設寄送共用通知信 | `Drive.gs` 改用 Drive API v2 `Permissions.insert`，傳入 `sendNotificationEmails:false` |
| 通知系統不發信（N2 靜默失敗） | `TRAINING_CATALOG` 日期欄位儲存格格式為日期型，`parseSheetData_` 轉出 `YYYY-MM-DD`，但 `Notify.gs` 用 `/` 做 split | 解析前加 `.replace(/-/g, '/')` 統一格式 |
| 通知預覽前端永遠空白 | `previewNotification()` 回傳平面陣列，前端期望 `{ n1:[], n2:[], n3:[] }` 分組格式，且欄位名稱不符 | 後端改為分組回傳，欄位統一為 `userId`、`title` |

---

## 本地開發

```bash
# 安裝 clasp
npm install -g @google/clasp

# 登入 Google 帳號
clasp login

# 克隆專案
git clone https://github.com/chen-hwei/training-registration-gas.git
cd training-registration-gas

# 填入 .clasp.json 的 scriptId（部署後取得）
# 推送至 GAS
clasp push
```

---

## 注意事項

- 研習證明檔案依個資法限制存取，僅管理者可讀寫，上傳教師本人唯讀
- 所有含個人資料的備份禁止設定公開連結
- 試算表 ID、網址等組態存放於 GAS 指令碼屬性（`PropertiesService`），換部署時改屬性即可
- Token 使用 `CacheService`（非 `PropertiesService`），TTL 6 小時，自動回收
- 登錄、審核、研習目錄與年度任務的寫入均以 `LockService` 保護，防止多人同時送出時資料錯位；研習統計模組與每晚同步未加鎖
- 手機拍攝的研習證明照片會在前端自動以 Canvas API 壓縮至 2MB 以下，再轉 Base64 上傳
- 通知信從腳本擁有者的學校 Gmail 寄出（`MailApp`），每日配額 1,500 人次；教師信改分組 BCC 群發，`to` 固定為系統回信地址、教師名單一律走 `bcc`，嚴禁互見；以 `CacheService` 防止同一教師/同一管理者同一天重複收到相同通知
- 管理者**實際收信**對象依任務/紀錄所屬處室精準路由（v3.24 起，`task_6e2d40af` Stage D）：單一處室彙整信 Reply-To 動態指向該處室承辦人，橫跨多處室或查無對應管理者時退回系統信箱並留痕；`previewNotification_`（預覽）與 `_runOverdueNotification_`（實際寄信，觸發器入口 `checkAndNotifyOverdue`）共用同一份計算結果，兩者口徑保證一致，Stage A／B／D 過渡狀態至此結案；v3.33 起收件人另含該任務系列的任務管理者（處室 ∪ 任務 ∪ 全權）

## 系統設計哲學

本系統的定位是「**輔助收件 + 清單管理 + 提醒通知**」，不是自動認列系統。所有研習時數的認列均由行政人員**人工確認後點擊核准**，系統不自動判斷時數、日期或研習對象是否符合規定，確保行政彈性。

- ✅ 系統負責：收件、附件保存、清單管理、通過登錄、查詢紀錄、逾期提醒
- ❌ 系統不做：自動判斷時數是否達標、自動判斷研習對象是否符合、超過截止日自動拒絕
