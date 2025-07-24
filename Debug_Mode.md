# DEBUG_INPUT 模式介紹

啟用 `#define DEBUG_INPUT` 後，韌體會進入自動測試流程。

- 溫度會用模擬方式遞增（不啟動加熱器）
- 馬達會依序執行預設 G-code
- 適合初期功能測試與顯示驗證
