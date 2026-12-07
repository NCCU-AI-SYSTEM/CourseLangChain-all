# 公開 repo 用 HOST_DENYLIST 擋基礎設施資訊

- 狀態：已採用
- 日期：2026/12/06

## 背景

本 repo 是公開的。舊的部署設定裡寫死了主機位址、登入帳號與主機金鑰指紋，要放進版本控制前必須先處理。

## 考慮過的選項

- 維持公開，把主機相關的值改成 `.env` 變數，文件刪掉指紋與帳號細節。
- 把 repo 改成私有，需要組織管理員操作。調查報告建議兩者都做，至少做第一項。
- 把要擋的字串寫在 repo 裡當黑名單：不行，清單本身就是要藏的內容。

## 決定

- repo 維持公開。主機位址、帳號、端點只寫在部署主機上不進 git 的檔案。
- `scripts/check-public.sh` 掃 git 追蹤的檔案與全部歷史：公開與私有網段的 IPv4、信箱、私鑰、SSH 公鑰、主機金鑰指紋，加上 `HOST_DENYLIST` 列的字串（不分大小寫的子字串比對）。
- `HOST_DENYLIST` 只放在維護者的 shell 與 GitHub 的 secret（Dependabot 另放一份同名 secret）。命中時只回報有命中，不印出字串。
- CI 的 public-scan 每個 PR 都跑；push 到 main 而讀不到 secret 時直接失敗。另外跑 gitleaks。

## 理由與依據

- 第一輪部署審查把允許的 IP 範圍縮小到迴環、`0.0.0.0` 與文件用範圍，私有網段也算洩漏，因為主機內網與容器子網同樣描述了部署環境。
- 同一輪審查指出 fork 的 PR 拿不到 secret 時掃描只印警告就通過，改成 main 上缺 secret 就失敗。
- 合併前對分支與歷史做 gitleaks 與人工 grep，主機名稱、帳號、指紋、私鑰都是 0 筆（部署審查報告 2026/12/06）。

## 後果與風險

- push 前要自己帶 `HOST_DENYLIST` 跑一次。沒有設定時只做通用檢查，腳本會印出提示。
- 清單靠人維護。主機、帳號或對外名稱改變時要同步更新 secret。
- 子字串比對讓很短的字串（例如埠號）不適合放進清單。
- 這支掃描只在本 repo。其他公開 repo 要放文件時，需要用同一份清單另外檢查。

## 相關連結

- [-all #1](https://github.com/NCCU-AI-SYSTEM/CourseLangChain-all/pull/1)
- `scripts/check-public.sh`、`.github/workflows/ci.yml`
