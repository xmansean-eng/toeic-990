# TOEIC 990 每日一頁

免登入的 TOEIC 每日學習網站：每天 10 個進階單字、6 個片語、一整套新制口說模擬題（Q1–Q11）。

- 網站：GitHub Pages（`index.html`，純靜態，進度存在各自的瀏覽器）
- 每日內容：`data/days/YYYY-MM-DD.json`，清單在 `data/index.json`（`dates` 陣列）
- 去重複用：`data/wordbank.json`（words / phrases / themes / opinionTopics）
- 格式範例：`data/days/2026-12-08.json`

每天台北時間早上由 Claude 排程產生新的一天，並 commit 到 `main`。
