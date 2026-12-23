
# 物品管家｜物品與效期管理系統

Personal Inventory & Expiry Management System

**個人開發作品｜已完成基礎功能開發與雲端部署**

## 專案介紹

本專案以日常生活中的食品、化妝品、
保健品及生活用品管理為出發點，
開發一套網頁式物品與效期管理系統。

透過資料庫管理、使用者權限控制及自動效期計算，
協助使用者管理物品資訊、追蹤有效期限，
並提供個人物品與多人共享管理功能。

系統採用 Web Application 架構，
可透過電腦及手機瀏覽器進行操作。

透過此專案學習前後端整合、資料庫設計、
使用者身分驗證、API 串接及雲端部署等技術。

## 開發技術

| 類別 | 技術與應用 |
| --- | --- |
| 前端 | HTML、CSS、Jinja2 |
| 後端 | Python、Flask |
| 本機資料庫 | SQLite |
| 雲端資料庫 | PostgreSQL |
| 雲端圖片儲存 | Supabase Storage |
| 身分驗證 | Flask Session、Werkzeug |
| API 串接 | Python Requests、REST API |
| 日期運算 | datetime、python-dateutil |
| 網頁伺服器 | Gunicorn |
| 雲端部署 | Render |
| 版本控制 | Git、GitHub |

## 主要功能

- 使用者登入與登出
- 管理員帳號管理
- 物品新增、修改與刪除
- 關鍵字搜尋與物品分類
- 有效期限與開封日期設定
- 開封後使用期限計算
- 剩餘使用天數自動計算
- 正常、即將到期及已過期狀態顯示
- 個人及共同物品管理
- 手機拍照與物品照片上傳
- 本機及雲端資料庫連線配置

## 系統架構

```mermaid
flowchart TD
    A[使用者：電腦或手機瀏覽器] --> B[前端介面 HTML / CSS / Jinja2]
    B <--> C[Python Flask 後端]
    C --> D[帳號身分驗證]
    C --> E[物品資料管理]
    C --> F[效期計算與狀態判斷]
    C --> G[圖片上傳處理]
    D --> H[(SQLite / PostgreSQL)]
    E <--> H
    G --> I[本機圖片儲存]
    G --> J[Supabase Storage]
```

### 前端介面

使用 HTML、CSS 及 Jinja2 建立網頁介面，
提供登入、物品清單、新增物品及編輯物品等操作頁面，
並支援電腦及手機瀏覽器使用。

### 後端程式

透過 Flask 處理網頁請求、路由管理、
使用者登入、物品資料操作及效期計算等功能。

### 資料庫管理

使用 SQL 進行帳號與物品資料管理，
並透過環境變數配置 SQLite 或 PostgreSQL，
支援本機及雲端部署環境。

### 雲端圖片儲存

支援本機圖片儲存及 Supabase Storage，
透過 REST API 處理圖片上傳，
並將圖片檔名或網址記錄至資料庫。

## 效期判斷邏輯

系統除了記錄物品原始有效期限，
亦支援設定開封日期及開封後使用期限。

開封後使用期限支援以下時間單位：

- 天（Days）
- 週（Weeks）
- 月（Months）
- 年（Years）

當物品同時具有原始有效期限及開封後期限時，
系統會取兩者中較早的日期作為實際到期日，
並自動計算剩餘使用天數。

### 效期計算流程

```mermaid
flowchart TD
    A[讀取物品期限資料] --> B{是否設定開封日期及使用期限?}
    B -->|Yes| C[計算開封後到期日]
    B -->|No| D[使用原始有效期限]
    C --> E[取兩個期限中較早的日期]
    D --> F[計算剩餘天數]
    E --> F
    F --> G{剩餘天數}
    G -->|小於 0 天| H[已過期]
    G -->|0 至 7 天| I[即將到期]
    G -->|超過 7 天| J[正常]
```

### 效期狀態判斷標準

| 狀態 | 判斷條件 |
| --- | --- |
| 正常 | 剩餘天數大於 7 天 |
| 即將到期 | 剩餘天數為 0～7 天 |
| 已過期 | 剩餘天數小於 0 天 |

### 效期計算範例

以下為示範計算情境：

| 項目 | 設定值 |
| --- | --- |
| 物品名稱 | 保濕乳液 |
| 原始有效期限 | 2027/06/30 |
| 開封日期 | 2026/12/01 |
| 開封後使用期限 | 2 個月 |
| 開封後到期日 | 2027/02/01 |
| 實際到期日 | 2027/02/01 |

系統會選擇較早的日期 2027/02/01，
避免僅依原始有效期限進行管理。

## 使用者與資料權限設計

系統依照使用者身分及管理員角色，
區分物品資料的存取與操作範圍。

| 功能 | 一般使用者 | 管理員 |
| --- | :---: | :---: |
| 使用者登入與登出 | Yes | Yes |
| 查看個人物品 | Yes | Yes |
| 查看共同物品 | Yes | Yes |
| 新增物品 | Yes | Yes |
| 編輯及刪除自己的物品 | Yes | Yes |
| 查看所有使用者的物品 | No | Yes |
| 建立及查看使用者帳號 | No | Yes |

密碼透過雜湊方式儲存，
並使用 Flask Session 記錄登入身分。

目前採由管理員建立帳號的方式，
未開放一般訪客自行註冊。

## 資料庫設計

系統主要包含使用者資料表及物品資料表。

### Users Table

| 欄位 | 用途 |
| --- | --- |
| id | 使用者識別編號 |
| username | 使用者名稱 |
| password | 密碼雜湊值 |
| is_admin | 管理員角色標記 |

### Items Table

| 欄位 | 用途 |
| --- | --- |
| id | 物品識別編號 |
| name | 物品名稱 |
| category | 物品分類 |
| expiry_date | 原始有效期限 |
| opened_date | 開封日期 |
| use_after_open | 開封後使用期限數值 |
| use_after_open_unit | 使用期限單位 |
| image_filename | 圖片檔名或網址 |
| owner_id | 物品擁有者編號 |
| is_shared | 物品共享狀態 |

透過 owner_id 區分物品擁有者，
並使用 is_shared 記錄物品的共享範圍。

## 系統實際操作畫面

### 1. 使用者登入與物品管理

透過使用者帳號登入系統，
提供物品搜尋、分類及個人與共同物品管理功能。

| 使用者登入 | 物品管理首頁 |
| :---: | :---: |
| <img src="screenshots/login.png" width="260"> | <img src="screenshots/dashboard.webp" width="260"> |

### 2. 新增與編輯物品

支援物品名稱、物品分類、共享範圍、
有效期限、開封日期、開封後使用期限及照片管理。

| 新增物品 | 編輯物品 |
| :---: | :---: |
| <img src="screenshots/add-item.png" width="260"> | <img src="screenshots/edit-item.png" width="260"> |

### 3. 效期判斷與手機拍照

系統自動計算物品剩餘使用天數，
透過不同顏色區分物品效期狀態。

手機使用者亦可透過瀏覽器支援的檔案選擇功能，
使用相機拍照或選取圖片進行上傳。

| 效期狀態 | 手機拍照與上傳 |
| :---: | :---: |
| <img src="screenshots/expiry-status.webp" width="260"> | <img src="screenshots/photo-upload.png" width="260"> |

## 程式設計重點

### 前後端整合

透過 Flask 路由處理使用者網頁請求，
整合 HTML 表單、後端程式邏輯及資料庫操作，
完成物品新增、查詢、修改及刪除功能。

### 資料庫操作

使用 SQL 進行資料新增、查詢、更新及刪除，
並透過參數化查詢處理使用者輸入的查詢值。

### 自動化效期計算

根據原始有效期限與開封後使用期限，
自動計算實際到期日、剩餘天數及物品效期狀態。

### 多使用者資料管理

透過使用者識別編號、共享狀態及管理員角色，
區分個人物品、共同物品及管理員可查看的資料範圍。

### 本機與雲端環境配置

透過環境變數配置資料庫連線及雲端服務，
支援本機 SQLite 資料庫與雲端 PostgreSQL 資料庫。

## 原始專案程式架構

```text
expiry-manager/
├── app.py
├── requirements.txt
├── .gitignore
├── templates/
│   ├── login.html
│   ├── register.html
│   ├── index.html
│   ├── add.html
│   ├── edit.html
│   ├── admin_users.html
│   ├── admin_add_user.html
│   └── settings.html
└── static/
    └── uploads/
```

| 檔案或資料夾 | 用途 |
| --- | --- |
| app.py | Flask 後端主要程式 |
| requirements.txt | Python 套件依賴設定 |
| .gitignore | Git 資料排除設定 |
| templates/ | 網頁介面模板 |
| static/uploads/ | 本機圖片儲存目錄 |

以上為原始開發專案架構，
本公開展示專案未包含原始程式碼。

## 系統部署

系統已部署於 Render 雲端平台，
並具備 PostgreSQL 資料庫及 Supabase Storage 的整合設計。

- Web Hosting：Render
- Database：SQLite / PostgreSQL
- Image Storage：Local Storage / Supabase Storage
- Web Server：Gunicorn
- Version Control：GitHub

## 後續優化方向

- [ ] 強化資料驗證及系統安全性
- [ ] 完善帳號設定及資料庫初始化
- [ ] 增加自動化功能測試
- [ ] 改善圖片上傳驗證機制
- [ ] 優化使用者操作介面
- [ ] 擴充主動到期通知功能

## 專案狀態

目前已完成網頁系統的基礎功能開發與雲端部署，
包含使用者權限管理、物品效期追蹤、
資料庫整合及圖片上傳等功能。

系統已部署於 Render，
可透過電腦及手機瀏覽器進行操作。

此 Repository 僅供個人作品成果展示，
包含專案介紹、系統架構、技術設計及實際操作畫面，
原始程式碼未公開。

## 作者

Cathleen Kuo
