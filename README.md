# expiry-manager-demo
物品與效期管理系統｜個人開發作品展示

## 專案介紹

本專案以日常生活中的食品、化妝品及生活用品管理為出發點，開發一套網頁式物品管理系統。

透過資料庫管理、使用者權限控制及自動效期計算，協助使用者追蹤物品期限，並提供個人及共同物品管理功能。

## 主要功能

- 使用者登入與登出
- 管理員帳號管理
- 物品新增、修改與刪除
- 關鍵字搜尋與物品分類
- 有效期限與開封後期限計算
- 正常、即將到期及已過期狀態顯示
- 個人及共同物品管理
- 物品照片上傳
- 本機與雲端資料庫連線配置


## 系統操作展示

### 1. 使用者登入與物品管理

透過帳號登入系統，提供物品搜尋、分類及個人與共同物品管理功能。

| 使用者登入 | 物品管理首頁 |
| :---: | :---: |
| <img src="screenshots/login.png" width="260"> | <img src="screenshots/dashboard.webp" width="260"> |

### 2. 新增與編輯物品

支援物品分類、有效期限、開封日期、開封後使用期限及照片管理。

| 新增物品 | 編輯物品 |
| :---: | :---: |
| <img src="screenshots/add-item.png" width="260"> | <img src="screenshots/edit-item.png" width="260"> |

### 3. 效期判斷與手機拍照

自動計算剩餘使用天數，透過不同顏色區分效期狀態，並支援手機拍照及圖片上傳。

| 效期狀態 | 手機拍照與上傳 |
| :---: | :---: |
| <img src="screenshots/expiry-status.webp" width="260"> | <img src="screenshots/photo-upload.png" width="260"> |

## 開發技術

| 類別 | 技術 |
| --- | --- |
| 前端 | HTML、CSS、Jinja2 |
| 後端 | Python、Flask |
| 資料庫 | SQLite、PostgreSQL |
| 雲端儲存 | Supabase Storage |
| 身分驗證 | Flask Session、Werkzeug |
| 部署相關 | Gunicorn |
| 版本控制 | GitHub |

## 系統設計

- 透過 Flask 處理網頁請求與後端邏輯。
- 使用 SQL 進行物品及帳號資料管理。
- 透過使用者身分及角色區分資料存取範圍。
- 比較原始有效期限與開封後期限，計算實際到期日。
- 透過環境變數配置本機及雲端服務。

## 專案結構

    expiry-manager/
    ├── app.py
    ├── requirements.txt
    ├── .gitignore
    ├── templates/
    └── static/
        └── uploads/

## 後續優化方向

- 強化資料驗證及系統安全性
- 增加自動化功能測試
- 優化使用者操作介面
- 擴充主動到期通知功能

## 作者

Cathleen Kuo
