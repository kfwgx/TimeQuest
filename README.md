# TimeQuest：時間管理與習慣追蹤

安裝在手機上的每日排程工具，左右滑動切換時間軸和待辦事項，也能記錄每天的習慣。離線可用。

## 功能
- 每日時間軸與待辦事項。
- 週曆、月曆排程。
- 習慣打卡。
- 匯出與匯入 JSON 備份。

## 使用技術
HTML、CSS、JavaScript（沒有使用框架）、Service Worker、Web App Manifest、GitHub Actions

## 我負責的部分
提出需求、設計功能和測試，程式由 AI 撰寫。

## 資料夾內容
| 位置 | 內容 |
|---|---|
| `index.html` | 入口 |
| `js/pages/` | 首頁、排程、習慣三個頁面 |
| `js/components/` | 時間軸、待辦清單、日曆、對話框 |
| `js/db.js`、`js/backup.js` | 資料儲存與備份 |
| `sw.js` | 離線快取 |
| `css/` | 樣式 |

## 怎麼使用
在 Windows 執行：
```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```
再用瀏覽器打開 `http://localhost:8080`。推送到 GitHub 後會自動更新 GitHub Pages 上的網站。

資料只存在瀏覽器裡，換手機或清除瀏覽器資料之前，請先在 App 裡匯出備份。
