# 推送紀錄（PUSH RECORD）

本檔記錄把本機 `D:\Automotive-SoC-Infineon AI` 上傳到 [`yd7148/Automotive-SoC-Infineon-AI`](https://github.com/yd7148/Automotive-SoC-Infineon-AI) 的流程、指令與驗證結果。流程參考 `github-skill-sync` skill 的「沒有 Git／gh 也能推」章節；本次為**第二次教材推送**（教材重組）。

---

## 1. 環境偵測

| 項目 | 首次推送（2026-11-29） | 本次（2026-12-06） |
| --- | --- | --- |
| 本機目錄 | `D:\Automotive-SoC-Infineon AI` | 同左 |
| `git` | 不在 PATH | 改用 `C:\Users\User\AppData\Local\Temp\opencode\mingit\cmd\git.exe`（2.56.1.windows.1） |
| `gh` | 不在 PATH | 可攜版 2.106.0（2026-11-25），已登入 `yd7148` |
| 遠端 | 初始為空，建立後推送 | 已存在，HEAD `2aaccdc39126db7ce6f8b3738cf7639e6739e3b6` |
| 分支 | `main` | `main`（線性） |

> repo 中繼資料：id `1476382753`、MIT license、public、建立於 2026-11-29。

---

## 2. 可攜版工具與授權（沿用）

```powershell
$env:PATH = "$env:LOCALAPPDATA\Temp\opencode\mingit\cmd;$env:LOCALAPPDATA\Temp\opencode\gh\bin;$env:PATH"
git --version    # git version 2.56.1.windows.1
gh --version     # gh version 2.106.0 (2026-11-25)
gh auth status   # ✓ Logged in to github.com account yd7148 (keyring)
gh auth setup-git
```

> token 存放於 Windows 憑證管理員，不寫入 repo 的 `.git/config` 或 `.git-credentials`。scopes：`gist`、`read:org`、`repo`。

---

## 3. 本次變更盤點

推送前先以 `git status --short`、`git add -A --dry-run` 逐項確認歸屬，避免把他人或未確認的變更一起推送。

| 變更類型 | 數量 | 說明 |
| --- | ---: | --- |
| 新增／修改 | 323 | `Class01/day1.md` + `day1/`、`Class02/day2.md` + `day2/`、`Class03/`、`code/`、四份 README、三份 `docs/*.md`、九張 SVG、`.gitignore` |
| 刪除 | 7 | 舊 `2026-健行-infineon-edgeAI/` 的 README、議程圖、五張 Win11 截圖 |
| 重命名（Git 自動偵測） | 4 | `day1.docx` 與兩份 PDF、`FFD51C87....jpg` 移入 `Class01/day1/` 與 `Class01/` |
| 排除 | 1,704 + 約 1,218 | `code/vs_code_02_led/build/` 建置產物、各堂 `.metadata/` 工作區快取 |

入庫統計（推送前索引）：

| 群組 | 檔案數 | 大小 |
| --- | ---: | ---: |
| `code/` | 302 → 303 | 94.8 MB |
| `Class02-2026-11-29/` | 16 | 86.1 MB |
| `Class01-2026-11-22/` | 13 | 60.8 MB |
| `Class03-2026-12-06/` | 7 | 46.6 MB |
| `docs/` | 9 → 12 | <0.1 MB |
| 根目錄（`README.md`、`LICENSE`、`.gitignore`、`image.png`） | 4 | 0.5 MB |
| **合計** | **351 → 355** | **288.8 → 約 289 MB** |

單檔最大 40.64 MB < GitHub 100 MB 硬上限，無需 Git LFS。

---

## 4. 上傳步驟

```powershell
Set-Location 'D:\Automotive-SoC-Infineon AI'
$env:PATH = "$env:LOCALAPPDATA\Temp\opencode\mingit\cmd;$env:LOCALAPPDATA\Temp\opencode\gh\bin;$env:PATH"

# 1. 確認遠端沒有新的 commit
git fetch origin
git status --short --branch

# 2. 盤點後分批／一次暫存（本次已逐項確認，統一 add）
git -c core.quotepath=false add -A
git -c core.quotepath=false status --short | Select-Object -First 40

# 3. 提交
git -c user.name="yd7148" -c user.email="yd7148@users.noreply.github.com" `
    commit -m "Reorganize course materials: add Class03 and code projects, refresh Mermaid/SVG docs"

# 4. 推送
git push origin main
```

### 4.1 上傳前確認

- `.gitignore` 新增 `**/build/`、`*.o`、`*.d`、`*.rsp`、`*.elf`、`*.hex`、`*.map`、`*.pyc`，並保留原有 `**/.metadata/`、`~$*`、`desktop.ini` 等規則。
- `git add -A --dry-run` 顯示 323 新增、11 移除（Git 合併後為 7 刪除 + 4 重命名）。
- 追蹤檔案中沒有 Eclipse 快取、Word 暫存檔或 `build/` 產物。
- `docs/img/` 內 SVG 都以 `<svg` 開頭，Mermaid 程式碼區塊成對。

---

## 5. 檢核清單

| 檢查項 | 方法 | 結果 |
| --- | --- | --- |
| 本機 HEAD | `git rev-parse HEAD` | *待填入* |
| 遠端 HEAD | `git ls-remote origin main` | *待填入* |
| 兩者一致 | 比對上面兩個 hash | *待填入* |
| 工作區乾淨 | `git status --short --branch` | *待填入* |
| 遠端檔案數 | `git ls-tree -r --name-only origin/main` | *待填入* |
| 遠端 README | GitHub Raw 抓取 | *待填入* |
| SVG 可讀 | GitHub Raw 抓取新舊 SVG | *待填入* |
| API 回傳 | `https://api.github.com/repos/yd7148/Automotive-SoC-Infineon-AI` | *待填入* |
| Mermaid 區塊 | `grep -c mermaid` 檢查八份文件 | *待填入* |

---

## 6. 驗證紀錄

*待推送後填入：commit hash、推送輸出、Raw 抓取結果、API `pushed_at`、最終檔案數。*

---

## 7. 注意事項

- `git push` 的進度訊息走 stderr，PowerShell 可能顯示為 ErrorRecord；**不要只看退出碼**，必須比對 `git ls-remote origin main` 與 `git rev-parse HEAD`。
- 日後若再新增 Eclipse 工作區，請確認 `.metadata/` 仍被忽略；若新增 ModusToolbox 專案，`build/` 也應維持忽略。
- Google Drive 講義資料夹需登入／JavaScript 才能列檔；本機 `day1/`、`day2/`、`Class03` 內的 DOCX／PDF 為課堂當日快照，做為離線依據。

---

*最後更新：2026-12-06（教材重組推送流程建立，驗證結果待填）*
