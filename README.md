# TimeQuest

把一天的行程、待辦事項和習慣放在同一個手機畫面裡。打開網頁就能用，也能加到手機主畫面，不需要註冊帳號。

**[開啟 TimeQuest](https://raspberrypirogrt.github.io/TimeQuest/)**（建議用手機開啟）

![TimeQuest 的首頁時間軸、每週排程與習慣統計畫面](docs/images/hero.png)

<sub>本頁畫面都是 App 的實際截圖，行程、任務和習慣紀錄是示範資料。主視覺的外框是後製加上的。</sub>

## 解決什麼問題

行程表、待辦清單和習慣紀錄常常分散在不同的 App，要來回切換才知道現在該做什麼。TimeQuest 把三者放在一起：

- **現在該做什麼**：看時間軸。
- **今天還剩什麼**：往左滑，看待辦事項。
- **習慣有沒有持續**：看習慣統計和月曆。

## 功能

### 今天的時間軸與待辦

<table>
  <tr>
    <td width="33%"><img src="docs/images/home-timeline.png" alt="首頁時間軸，標示目前時間與剩餘時間"></td>
    <td width="33%"><img src="docs/images/home-tasks.png" alt="今日待辦，分成進度任務與習慣任務"></td>
    <td width="33%"><img src="docs/images/add-schedule.png" alt="新增排程的視窗，可選時間、名稱與圖示"></td>
  </tr>
  <tr>
    <td>已經過去的時段會亮起，進行中的項目顯示剩餘時間。</td>
    <td>任務可以設期限、拆成子任務。當天的習慣也會列在這裡。</td>
    <td>設定時間、名稱和圖示就能新增，也支援跨過午夜的行程。</td>
  </tr>
</table>

### 每週排程

<table>
  <tr>
    <td width="33%"><img src="docs/images/schedule-week.png" alt="每週排程，日期下方的圓點表示當天有內容"></td>
    <td width="33%"><img src="docs/images/schedule-template.png" alt="週二的預設模板"></td>
    <td width="33%"><img src="docs/images/task-pool.png" alt="任務池，存放還沒決定日期的任務"></td>
  </tr>
  <tr>
    <td>切換日期和週次。日期下方的圓點表示當天有排程、任務或習慣。</td>
    <td>把每週固定的行程存成模板，新增排程時按「套用預設」帶入。</td>
    <td>還沒決定哪天做的事先放進任務池，按 + 加到選定的日期。</td>
  </tr>
</table>

### 習慣追蹤

<table>
  <tr>
    <td width="33%"><img src="docs/images/habits-stats.png" alt="習慣統計，顯示達成次數、連續天數與月曆"></td>
    <td width="33%"><img src="docs/images/habits-manage.png" alt="管理習慣，每個習慣都有一個啟動動作"></td>
  </tr>
  <tr>
    <td>達成次數、連續天數和月曆。綠色實心是完成，只有外圈是只做了啟動動作。</td>
    <td>每個習慣都要設一個容易開始的「啟動動作」，例如運動前先換上運動服。</td>
  </tr>
</table>

## 運作方式

```mermaid
flowchart LR
    A[每週模板] -->|套用預設| B[每日排程]
    B --> C[首頁時間軸]
    D[任務池] -->|加到選定日期| E[當天待辦]
    F[習慣設定] -->|到了重複日自動產生| E
    E -->|勾選習慣| G[習慣統計與月曆]
```

所有資料都存在你自己的瀏覽器裡，App 沒有後端伺服器，也不會上傳你的行程。

## 快速開始

1. 用手機瀏覽器打開 <https://raspberrypirogrt.github.io/TimeQuest/>。
2. 從瀏覽器選單選「加入主畫面」，之後就能像一般 App 一樣開啟。
3. 按右下角的 + 新增第一筆行程，左右滑動切換時間軸和待辦。

> [!IMPORTANT]
> 資料只存在瀏覽器裡。換手機或清除瀏覽器資料之前，請先到「習慣」的統計頁按「匯出備份 (JSON)」。匯入備份會完全覆寫現有資料。統計頁要先建立至少一個啟用中的習慣，才會出現備份按鈕。

---

以下是技術內容。

## 技術棧

| 項目 | 使用技術 |
|---|---|
| 介面 | HTML、CSS、JavaScript（ES Modules），沒有使用框架，也不需要建置步驟 |
| 資料儲存 | IndexedDB，分成排程、任務、習慣、習慣紀錄、模板 5 個資料表 |
| 安裝與離線 | Web App Manifest、Service Worker |
| 手勢 | 觸控與滑鼠拖曳切換子頁面 |
| 部署 | GitHub Actions 自動發布到 GitHub Pages |

## 我負責的部分

- 提出需求。
- 設計功能。
- 測試。

程式由 AI 撰寫。

## 資料夾內容

| 位置 | 內容 |
|---|---|
| `index.html` | 入口 |
| `js/app.js` | 啟動、分頁切換 |
| `js/pages/` | 首頁、排程、習慣三個頁面 |
| `js/components/` | 時間軸、待辦清單、週選擇器、日曆、對話框 |
| `js/swipe.js` | 左右滑動 |
| `js/db.js`、`js/backup.js` | 資料儲存與備份 |
| `sw.js`、`manifest.json` | 離線快取、安裝到主畫面的設定 |
| `css/` | 樣式 |
| `docs/images/` | 這份說明使用的截圖 |

## 在自己的電腦執行

在 Windows 的專案資料夾執行：

```powershell
powershell -ExecutionPolicy Bypass -File serve.ps1
```

再用瀏覽器打開 `http://localhost:8080`。不能直接點兩下 `index.html` 開啟，因為 JavaScript 模組需要透過網頁伺服器載入。

推送到 `main` 分支後，GitHub Actions 會自動更新網站。修改程式時要一併更新 `sw.js` 裡的 `CACHE_NAME`，否則使用過的裝置會繼續看到舊版。

## 已知限制

- 沒有雲端同步，不同裝置的資料不會互通。
- 沒有提醒通知。
- 第一次使用需要網路，之後可以離線開啟。離線時備份功能可能無法使用，因為 `js/backup.js` 還沒有列入快取清單。
- 字型來自 Google Fonts，離線時可能改用系統字型。
- 當天新產生的習慣任務，第一次開啟時不會立刻顯示，切換到其他分頁再回到首頁就會出現。
- 備份有兩個入口：統計頁的按鈕，以及長按底部標籤列的選單。兩者的檔案格式不同，匯出和匯入要用同一個入口。
