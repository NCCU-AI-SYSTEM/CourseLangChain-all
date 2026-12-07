# 對外入口：另一台機器跑 HTTPS 反向代理，部署主機反向連過去

- 狀態：已採用，2026/12/07 晚上上線
- 日期：2026/12/07

## 背景

部署主機上的服務只聽本機位址，看畫面要先建 SSH 轉發。要讓同學使用需要一個公開的 HTTPS 網址，而部署主機不打算開任何對外埠。

## 考慮過的選項

- Cloudflare Tunnel：repo 裡已有 cloudflare profile，但需要一個放在 Cloudflare 的網域。手上的免費動態 DNS 名稱不能放進 Cloudflare，買網域或用臨時網址一直沒有定案。
- 另一台機器（<反向代理主機>）跑 Caddy，部署主機用 `ssh -R` 把代理端的本機埠接回 nccu-web。不需要 VPN。採用。
- 憑證驗證方式：HTTP-01、DNS-01 萬用字元、TLS-ALPN-01。原計畫是 HTTP-01 加 TLS-ALPN-01。DNS-01 要自訂外掛，而且該 DNS 服務一個帳號只有一個 TXT 值。實作時發現線路的對外 80 埠被業者擋掉，只剩 TLS-ALPN-01。

## 決定

- 部署端：選用的 `compose.mini-tunnel.yml`，服務 `nccu-mini-tunnel`。host 網路、不發佈埠、唯讀、`cap_drop: ALL`、`no-new-privileges`，不改 `deploy.sh`。ssh 目標與埠只寫在 `.env`，金鑰與 known_hosts 是不進 git 的本機檔案。
- 代理端：Caddy 聽 8443，路由器把外部 443 轉到 8443，原因是該機器的 443 已經有其他服務使用。憑證只用 TLS-ALPN-01（`disable_http_challenge`、`alt_tlsalpn_port 8443`）；不聽 80，也關掉自動轉址，因為轉址會帶上 `:8443`。
- 服務帳號（<代理帳號>）的 shell 是 `/bin/sh`。macOS 會拒絕 shell 不在 `/etc/shells` 的帳號用 SSH 登入，只做轉發的金鑰登入也一樣。帳號能做的事由金鑰那一行限制：`restrict`、`port-forwarding`、`permitlisten`、`permitopen`、`command="/usr/bin/false"`、`from=`。
- 代理端有速率限制：每個來源 IP 每分鐘，會呼叫 LLM 的路徑 60 次，其他路徑 120 次。access log 去掉整段查詢字串、遮 IP、不記標頭。

## 理由與依據

- 審查找到代理端服務帳號可以自己加金鑰（HIGH），改成家目錄不可寫，安裝時逐層檢查金鑰路徑；另有 4 個 MEDIUM 與數個 LOW，都在上線前處理（反向代理審查與修正對照 2026/12/07）。
- 第一次啟動連不上：伺服器在收到公鑰後直接關閉連線，容器重試 10 次後停下。原因是帳號 shell 設成 `/usr/bin/false`，改成 `/bin/sh` 加強制指令後 20:51 連上。
- 反向測試四項（要 shell、要 PTY、`-L` 轉發、另開一個 `-R`）都在認證成功後被拒（tunnel 啟動回報）。
- 經外部網址問一題，事件分開到達：meta 0.28 秒、courses 7.31 秒、結束 14.01 秒，沒有被代理累積。第 61 次請求回 429。
- 21:01 代理端 Caddy log 記錄取得 Let's Encrypt 正式憑證，21:02 部署端填好公網 healthcheck 的網址。之後以 <對外網址> 做過前端端到端測試（21:44 部署回報）。

## 後果與風險

- 對外可用性多了一台要維護的機器與一條 SSH 連線。自訂 build 的 Caddy 不會跟著套件管理器更新。
- `./deploy.sh smoke` 只打本機埠，tunnel 斷掉不會讓更新失敗。`MINI_HEALTH_URL` 設了之後，容器的 healthcheck 才會從公網檢查。
- `rollback` 回到啟用之前的快照時，tunnel 容器會被當成孤兒刪掉，對外入口跟著關閉。第一次啟用要先完成一般的 update 再改 `.env`。
- 同一個代理埠只能有一條 tunnel，第二套部署要清空相關設定。
- 部署主機的對外位址如果改變，金鑰的 `from=` 要跟著改。
- 經過 tunnel 後 nccu-web 看到的來源都是本機位址，來源資訊只在代理端的遮罩 log。

## 相關連結

- [-all #10](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/10)
- `mini-tunnel/README.md`、[OPERATIONS](../../OPERATIONS.md)
- [前端子網域路由](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/blob/main/docs/decisions/2026-12-07-subdomain-routing.md)
