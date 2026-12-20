# QuantLab × FinLens ｜ 台股策略研究室

macOS 財報分析、季節性研究與量化策略回測工具。此倉庫僅用於發布安裝包、版本資訊和使用說明。

## 下載與安裝

[查看公開版本（Releases）](https://github.com/qazwsx351789/quantlab-releases/releases)

[下載 v2.1.7 · Apple Silicon](https://github.com/qazwsx351789/quantlab-releases/releases/download/v2.1.7/QuantLab-Mac-arm64.zip) · 測試版僅有臨時簽章，未經 Apple 公證。請勿使用 Code → Download ZIP，請直接選取 Releases 裡的安裝包。

1. 確認使用 Apple Silicon Mac（M1 或更新晶片），系統為 macOS 14 或更新版本。
2. 在 Releases 的 Assets 選擇 `QuantLab-Mac-arm64.zip`。請先閱讀當版簽章與公證狀態，可使用同版本的 `SHA256SUMS.txt` 核對檔案。
3. 解壓縮並把 `QuantLab.app` 移至「應用程式」。更新前請先匯出需要的研究紀錄、退出舊版。
4. 首次啟動請保持網路連線，或依版本說明匯入 CSV。

歷史模擬結果不代表未來績效。本工具不提供交易下單功能。

## v2.1.6 資料中心
啟動後自動向 FinMind 補抓預設 8 檔日線；執行中依台灣時間 16:00 後檢查日線和基本面，18:00 後查法人。睡眠或關閉時不執行，恢復後檢查。資料中心可查看最新資料日期、查詢狀態及手動更新。網路失敗保留既有快取；請注意當天可能尚未公告。SQLite 位於使用者的 Library/Application Support/QuantLab/market.sqlite。
市值和還原行情需在資料中心輸入有對應權限的 FinMind Token，僅本次使用。個股回測可另載入行情。財報選股優先採用同季負債比及年初起累計營業現金流；年度 EPS 仍為 2022–25 快照或 CSV，單季 EPS 另列。衡析頁維持原快照。非即時報價。

## v2.1.7 批次選股、區間盤查與多空週期
財報選股可多檔匯入、一份多列，並依代號或名稱限定清單。匯入只在本次開啟有效；可補抓缺少的日線。資料不全不視為通過。

台股策略回測 → 自訂盤查：每期至多六個連續月份，可跨年。依日期或星期配對開盤成交，預設留最後兩年驗證。原始價格不含權息，請注意股本異動。

多空週期：以去線性趨勢後的對數價格分析頻譜；另以收盤價反轉幅度確認波段。轉折事後確認，不是預測。
