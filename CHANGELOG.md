# CHANGELOG

依正式環境的部署時間排列（台北時間），新的在上面。從 2026/12/06 切換到本 repo 部署開始記。`-all` 是本 repo 的 commit，後端與前端是 submodule 指到的 commit。中斷時間是每秒探測一次的結果。

## 2026/12/07 21:44　-all 21d40be

後端 84abc65、前端 8bc8e1e（未變）。中斷約 12 秒。

- 舊的檢索路徑移除，只剩一種檢索（[CourseLangChain #34](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/34)）。
- 規劃器改用 <規劃器主機> 上的單一 qwen 端點，沒有備援；失敗時回忙碌錯誤（[#36](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/36)）。`nccu-ollama` 服務移除。
- 老師名不再被當成星期，前提說明改成對學生說的話（[#33](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/33)）。
- `.env` 的 `V4_*` 改名為 `PLANNER_*`、`SEARCH_*`；`/api/health` 拿掉 `search_backend`（[-all #12](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/12)）。部署前先改 `.env`。
- 驗證發現：問不存在的老師時，回答正確說明找不到，但仍送出 10 張無關的課程卡片。部署當下尚未修正。

## 2026/12/07 21:02　對外網址啟用正式憑證

沒有換版本。21:01 代理端取得 Let's Encrypt 正式憑證（Caddy log），21:02 部署端填好 `MINI_HEALTH_URL`，從公網檢查的 healthcheck 生效。只重建 tunnel 容器，對外約 1 秒 503。

## 2026/12/07 20:55　-all 0402a86

後端 dbe3562（未變）、前端 8bc8e1e。只重建 web，探測沒有失敗。

- 快取標頭：頁面 `no-cache`、assets 長快取、缺檔回 404（[-all #11](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/11)）。
- 正式版瀏覽器 console 不再印出提問與回答；課號欄說明改為可能含英文字母（[前端 #9](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/9)）。

## 2026/12/07 20:51　反向 tunnel 連上

沒有換版本，只啟動 `nccu-mini-tunnel`。20:44 第一次啟動因代理端帳號設定連不上，修正後連上；當時是測試憑證。

## 2026/12/07 19:38　-all 1b9dfc4

後端、前端未變。沒有重建任何容器，探測沒有失敗。

- 加入選用的 `compose.mini-tunnel.yml`，此時尚未啟用（[-all #10](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/10)）。

## 2026/12/07 19:29　-all ee37d72

後端 dbe3562（未變）、前端 bfca7d2。只重建 web，中斷約 1 秒。

- 首頁改版，`/` 是兩個入口，`/schedule` 是選課助理，`/assistant` 顯示服務尚未上線（[前端 #7](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/7)、[#8](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/8)）。
- gateway 對 `/assistant-api/` 回 503 JSON，CSP 允許政大網域的圖示（[-all #9](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/9)）。
- 驗證發現瀏覽器仍用舊快取、console 印出提問，20:55 那次修正。

## 2026/12/07 18:01　-all d8d2419

後端 dbe3562、前端 71b9e48。中斷約 12 秒。

- P0 後續修正：超出範圍的誤判照常搜尋、通識類別較晚放寬、單字老師名、主題沒對上的提示（[#32](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/32)，[-all #8](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/8)）。
- 本次版本另含兩個 CI 相依套件更新（[-all #2](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/2)、[#3](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/3)），不影響服務。
- 驗證發現周一騰老師這句裡的周一被讀成星期，之後由 #33 處理。

## 2026/12/07 14:32　-all 7a738c9

後端 5469403、前端 71b9e48。中斷約 12 秒。

- 統計課、通識課這類泛稱不再當成指名課程（[#30](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/30)）。
- 接手 #26 的 harness v3：篩選改用代號、課程類別填中文、已修課由程式排除（[#31](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/31)、[#26](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/26)，[-all #7](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/7)）。

## 2026/12/07 12:49　-all 0fb1707

後端 07145d0、前端 71b9e48。中斷約 12 秒。[-all #6](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/6)

- 移除校內網站檢索（[#20](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/20)、[#23](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/23)）。
- `course_info_tool` 取代 `course_detail_tool`（[#24](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/24)）。
- 檢索回傳小卡片與命中依據，記錄分數 log，沒有設低相關門檻（[#25](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/25)）。
- 早上 8 點不再被當成第 8 節（[#27](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/27)）；多班課的核對（[#28](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/28)）；星期與時段綁在同一節課（[#29](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/29)）。
- 驗證發現問早上 8 點的統計課時，回答開頭多一句錯誤的前提更正，說統計課本學期沒有開；14:32 那次修正。

## 2026/12/07 02:24　-all c7198ed

後端 826d538、前端 71b9e48。中斷約 12 秒。[-all #5](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/5)

- 送出前用工具結果核對最終答案（[#21](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/21)）。
- 查無結果時回原因碼、檢查指名的課或老師有沒有開、依序放寬條件（[#22](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/22)）。
- 驗證發現：條件很嚴的一題，回答沒有說明放寬了哪個條件，卡片也和回答對不上。

## 2026/12/07 01:43　-all fe42d7e

後端 5b71e89、前端 71b9e48。中斷約 12 秒。[-all #4](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/4)

- 結構化 log、request id、錯誤編號；GlitchTip 設定上線但 `MONITORING=off`（[#17](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/17)、[前端 #6](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/6)）。
- harness 三層防護強化（[#18](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/18)、[#19](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/19)）。
- 文件更新（[#15](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/15)、[#16](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/16)、[前端 #5](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/5)）。

## 2026/12/06 23:43　切換到一鍵部署，-all eb55165

後端 4272536、前端 1e7da2b。回應 502 約 13 秒，切換後第一題期間另有約 15 秒的探測逾時。資料庫容器沒有重建，資料版本 115-1_20261130-1131。[-all #1](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/1)

切換當時的版本已包含下列內容，其中多數在舊的部署方式下就上線過：

- v5 檢索（[#11](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/11)）、GPU 失敗改用 CPU（[#13](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/13)）、課程卡片 API（[#12](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/12)）、部署用的建置參數（[#14](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/14)）。
- 課表與志願序存在瀏覽器（[前端 #3](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/3)）、建置版本釘選（[前端 #4](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/4)）。
