# 跨平台整合規劃：單一入口網站 × API × MCP

> 適用：文化國中 AI 導入教學公開課（理化 5-1 溫度與溫度計）
> 現有網站：https://wenhua-ai-thermometer.vercel.app（學生學習單）、`/hub/`（課堂整合站）
> Repo：https://github.com/similaitw/wenhua-ai-thermometer
> 整理日期：2026-12-08

---

## 1. 問題：目前課堂操作太亂

公開課現場觀察到：

- **同一份學習單有三個版本**：紙本、Kami PDF、Google 文件（全班共用一份，12 人以上同時編輯，有人卡在「要求編輯權限」）。
- **分頁太多**：宜蘭快樂 e 學院、OHA、Classroom、Docs、Kami、因材網、均一，至少 6–7 個分頁。
- **資料轉手兩次**：e度 的回覆要先讀，再手抄到紙本或打進 Docs，「我和 AI 對話」欄常常是空白。
- **黑板寫的是入口清單**（因材網 56_Bb、均一 069V／070V、e度、Classroom），不是「現在做哪一步」。

**目標**：一個入口、一份學習單、兩個分頁（學習單＋e度），老師一頁就能看全班進度。

---

## 2. 名詞：API 和 MCP 的差別

| | API | MCP（Model Context Protocol） |
|---|---|---|
| 給誰用 | 網站／程式 | AI 助理（如 Claude） |
| 用途 | 網站自動派發作業、讀取繳交、存檔 | 讓 AI 讀寫外部工具，例如整理全班學習單、產生追問題 |
| 本專案角色 | 學生端入口網的串接 | **只放在老師端** |
| 認證 | OAuth 2.0（學校 Google 帳號） | 使用者自己的連接器授權 |

---

## 3. 平台盤點

| 平台 | 用途 | 登入方式 | 可串接程度 | API／MCP | 狀態 |
|---|---|---|---|---|---|
| 教育雲端帳號（縣市 OpenID） | 單一簽入 | OpenID Connect 1.0 / OAuth 2.0 | 登入整合 | 介接需向教育部／縣市申請 | 待確認申請流程 |
| 因材網 | 知識節點、任務、後台完成率 | 教育雲端帳號 | **只能深層連結** | 查無公開學習資料 API | 用連結 |
| e度（因材網內 AI） | 學生 AI 對話 | 同因材網 | **只能連結，不能從外部送提示詞** | 無 | 學生端 AI 仍用 e度 |
| 均一教育平台 | 影片、練習 | 教育雲端帳號／Google | 深層連結 | 待確認 | 用連結 |
| OHA 雲端教室 | 出席、學習管理 | 待確認 | 待確認 | 待確認 | 問廠商／縣網 |
| Kami | PDF 標註 | Google | 待確認 | 待確認 | 建議課中先不用 |
| Google Classroom | 派發、繳交 | 學校 Google 帳號 | **完整資料串接** | Classroom API v1 | 需管理員核准 OAuth |
| Google Drive／Docs | 學習單副本、存檔 | 學校 Google 帳號 | 完整資料串接 | Drive API v3、Docs API v1 | 需管理員核准 OAuth |
| Claude（老師端） | 分析學習單、產生追問 | 老師個人帳號 | 透過 MCP 連接器 | Google Drive 連接器（已有）、自建 Classroom MCP | 只限老師使用 |
| GitHub | 原始碼 | — | — | gh／GitHub MCP | 已建 repo |
| Vercel | 網站託管 | — | — | Vercel API／MCP | 已部署 |

> 「待確認」：我查不到公開文件，要先問學校資訊組、縣網中心或廠商，不要先假設可以串。

---

## 4. 架構（三層，由簡到難）

```mermaid
flowchart TB
  subgraph 學生端
    S[學生 Chromebook]
    P[單一入口網<br/>本節步驟＋學習單]
    E[因材網 e度]
  end
  subgraph 老師端
    T[老師後台<br/>本節設定＋全班進度]
    C[Claude + MCP<br/>分析／追問]
  end
  subgraph Google Workspace
    CR[Classroom API]
    DR[Drive / Docs API]
  end
  SSO[教育雲端帳號 SSO]

  S --> P
  P -- 深層連結 --> E
  P -- 深層連結 --> 因材網/均一
  SSO -. 登入 .-> E
  P -- 繳交 --> DR
  T -- 派發每人副本 --> CR
  CR --> DR
  T -- 讀取繳交 --> CR
  C -- MCP 讀取 --> DR
  C -- 產生追問題 --> T
```

### 第一層：導覽入口（不用申請，今天就能做）

- 學生首頁只顯示「本節步驟」，每一步一個大按鈕，連到因材網知識節點、e度、均一影片、Classroom 作業。
- 老師在後台設定每節課的步驟與連結（存在網站設定檔，例如 `lessons/2026-12-08.json`）。
- 學習單內建：先寫想法才解鎖 AI 按鈕、提示詞一鍵複製、個資檢查、一鍵繳交。
- 建議 Chromebook 用分割畫面：學習單 Alt＋[、e度 Alt＋]。

### 第二層：Google 串接（需管理員核准）

| 功能 | API 方法 | 說明 |
|---|---|---|
| 派發每人一份學習單 | `courses.courseWork.create`，材料用 `driveFile` 並設 `shareMode: STUDENT_COPY` | 取代全班共用一份 Docs |
| 讀取全班繳交狀態 | `courses.courseWork.studentSubmissions.list` | 老師後台顯示進度 |
| 讀取學習單內容 | Docs API `documents.get` | 給老師端彙整 |
| 複製範本 | Drive API `files.copy` | 每節課從範本產生 |
| 取得班級名單 | `courses.students.list` | 只取座號與帳號，不存其他個資 |

建議 OAuth 權限只申請需要的範圍：

- `classroom.courses.readonly`
- `classroom.coursework.students`
- `classroom.rosters.readonly`
- `drive.file`（只碰網站自己建立的檔案）

**不申請**：Gmail、整個 Drive 讀寫、通訊錄。

### 第三層：老師端 AI（MCP）

- 用 Claude 的 Google Drive 連接器讀取全班繳交的學習單（已去識別化）。
- 依 A–D 規準彙整全班：常見迷思、沒做到「事實／推論」區分的組別、值得延伸的好問題。
- 產生下一節的概念檢核追問，由老師確認後再使用。
- Classroom 若要讓 AI 直接讀取，需要**自建 Classroom MCP server**，包一層 Classroom API，只開放唯讀工具，例如 `list_submissions`、`get_doc_text`。
- **學生端不接 Claude**：一般帳號限 18 歲以上，學生應使用學校核可、有學習歷程紀錄的 e度。

---

## 5. 資料流與個資原則

1. 入口網只存「課程設定與連結」，**不存學生作答**。
2. 學生作答存在學校 Google 帳號（Drive／Classroom）或學生自己的瀏覽器。
3. 給 AI 的內容一律先去識別化：不含姓名、座號、帳號、照片、電話、Email。
4. 網站內建個資檢查：長串數字、手機號碼、Email、學生自己填的姓名，偵測到就擋下。
5. 公開網站（Vercel）不放學生資料；授課老師的姓名、學校資訊，視需要拿掉。
6. 串接 Classroom API 前送學校／縣網資安審查，寫清楚用途、權限範圍、資料保存期限。

---

## 6. 實作順序與待辦

### 第一階段：導覽入口（1–2 天）

- [ ] 學生首頁改成「本節步驟」按鈕列
- [ ] 老師可編輯的本節設定（JSON），push 到 GitHub 就自動部署
- [ ] Vercel 專案在 Settings → Git 連結 repo，開啟自動部署
- [ ] 每個步驟加上因材網／均一的深層連結

### 第二階段：Google 串接（核准後 1–2 週）

- [ ] 向學校資訊組確認 Workspace 能否核准第三方 OAuth 應用程式
- [ ] 在 Google Cloud 建專案、設定 OAuth 同意畫面（內部）
- [ ] Vercel Serverless Function 實作派發、讀取繳交
- [ ] 老師後台：全班進度表（誰完成哪一步）

### 第三階段：老師端 AI

- [ ] 老師用 Claude＋Google Drive 連接器試做全班彙整
- [ ] 評估是否需要自建唯讀 Classroom MCP server

---

## 7. 要問學校／廠商的問題

1. 學校 Google Workspace 能否核准第三方 OAuth 應用程式？誰是管理員？
2. 因材網有沒有提供學校端的資料匯出或 API？（例如任務完成率）
3. OHA 雲端教室有沒有 API 或 LTI 介接？
4. Kami 在學校的授權方案有沒有 API？課中是否還需要？
5. 網站若要接教育雲端帳號登入，申請窗口與審查流程是什麼？
6. 學生學習單資料可以存在哪裡、保存多久？

---

## 8. 現有資源

| 項目 | 位置 |
|---|---|
| 學生學習單 | https://wenhua-ai-thermometer.vercel.app |
| 課堂整合站 | https://wenhua-ai-thermometer.vercel.app/hub/ |
| 原始碼 | https://github.com/similaitw/wenhua-ai-thermometer |
| 教育雲端帳號 | https://www.sso.edu.tw |
| Google Classroom API 文件 | https://developers.google.com/classroom |
| Google Drive API 文件 | https://developers.google.com/drive |
| MCP 規格 | https://modelcontextprotocol.io |
