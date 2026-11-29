# 共學小隊 v4｜課程平台 + AI 共學夥伴

- 知識庫已內嵌在 `index.html`，不需要 JSON 檔。PDF 為直接下載（html2canvas + jsPDF，由 cdnjs 載入）。
- `index.html`：學生課程平台（單元一～三、情境、檢核、工作區、課堂任務與使用說明）；學生頁面不顯示企劃書內部分析或組員資訊。
- `chat.html` + `app.js` + `style.css` + `config.js`：AI 共學夥伴（語音輸入／朗讀、班級通行碼、檔案上傳、對話紀錄、專注計時、工具箱、獨立頁面與全螢幕切換）。
- `theme.css`：韓系奶油／鼠尾草綠主題。
- `worker/index.js`：貼到 Cloudflare Worker `study-team-api`（Workers AI binding 名稱 `AI`；`ALLOWED_ORIGINS` 含 https://yiwen115.github.io；通行碼用 `CLASSROOM_CODE`）。新版同時相容舊平台的 `{message}` 格式，並支援協助模式與課程情境。
- 全部前端檔案放在 GitHub Pages 同一層；訪談影片請命名 `interview.mp4` 放根目錄。
- 保留原 `assets/` 資料夾即可，新版不再需要字型檔。

## v4.3 補充
- 平台定位：Google Classroom 為主，平台為輔助。`0 課程導覽` 列出 Classroom 12 個任務順序並對照平台功能。
- 三大工具為預設腳本的「擬 AI」操作台（不需連線），每項有「請 AI 進一步優化」交給 AI 共學夥伴。
- 影片：在 `index.html` 搜尋 `VIDEO_URLS`，填入 YouTube 或 Google Drive 連結；或把 `interview.mp4`、`demo-task.mp4`、`demo-ideas.mp4`、`demo-tone.mp4` 放在根目錄。

## v6 共創平台擴充
- 新增「共創工作台」：隨手筆記、討論摘要（本機關鍵詞分類）、瀏覽器語音紀錄、閱讀模式、任務提醒、個人學習偏好、小步驟完成回饋。
- 新增共創資料 JSON 匯入／匯出，供組員以檔案方式交換資料；不宣稱跨裝置即時同步。即時多人同步需後端資料庫／帳號權限服務，本版依需求不新增外部串接。
- 新增第一單元完整評量（3 題情境判斷＋同理心短答）及第二單元完整評量（3 題功能配對＋3 題情境分析＋想嘗試功能與原因），依企劃書門檻自我檢核、儲存草稿與列印／另存 PDF。
- 第三單元沿用既有兩輪實作表、焦點討論單及個人反思單；不另造與企劃書不符的課程評量。
- 共創工作台資料預設保存在瀏覽器 localStorage；清除瀏覽器資料或換裝置前請先匯出備份。語音辨識、通知依瀏覽器權限與支援度而定。
