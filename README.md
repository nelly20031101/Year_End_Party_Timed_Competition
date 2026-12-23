# 尾牙遊戲大廳｜GitHub Pages 部署說明

這份壓縮檔提供兩款已連接 Firebase 的網頁遊戲，可在你自己的 GitHub 帳號發布。解壓縮後會取得可直接使用的靜態網頁。

**只需設定 GitHub Pages，不需要安裝 Node.js、Firebase CLI、執行 npm install、Build、部署 Cloud Functions，或建立另一個 Firebase 專案。**

## 1. 檔案結構

```text
index.html                 # 遊戲大廳
emoji/
  index.html               # Emoji 猜詞語
  firebase-config.js       # 兩款遊戲使用的公開 Firebase 連線設定
timer/
  index.html               # 人體碼錶
.nojekyll                  # 讓 GitHub Pages 直接發布靜態檔案
README.md                  # 本部署說明
```

保留上述名稱與資料夾層級。兩個遊戲使用相對路徑連回首頁，且人體碼錶會從 `emoji/firebase-config.js` 讀取同一套設定。

## 2. 建立 GitHub Repository

1. 登入 [GitHub](https://github.com/)。
2. 點選右上角 `+` → **New repository**。
3. Repository name 可以使用 `year-end-party-games` 或任意名稱。
4. 選擇 **Public**，GitHub Free 就能使用 Pages。
5. 可勾選 **Add a README file** 讓 Repository 先建立 `main` 分支，稍後上傳本檔覆蓋預設 README。
6. 點選 **Create repository**。

## 3. 上傳網頁檔案

### 方式 A：使用 GitHub 網頁操作（初次部署推薦）

1. 在本機解壓縮 ZIP，開啟解壓後的資料夾。
2. 在 GitHub Repository 的 **Code** 分頁選擇 `Add file` → **Upload files**。
3. 將根目錄的 `index.html`、`README.md`、`emoji` 資料夾及 `timer` 資料夾一起拖曳至上傳區域，保留目錄結構。
4. 若 `.nojekyll` 由於是隱藏檔未被上傳，返回 Code 分頁後使用 `Add file` → `Create new file`，檔名填 `.nojekyll`，直接建立空檔。
5. 使用提交訊息 `Publish year-end party games`，選擇直接提交到 `main` 分支，點選 **Commit changes**。
6. GitHub 根目錄應能直接看到 `index.html`，點進 `emoji/` 與 `timer/` 應能看到各自的 `index.html`。

### 方式 B：使用 Git 指令（可選）

如果使用終端機，請先開啟解壓後的資料夾。建立一個沒有勾選 Add a README file 的空 Repository，再執行：

```bash
git init -b main
git add .
git commit -m "Publish year-end party games"
git remote add origin https://github.com/你的帳號/你的專案名稱.git
git push -u origin main
```

將上述 GitHub 網址換成自己 Repository 的網址。若 Repository 已有初始 README，建議先採用方式 A，或先 clone Repository 再把網頁檔案複製到根目錄。

## 4. 啟用 GitHub Pages

1. 進入該 Repository 的 **Settings**。
2. 左側選擇 **Pages**。
3. 在 **Build and deployment** 的 Source 選擇 **Deploy from a branch**。
4. Branch 選擇 `main`，資料夾選 `/(root)`。
5. 點選 **Save**。
6. 等待發布成功（可能數分鐘，最長約十分鐘）。可在 **Actions** 分頁查看 Pages 部署執行狀態。
7. 回到 **Settings → Pages**，開啟顯示的正式網站網址。

官方說明：[設定 GitHub Pages 發布來源](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 5. 開啟兩款遊戲

假設你的 GitHub Pages 網址為 `https://你的帳號.github.io/year-end-party-games/`，網址如下：

| 用途 | 路徑（接在首頁網址之後） |
| --- | --- |
| 遊戲大廳 | 首頁網址 |
| Emoji 玩家 | `emoji/` |
| Emoji 主持人 | `emoji/#host` |
| 人體碼錶玩家／投影 | `timer/` |
| 人體碼錶主持人 | `timer/#host` |

玩家直接選擇組別，Anonymous Authentication 會在背景建立登入身分。主持人使用活動管理員另外提供的密碼。

人體碼錶可按 `1`～`4` 選組，按空白鍵開始／停止計時，結果畫面按空白鍵或 Enter 繼續，按 `T` 切換是否顯示計時秒數。主持人從手機設定 1～120 秒的目標；若不換題，下一回合會沿用。

## 6. 測試與更新

- 在首頁點選兩個遊戲連結，確認頁面載入正常，再點選「回到首頁」。
- 確認玩家頁面和主持人頁面都能連線並讀取遊戲狀態。
- 需要實測作答或計時寫入時，先與原 Firebase 專案管理員確認沒有正式比賽進行中。
- 未來修改 HTML 或 CSS，將新版檔案提交到 `main` 分支，GitHub Pages 會自動更新。若瀏覽器仍顯示舊版本，可強制重新整理。
- 若首頁顯示 404，確認 Pages 來源為 `main` 和 `/(root)`、檔名為小寫 `index.html`，且沒有多包一層資料夾。
- 如果網頁顯示 Firebase 連線失敗，先確認網路正常並且 `emoji/firebase-config.js` 存在，再通知原 Firebase 專案管理員檢查後端狀態或網域限制。

## 7. 關於共用的 Firebase 後端

本版本已連到現有的 `year-end-party-166e2` Firebase 專案，所以部署自己的 GitHub Pages 網址後，兩個網站仍會共用同一場遊戲狀態、主持人密碼、題庫與成績報表。任何正式操作會影響共同的比賽資料；各網站可分別投影或供玩家使用，但不能獨立舉辦不同場次的比賽。計費及雲端資源也仍由現有 Firebase 專案承擔。

Google Sheets 報表由已部署的後端更新，Emoji 使用 `answers` 與 `結果`，人體碼錶使用 `scores` 與 `碼錶結果`。

網頁內的 Firebase Web 設定屬於公開用戶端設定，用來連接既有服務。主持人密碼、題庫答案、Google Sheets ID、服務帳戶金鑰、Apps Script 原始碼與 Cloud Functions 的伺服器端程式都沒有放進這份網站壓縮檔。

官方說明：[Firebase 前端 API Key](https://firebase.google.com/docs/projects/api-keys)
