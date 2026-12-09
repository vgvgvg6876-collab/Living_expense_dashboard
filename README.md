# 家庭飲食規劃與記帳儀表板 (Living Expense Dashboard)

靜態前端託管於 GitHub Pages，所有資料均安全儲存於私人 Google 試算表，並由 Google Apps Script JSON API 進行後端 PIN 碼驗證與讀寫同步。

- 本儲存庫僅包含前端介面程式碼，**不包含任何個人帳務、庫存或隱私資料**。
- 跨網域 API 呼叫採 `credentials: 'omit'`，徹底解決手機瀏覽器多 Google 帳號無法開啟 Apps Script 網頁的問題。
