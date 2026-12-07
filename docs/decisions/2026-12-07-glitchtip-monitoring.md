# 錯誤彙整用自架 GlitchTip，預設關閉

- 狀態：已採用（設定已上線，正式環境目前沒有開啟監控）
- 日期：2026/12/07

## 背景

正式環境的 log 只在容器的標準輸出，容器重建後就看不到舊紀錄。使用者遇到錯誤時沒有可回報的編號，維護者也無法把同一個請求在 gateway 與後端的紀錄串起來。

## 考慮過的選項

- 錯誤彙整：GlitchTip 7，或自架 Sentry。自架 Sentry 需要二十幾個容器、建議記憶體 16 GB 以上，單人維護不划算。
- 查 log：Loki 加 Grafana、Dozzle，或 app 自己寫 JSONL 檔。前者映像合計超過 1 GB 且要另外設定；Dozzle 看不到重建前的紀錄，還要掛 docker socket。現在的請求量每天幾十到幾百個，選寫檔加 jq。
- log 目錄權限：用 ACL，或讓 app 直接以部署帳號的 uid 執行。部署主機沒有 setfacl，也沒有管理權限。
- 存活監控（GlitchTip 內建或 Uptime Kuma）列為第二階段，目前沒有決定。

## 決定

- `MONITORING=on|off`，預設 off。開啟時起 GlitchTip 7.0.0 與獨立的 PostgreSQL 18.7，映像釘 digest，只綁本機位址，不和課程資料庫共用。
- app 的 JSON log 寫到 `state/logs/app`，每日輪替，保留 14 天。
- nccu-app 以 `HOST_UID:HOST_GID` 執行，uid 為 0 時拒絕；唯一可寫的掛載是 `/logs`，`/tmp` 用 tmpfs。
- 提問、session 不進 log、事件與通知信。log 只記 question_hash 與長度。
- GlitchTip 的 smoke 失敗只發警告，不擋 app 的更新。

## 理由與依據

- 第一版用 ACL，審查指出在部署主機上 `init`、`up`、`update` 全部會停下（HIGH），改成以部署帳號 uid 執行後，同一台主機上 init 與兩次 up 都通過（監控驗證回報 2026/12/07）。
- 隔離測試中送出真的錯誤事件，request id 在 app log、nginx、GlitchTip 三邊一致，12 秒內觸發告警；log、事件、信件裡沒有提問與 session（[-all #4](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/4)，三輪獨立審查）。
- 2026/12/07 01:47 正式環境故意讓 LLM 通道中斷，前端顯示的錯誤編號在 nginx log 與 app log 都查得到（部署回報）。

## 後果與風險

- 2026/12/07 01:43 上線時 `.env` 設 `MONITORING=off`，到 2026/12/07 晚上仍是 off，GlitchTip 沒有啟動。目前出錯要靠 app 的 JSONL log 查。
- 關閉 profile 後舊容器不會自動移除，要另外下 `rm -sf`。
- 監控和服務在同一台主機，整台停擺時不會有通知。

## 相關連結

- [-all #4](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/4)
- [CourseLangChain #17](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/17)、[#19](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/19)、[CourseLangChain-frontend #6](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/6)
- [OPERATIONS](../../OPERATIONS.md)
