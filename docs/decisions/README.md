# 決策紀錄（部署）

一個決定一份，檔名 `YYYY-MM-DD-<slug>.md`。部署上線了什麼見 [CHANGELOG](../../CHANGELOG.md)。

| 日期 | 決定 | 狀態 |
|---|---|---|
| 2026/12/06 | [改成一鍵部署 repo，合併後凍結 deploy.sh](2026-12-06-one-click-deploy-and-freeze.md) | 已採用 |
| 2026/12/06 | [正式服務用獨立的部署帳號](2026-12-06-dedicated-deploy-account.md) | 已採用 |
| 2026/12/06 | [公開 repo 用 HOST_DENYLIST 擋基礎設施資訊](2026-12-06-host-denylist.md) | 已採用 |
| 2026/12/07 | [錯誤彙整用自架 GlitchTip，預設關閉](2026-12-07-glitchtip-monitoring.md) | 已採用 |
| 2026/12/07 | [對外入口：反向代理加反向 SSH 連線](2026-12-07-public-entry-reverse-tunnel.md) | 已採用 |
| 2026/12/07 | [gateway 的快取標頭](2026-12-07-gateway-cache-headers.md) | 已採用 |

其他 repo 的決策：[後端](https://github.com/NCCU-AI-SYSTEM/CourseLangChain/tree/main/docs/decisions)、[前端](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/tree/main/docs/decisions)、[資料預備](https://github.com/NCCU-AI-SYSTEM/CourseDataPrep/tree/main/docs/decisions)。實驗報告在 [scheduling_test](https://github.com/NCCU-AI-SYSTEM/scheduling_test/tree/main/docs/experiments)。

## 工作慣例

- 每個重大決策寫一份 ADR，內容含背景、考慮過的選項、決定、理由與依據（數字附出處）、後果與風險、相關連結。
- 審查摘要貼成該 PR 的留言。
- 每次部署正式環境，更新 [CHANGELOG](../../CHANGELOG.md)。
- 這是公開 repo。主機、位址、帳號、對外網址一律用 <部署主機>、<對外網址> 這類代稱，push 前跑 `scripts/check-public.sh`。
