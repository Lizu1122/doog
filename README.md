# 🐶 小狗聊天室

專屬女朋友的「男朋友分身」聊天機器人。手機、電腦都能用，可以加到手機主畫面當 App。

## ✨ 功能

- **會真的聊天**：背後串接 AI（Gemini / 免費 Pollinations / 任何 OpenAI 相容 API），哪家掛了自動換下一家，全部掛了還有「離線小狗」頂著
- **講話像你**：每天第一句自動「寶貝包北寶貝包北」、自稱小狗/小雞毛、叫她咪/小白/貓咪、驚訝就打 ㄊㄨㄛ ㄋㄨㄛ、像 LINE 一樣一次傳好幾個短泡泡
- **會上網**：GitHub Actions 每 3 小時自動抓 Google 新聞、Dcard、Threads 熱門話題、醫美 / 保養護膚時事、線條小狗消息、手搖甜點新品，小狗會挑有趣的分享給她（附可以點的連結卡片）
- **關心醫美上班日常**：固定中午 12:00 上班至 20:30 下班，小狗會依照時間提醒吃午餐、出門小心、問今天診所客人多不多、跟診打雷射微整順不順利、站整天心疼她腳痠、20:30 催下班接她；有即時天氣（支援手機定位或設定城市），下雨會主動提醒帶傘
- **支援聊時事、天氣與附近店家**：
  - **天氣**：串接 Open-Meteo 即時氣象，問「今天會下雨嗎」「天氣怎樣」都能回答
  - **今日時事**：精選 Dcard、Threads、Google 新聞、醫美與保養新鮮事，附可點擊卡片
  - **附近店家**：問「附近有什麼好吃的」「想喝飲料」，小狗會推薦並附帶一鍵開啟 Google Maps 查看附近店家的導航卡片（有 Gemini key 還會上網查真實評價）
- **全裝置適配與貼心體驗**：手機直向/橫向、平板直向（居中大視窗）、平板橫向 & 電腦版（雙欄伴侶面板：即時天氣＋下班倒數進度條＋快捷話題），自動適配虛擬鍵盤不遮擋輸入框
- **夜間模式、字級調整與互動小驚喜**：支援奶油白天／晚安深色主題、三段文字大小調整、雙擊訊息按愛心 ❤️、點擊小狗頭像摸頭彩蛋，還有輸入框旁的 `🐶` 快捷暗號貼圖盤（`ㄊㄨㄛ`、`ㄋㄨㄛ` 一鍵傳送）
- **極速反應**：已全面移除前端不必要的等待延遲，若搭配免費的 Gemini API Key，可達到 **1 秒內秒回** 的絲滑聊天體驗！
- **主動找她**：每天第一次打開、或隔了 4 小時以上回來，小狗會先傳訊息
- 聊天紀錄存在她手機裡，不會上傳到任何地方

## 🚀 放上 GitHub（約 5 分鐘）

1. 在 GitHub 建一個新的 **Public** repo（例如 `puppy-chat`）
2. 把這個資料夾裡**所有檔案**上傳（包含 `.github` 資料夾跟 `.nojekyll`）
   - 網頁上傳的話：repo 頁面 → **Add file → Upload files** → 把整個資料夾內容拖進去
   - ⚠️ `.github` 是隱藏資料夾，Windows 要先在檔案總管「檢視 → 顯示隱藏的項目」才看得到
3. **開 GitHub Pages**：repo → **Settings → Pages** → Source 選 **Deploy from a branch** → Branch 選 `main`、資料夾 `/ (root)` → Save
4. **讓自動抓新聞可以存檔**：**Settings → Actions → General** → 最下面 Workflow permissions 選 **Read and write permissions** → Save
5. 到 **Actions** 分頁 → 左邊「更新時事資料」→ **Run workflow** 先手動跑一次
6. 等 1~2 分鐘，網址就是：`https://你的帳號.github.io/puppy-chat/`

把網址傳給她就可以直接用了！🎉（不設定任何 key 也能聊，會用免費 AI）

### 📱 加到手機主畫面
- **iPhone**：用 Safari 打開 → 分享按鈕 → 「加入主畫面」
- **Android**：用 Chrome 打開 → 右上角 ⋮ →「加到主畫面」/「安裝應用程式」

## 🧠 讓小狗更聰明（強烈建議，免費）

免費的 Pollinations AI 堪用，但中文和口氣比較普通，也不能即時搜尋。換成 Gemini 會好很多：

1. 到 <https://aistudio.google.com/apikey> 用 Google 帳號登入 → **Create API key**（免費）
2. 打開聊天室 → 右上角 ⚙️ → 貼上 key → 按「測試」→ 可以用就按「儲存」
3. 按「**複製設定連結**」→ 把這個連結**私訊**傳給她 → 她點開就自動設定好了

> ⚠️ **不要把 key 直接寫進 `js/config.js` 再推上公開的 GitHub**，任何人都看得到，Google 也可能自動停用外洩的 key。用上面的「設定連結」最安全，key 只會存在她的手機裡。

## 🎨 讓他更像你

編輯 [`js/config.js`](js/config.js)：

| 設定 | 說明 |
| --- | --- |
| `styleExamples` | **最重要！** 把你平常真的會傳給她的句子貼進來，越多越像（從 LINE 聊天紀錄複製最快） |
| `memories` | 你們之間的小事：她喜歡吃什麼、討厭什麼、紀念日、最近在煩什麼 |
| `herNames` / `botSelfNames` | 稱呼，第一個最常用 |
| `workplace` | 她上班的醫美診所或商圈（例如「大安區忠孝復興診所周邊」），推薦附近店家用 |
| `city` | 她在哪個城市（看天氣用，支援手機自動定位） |
| `morningWords` | 每天第一句的字（預設「寶貝」「包北」，隨機 3~4 個） |

她自己也可以在 ⚙️ →「小狗要記得的事」新增，例如「咪不吃香菜」。

## 📁 檔案說明

```
index.html                 主頁面
css/style.css              樣式
js/config.js               ⭐ 你要改的設定
js/persona.js              小狗的個性（提示詞、離線備用回覆）
js/ai.js                   串接 AI（Gemini → 自訂 → Pollinations）
js/app.js                  聊天室功能
data/feed.json             時事資料（自動更新，不用動）
scripts/fetch-feed.mjs     抓時事的程式
.github/workflows/         GitHub Actions 每 3 小時自動跑
sw.js / manifest.webmanifest / icons/   讓它可以加到主畫面當 App
```

## ❓ 常見問題

- **小狗說「訊號不太好」**：AI 暫時連不上，改用離線模式。通常是免費 AI 太多人用，等一下就好；設定 Gemini key 會穩定很多。
- **時事一直沒更新**：確認第 4 步有開 Read and write permissions，然後到 Actions 看有沒有紅色錯誤。另外 GitHub 規定 repo 60 天沒動靜會暫停排程，到 Actions 重新啟用就好。
- **想在電腦上先測試**：直接雙擊 `index.html` 就能聊（會用資料夾裡現有的時事資料）。
- **改了程式她那邊沒變**：叫她重新整理（加到主畫面的話，關掉 App 再開兩次）。
