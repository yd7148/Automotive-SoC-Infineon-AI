# 推送紀錄（PUSH RECORD）

本檔記錄把本機 `D:\Automotive-SoC-Infineon AI` 上傳到 [`yd7148/Automotive-SoC-Infineon-AI`](https://github.com/yd7148/Automotive-SoC-Infineon-AI) 的完整流程、指令與驗證結果。流程參考 `github-skill-sync` skill 的「沒有 Git／gh 也能推」章節。

---

## 1. 環境偵測

| 項目 | 結果 |
| --- | --- |
| 本機目錄 | `D:\Automotive-SoC-Infineon AI` |
| `git` | 未安裝（PowerShell 報「無法辨識 'git'」） |
| `gh` | 未安裝 |
| Windows 憑證管理員 | 無 GitHub 憑證 |
| 目標 repo | 存在、public、預設分支 `main`、初始為空 |

> 詳細中繼資料：repo id `1476382753`，MIT license，建立於 2026-11-29。

---

## 2. 可攜版工具安裝

```powershell
# MinGit
$dst = "$env:LOCALAPPDATA\Temp\opencode\mingit"
$rel = Invoke-RestMethod -Uri "https://api.github.com/repos/git-for-windows/git/releases/latest" -Headers @{ "User-Agent" = "opencode" }
$asset = $rel.assets | Where-Object { $_.name -match 'MinGit-.*-64-bit\.zip$' } | Select-Object -First 1
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile "$env:LOCALAPPDATA\Temp\opencode\MinGit.zip" -UseBasicParsing
Expand-Archive "$env:LOCALAPPDATA\Temp\opencode\MinGit.zip" $dst -Force
$env:PATH = "$dst\cmd;$env:PATH"
git --version    # git version 2.56.1.windows.1

# GitHub CLI
$dst = "$env:LOCALAPPDATA\Temp\opencode\gh"
$rel = Invoke-RestMethod -Uri "https://api.github.com/repos/cli/cli/releases/latest" -Headers @{ "User-Agent" = "opencode" }
$asset = $rel.assets | Where-Object { $_.name -match 'windows_amd64\.zip$' } | Select-Object -First 1
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile "$env:LOCALAPPDATA\Temp\opencode\gh.zip" -UseBasicParsing
Expand-Archive "$env:LOCALAPPDATA\Temp\opencode\gh.zip" $dst -Force
$env:PATH = "$dst\bin;$env:PATH"
gh --version     # gh version 2.106.0 (2026-11-25)
```

---

## 3. 授權（GitHub Device Flow）

```powershell
$env:PATH = "$env:LOCALAPPDATA\Temp\opencode\mingit\cmd;$env:LOCALAPPDATA\Temp\opencode\gh\bin;$env:PATH"
gh auth login --web --hostname github.com --git-protocol https
gh auth setup-git
gh auth status
gh api repos/yd7148/Automotive-SoC-Infineon-AI --jq .full_name
```

> token 存放於 Windows 憑證管理員，不寫入 repo 的 `.git/config` 或 `.git-credentials`。

---

## 4. 上傳步驟

```powershell
Set-Location 'D:\Automotive-SoC-Infineon AI'
git init -b main
git remote add origin https://github.com/yd7148/Automotive-SoC-Infineon-AI.git
git add -A
git status --short
git -c user.name="yd7148" -c user.email="yd7148@users.noreply.github.com" commit -m "Import Automotive SoC / Infineon Edge AI course materials"
git push -u origin main
```

### 4.1 上傳前確認

- `.gitignore` 已排除 `**/.metadata/`、`~$*`、`~WRL*.tmp`、`*.tmp`、`desktop.ini`。
- `git status` 中只剩教材與新建的說明文件，沒有 Eclipse 快取或 Word 暫存檔。
- 單一檔案最大 40.64 MB < GitHub 100 MB 硬上限，無需 Git LFS。

---

## 5. 檢核清單

| 檢查項 | 方法 | 結果 |
| --- | --- | --- |
| 本機 HEAD | `git rev-parse HEAD` | 待填 |
| 遠端 HEAD | `git ls-remote origin main` | 待填 |
| 兩者一致 | 比對上面兩個 hash | 待填 |
| 工作區乾淨 | `git status --short --branch` | 待填 |
| 遠端檔案數 | `git ls-tree -r --name-only origin/main` | 待填 |
| 遠端 README | GitHub Raw / API 抓取 | 待填 |
| SVG 可讀 | GitHub Raw 抓取並檢查 `<svg` 開頭 | 待填 |
| API 回傳 | `gh api repos/yd7148/Automotive-SoC-Infineon-AI` | 待填 |

---

## 6. 驗證紀錄

> 推送完成後填寫：實際 commit hash、遠端 hash、檔案數、大小與截圖／輸出摘要。

---

*最後更新：2026-11-29*
