# gateway 的快取標頭

- 狀態：已採用
- 日期：2026/12/07

## 背景

2026/12/07 19:29 前端改版上線後，用過舊版的瀏覽器仍顯示舊頁面。靜態檔只有 `Last-Modified`，瀏覽器自行推算快取時間。另外，不存在的 `/assets/` 檔會落到 SPA fallback，回 200 的 HTML，舊的 `index.html` 載入已不存在的 JS 時會變成空白頁。

## 考慮過的選項

- 在各個 `location` 裡分別 `add_header`：nginx 的 location 一旦自己加標頭，就不再繼承外層的 CSP 與 X-Request-ID。
- 用 `map $uri` 算出 `Cache-Control`，在 server 層加一次。採用。

## 決定

- `/assets/`：`public, max-age=31536000, immutable`。檔名帶 Vite 的內容雜湊。
- `/api/`、`/assistant-api/`：不加，沿用後端的標頭。
- 其他路徑（`index.html`、SPA fallback、`public/` 的檔案）：`no-cache`。
- 標頭不加 `always`，404 不會被標成可快取。
- `/assets/` 找不到檔案時回 404。

## 理由與依據

- 本機以線上同版的 nginx 映像逐路徑驗證（[-all #11](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/11)）。
- 2026/12/07 20:55 上線後，本機與外部網址結果相同：頁面路徑 `no-cache`，現行 assets 是 immutable，舊版的 JS 與 CSS 回 404；所有回應（含 404、503）都有 CSP 與 X-Request-ID（部署回報）。

## 後果與風險

- 更新前就開著的舊頁面，之後動態載入舊 chunk 會失敗，重新整理即可。
- 上線前已經快取舊 `index.html` 的瀏覽器，要等它的推算快取過期或手動清除。
- 之後在 gateway 的任何 `location` 內加 `add_header`，都要確認安全標頭沒有因此消失。

## 相關連結

- [-all #11](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/11)、[CourseLangChain-frontend #9](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-frontend/pull/9)
- `gateway/nginx.conf`
