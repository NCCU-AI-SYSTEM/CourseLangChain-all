# 改成一鍵部署 repo，合併後凍結 deploy.sh

- 狀態：已採用
- 日期：2026/12/06

## 背景

正式環境的 compose、nginx 設定與 Dockerfile 原本放在部署主機的一個資料夾裡，沒有版本控制。CourseLangChain-all 的 main 停在 2026/04 的舊內容，不能照著部署。前後端要更新時，沒有固定的步驟，也沒有回滾方式。

## 考慮過的選項

- repo 只收設定檔，部署指令手動下。
- 完整版：一支 `deploy.sh` 包辦 init、up、update、rollback、check、prune，前後端用 submodule 釘版本，模型與資料用 lock 檔記錄。使用者在知道維護成本後選這個。
- 自動更新的做法：定為 Dependabot 開 submodule 更新的 PR、CI 通過、人工合併後手動執行 `./deploy.sh update`。不用 GitHub Action 自己開 PR，理由是內建 token 開的 PR 不會觸發 CI。
- 資料成品是否放公開下載點：不放。完整版成品走私下管道，公開版成品另外決定。

## 決定

- 採完整版。clone 加 `--recurse-submodules` 後執行 `./deploy.sh init`、`./deploy.sh up`。
- `models.lock` 記模型版本，`data.lock` 記資料成品名稱與 sha256。
- 三道防線：同名 compose 專案的容器來自別的目錄時拒絕執行（要加 `--takeover`）；postgres 的 config hash 改變就停下（要加 `--recreate-db`）；任何一步失敗就停止。
- `update` 的 smoke 失敗時自動回滾 commit、`.env` 與映像。
- 分支合併後 `deploy.sh` 凍結，只修實際遇到的錯誤，不加功能。
- 後端或前端的 PR 只要新增環境變數或服務，就要配一個本 repo 的 PR 更新 compose 與 `.env.example`。

## 理由與依據

- 合併前做了四輪獨立審查，另在部署主機以隔離的測試專案實跑四次（CPU、stub LLM），驗證接手、自動回滾、手動回滾、資料庫不被重建（[-all #1](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/1)）。
- 第一輪審查找到 1 個 CRITICAL（submodule 指到未推送的 commit）與 4 個 HIGH，其中兩個和資料庫保護、checkout 失敗被忽略有關；後續各輪又找到接手後標籤、smoke 預設值等 HIGH，合併前修完（部署審查報告 2026/12/06）。
- shell 測試在合併時是 helpers 39 項、guards 95 項；到 #12 是 46 項與 137 項。
- 2026/12/06 23:43 到 23:52 切換正式環境，回應 502 約 13 秒，資料庫容器沒有重建（切換回報）。

## 後果與風險

- 之後的更新都是 `./deploy.sh update <commit>`。實測中斷時間：換 app 映像約 12 秒，只換 web 映像約 1 秒或測不到（見 [CHANGELOG](../../CHANGELOG.md)）。
- 凍結的取捨實際發生過兩次。[#9](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/9) 原本要加的 smoke 檢查在審查後拿掉，避免選用服務故障時讓整次更新回滾。[#12](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/12) 因為後端拿掉舊設定名稱，必須改 `scripts/`。
- `update` 會用新版的檢查跑 `.env`。移除或改名設定時，要先改 `.env`，而且不能在舊版 checkout 上再跑 `init`，舊版會把舊鍵補回去（2026/12/07 21:44 部署回報）。
- 只改非 `.py` 檔也可能讓後端映像的 Python 環境層重做，每次約多 9 GB。後端 Dockerfile 的順序尚未調整。

## 相關連結

- [-all #1](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/1)、[CourseLangChain #14](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/pull/14)
- [README](../../README.md)、[OPERATIONS](../../OPERATIONS.md)
