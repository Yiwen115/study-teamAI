# 共學小隊 v4｜課程平台 + AI 共學夥伴

- 知識庫已內嵌在 `index.html`，不需要 JSON 檔。PDF 為直接下載（html2canvas + jsPDF，由 cdnjs 載入）。
- `index.html`：學生課程平台（依企劃書三單元安排：ADHD 認識、三大 AI 工具、兩輪共學實作與學習單）；學生頁面不顯示企劃書內部分析或組員資訊。
- `chat.html` + `app.js` + `style.css` + `config.js`：AI 共學夥伴（語音輸入／朗讀、班級通行碼、檔案上傳、對話紀錄、專注計時、工具箱、獨立頁面與全螢幕切換）。
- `theme.css`：韓系奶油／鼠尾草綠主題。
- `worker/index.js`：貼到 Cloudflare Worker `study-team-api`（Workers AI binding 名稱 `AI`；`ALLOWED_ORIGINS` 含 https://yiwen115.github.io；通行碼用 `CLASSROOM_CODE`）。新版同時相容舊平台的 `{message}` 格式，並支援協助模式與課程情境。
- 全部前端檔案放在 GitHub Pages 同一層；訪談影片請命名 `interview.mp4` 放根目錄。
- 保留原 `assets/` 資料夾即可，新版不再需要字型檔。

## v4.3 補充
- 平台定位：Google Classroom 為主，平台為輔助。`0 課程導覽` 列出 Classroom 12 個任務順序並對照平台功能。
- 三大工具為預設腳本的「擬 AI」操作台（不需連線），每項有「請 AI 進一步優化」交給 AI 共學夥伴。
- 影片：在 `index.html` 搜尋 `VIDEO_URLS`，填入 YouTube 或 Google Drive 連結；或把 `interview.mp4`、`demo-task.mp4`、`demo-ideas.mp4`、`demo-tone.mp4` 放在根目錄。

## 本次整理（課程流程與操作修正）
- 主導覽精簡為首頁、單元一、單元二、單元三、學習單、AI 共學夥伴，避免把所有次要頁面都擠在最上方。
- 移除偏離課程主軸的共創工作台、JSON 匯入／匯出、提醒、會議語音紀錄與個人偏好儀表板。
- 單元二頁面內保留情境練習與知識檢核入口；三個核心工具仍為任務拆解器、友善蒟蒻翻譯、思緒結構整理器。
- 修正原本學習單 PDF 匯出程式中的 JavaScript 字串斷行語法錯誤；該錯誤會使主程式無法執行，導致導覽與按鈕無法操作。
- 原有 AI 共學夥伴、班級通行碼、語音輸入／朗讀、附件上傳、對話紀錄及專注計時保留。
