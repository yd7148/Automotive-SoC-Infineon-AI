# 推送紀錄（PUSH RECORD）

本檔記錄把本機 `D:\Automotive-SoC-Infineon AI` 上傳到 [`yd7148/Automotive-SoC-Infineon-AI`](https://github.com/yd7148/Automotive-SoC-Infineon-AI) 的流程、指令與驗證結果。流程參考 `github-skill-sync` skill 與 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0) 的體例；歷次推送：首次（2026-11-29 導入）→ 第二次（2026-12-06 教材重組）→ 第三次（影片整合）→ 第四次（Class03 ADC／DAC／UART）→ **第五次（2026-12-13 Class04 USB HID，本檔第 3.3／6 節）**。

---

## 1. 環境偵測

| 項目 | 首次推送（2026-11-29） | 本次（2026-12-06） |
| --- | --- | --- |
| 本機目錄 | `D:\Automotive-SoC-Infineon AI` | 同左 |
| `git` | 不在 PATH | 改用 `C:\Users\User\AppData\Local\Temp\opencode\mingit\cmd\git.exe`（2.56.1.windows.1） |
| `gh` | 不在 PATH | 可攜版 2.106.0（2026-11-25），已登入 `yd7148` |
| 遠端 | 初始為空，建立後推送 | 原有 HEAD `2aaccdc39126db7ce6f8b3738cf7639e6739e3b6` |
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
| 重命名（Git 自動偵測） | 4 | `day1.docx`、兩份 PDF、`1.7.1 → Class03 的 1.8.0` 安裝檔 |
| 排除 | 1,704 + 約 1,218 | `code/vs_code_02_led/build/` 建置產物、各堂 `.metadata/` 工作區快取 |

入庫統計：

| 群組 | 檔案數 | 大小 |
| --- | ---: | ---: |
| `code/` | 303 | 94.8 MB |
| `Class02-2026-11-29/` | 16 | 86.1 MB |
| `Class01-2026-11-22/` | 13 | 60.8 MB |
| `Class03-2026-12-06/` | 7 | 46.6 MB |
| `docs/` | 12 | <0.1 MB |
| 根目錄（`README.md`、`LICENSE`、`.gitignore`、`image.png`） | 4 | 0.5 MB |
| **合計（第二次推送後）** | **355** | **約 289 MB** |

### 3.1 第三次推送：影片整合（2026-12-06）

| 變更 | 內容 |
| --- | --- |
| 新增 | `docs/VIDEO-INDEX.md`（影片總表與查證方式）、`docs/img/video-map.svg`（影片對應圖） |
| 修改 | 根 `README.md`、`Class01/02/03/README.md`、`code/README.md`、`docs/COURSE-MAP.md`、`docs/REPO-ANALYSIS.md`：加入播放清單 `PLQQS_pMMWPng` 與 5 支影片連結 |
| 第三次推送後合計 | **357 檔／約 289 MB**，`docs/img/` 共 10 張 SVG，Mermaid 區塊 19 個 |

### 3.2 第四次推送：Class03 筆記更新（2026-12-06）

| 變更 | 內容 |
| --- | --- |
| 修改 | `Class03-2026-12-06.docx` 由 6.66 MB 增至 8.18 MB（7.80 MiB），新增 ADC 觀念、取樣率、軟體濾波、Autonomous Analog SAR ADC、DAC 與 UART 收發範例 |
| 新增 | `docs/img/adc-dac-uart-flow.svg`（第 11 張 SVG） |
| 修改 | 根 `README.md`、`Class03/README.md`、`docs/COURSE-MAP.md`、`docs/REPO-ANALYSIS.md`（新增 6.3 節） |
| 最終合計 | **358 檔／約 290 MB**，`docs/img/` 共 11 張 SVG，Mermaid 區塊 20 個 |

單檔最大 40.64 MB < GitHub 100 MB 硬上限，無需 Git LFS。

### 3.3 第五次推送：Class04 USB HID（2026-12-13）

| 變更 | 內容 |
| --- | --- |
| 新增 | `Class04-2026-12-13/Class04-2026-12-13.docx`（7.92 MB，Class03 DOCX 超集：段落 529 → 546、只有新增）、`Class04-2026-12-13/README.md`、`Class03-2026-12-06/day3.md`（DOCX Markdown 版，2.16 MB）、`docs/img/class04-usb-hid-flow.svg`（第 12 張 SVG） |
| 修改 | 根 `README.md`、`Class03/README.md`、`docs/COURSE-MAP.md`、`docs/REPO-ANALYSIS.md`（新增 6.4 節 USB HID）、`docs/VIDEO-INDEX.md`（新增 Class04 直播 `kY3t5c0mj9I`）、`docs/img/course-timeline.svg`、`repo-structure.svg`、`video-map.svg`（時間軸／結構／影片圖補 Class04） |
| 推送後合計 | **362 檔／315,460,585 bytes（300.8 MiB）**（358＋4 新增），`docs/img/` 共 12 張 SVG，9 份文件 Mermaid 共 22 區塊；單檔最大仍為 40.64 MB 安裝檔 |
| 排除 | `Class04-2026-12-13/~$ass04-2026-12-13.docx`（Word 鎖定檔，編輯中），依既有 `~$*` 規則排除 |

### 3.4 第六次推送：Class05 與 Class04 補齊（2026-12-20）

| 變更 | 內容 |
| --- | --- |
| 新增 | `Class05-2026-12-20/Class05-2026-12-20.docx`（8.07 MB，Class04 DOCX 超集：559 → 568 段）、`Class05-2026-12-20/README.md`、`Class04-2026-12-13/day4.md`（Markdown 版，**WiFi SSID／密碼與 EC 私鑰已遮蔽**）、`Class04-2026-12-13/day4-attach1-IMG_9294.jpg`（板卡實拍）、`docs/img/class04-wifi-ble-flow.svg`（第 13 張）、`docs/YT-DESCRIPTIONS.md`（每集 YT 說明欄／留言文案與狀態） |
| 修改 | `Class04-2026-12-13.docx`（12-13 下午增補版，559 段：Kit-19／20、HTTPS、`server.py`）、Class04／05 兩份 README、根 `README.md`、`docs/COURSE-MAP.md`、`docs/REPO-ANALYSIS.md`（新增 6.5 節）、`docs/VIDEO-INDEX.md`（RSS 複驗：新增 Class04 存檔 `-NZW7gCwP8Y`、Class05 直播 `IHSoea5vZGY`）、`course-timeline.svg`、`repo-structure.svg`、`video-map.svg` |
| 播放清單整合 | `PLQQS_pMMWPng` 12-20 RSS 實測：2 部公開可播（`L5U1AweIKVA`、`-NZW7gCwP8Y`） |
| 排除／遮蔽 | `~$ass05-2026-12-20.docx` Word 鎖定檔排除；`day4.md` 憑證遮蔽（DOCX 本體經掃描不含憑證文字，內嵌截圖仍為原始畫面，見 Class04 README 安全註記） |
| YT 回填 | 文案備於 `docs/YT-DESCRIPTIONS.md`（8 集）；2026-12-20 以留五針帳號實際執行：自有 3 支說明欄已儲存並公開複驗，Powen 4 支留言已送出（公開頁疑待頻道主審核，不重複送出），Class05 直播 upcoming 待結束後補留言；明細見該檔第 3 節 |

---

## 4. 上傳步驟

```powershell
Set-Location 'D:\Automotive-SoC-Infineon AI'
$env:PATH = "$env:LOCALAPPDATA\Temp\opencode\mingit\cmd;$env:LOCALAPPDATA\Temp\opencode\gh\bin;$env:PATH"

# 1. 確認遠端沒有新的 commit
git fetch origin
git status --short --branch

# 2. 盤點後暫存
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
- 9 份文件的 Mermaid 程式碼區塊成對（共 20 個區塊）、11 張 SVG 全部通過 XML 解析、Markdown 內部連結無無效目標。

---

## 5. 檢核清單（完成後檢驗）

| 檢查項 | 方法 | 結果 |
| --- | --- | --- |
| 本機 HEAD（內容提交） | `git rev-parse HEAD` | ✅ `7e3d99f66220e1d090f2234698e6e6e513e20fe3` |
| 遠端 HEAD | `git ls-remote origin main` | ✅ `7e3d99f66220e1d090f2234698e6e6e513e20fe3` |
| 兩者一致 | 比對上面兩個 hash | ✅ 一致 |
| 工作區乾淨 | `git status --short --branch` | ✅ `## main`，無修改 |
| 遠端檔案數 | `git ls-tree -r --name-only origin/main` | ✅ 第二次 **355 檔**；第三次 **357 檔**；第四次 **358 檔**（11 張 SVG、19 份 Markdown） |
| 遠端 README | GitHub Raw 抓取 | ✅ 可讀，繁中、三個 Mermaid 區塊完整 |
| SVG 可讀 | GitHub Raw 抓取 `reorg-map.svg` | ✅ 以 `<svg` 開頭且完整（9 張皆通過本機 XML 解析） |
| API 回傳 | `https://api.github.com/repos/yd7148/Automotive-SoC-Infineon-AI` | ✅ `full_name=yd7148/Automotive-SoC-Infineon-AI`、`default_branch=main`、`pushed_at=2026-12-06T01:48:24Z` |
| Mermaid 區塊 | `grep -c mermaid` 檢查九份文件 | ✅ README 4、REPO-ANALYSIS 10、其餘七份各 1，合計 20 |
| 大型檔案完整性 | `Get-FileHash` 三份 1.8.0 安裝檔 | ✅ SHA256 前 16 碼皆 `D9D9E752EC82A563` |

---

## 6. 驗證紀錄

- **推送輸出**：`2aaccdc..7e3d99f  main -> main`（fast-forward）。
- **歷史**：`2aaccdc` ← `7e3d99f`（線性，第二次教材提交）。遠端 HEAD 與本機 HEAD hash 完全相同，工作區 clean。
- **內容**：355 檔／約 289 MB；包含 3 份 40.64 MB 安裝檔、六份 RAR 專案、`vs_code_02_led` 295 檔原始碼、9 張 SVG 與 8 份導覽／解析文件。
- **排除**：Eclipse／EBWebView `.metadata/`（約 1,218 檔）、`build/`（1,704 檔／約 51 MB）、Word 暫存檔與 `desktop.ini`，均未進版控。
- **抽驗**：遠端 Raw README 與新繪製的 `docs/img/reorg-map.svg` 已實際抓取確認；三份 1.8.0 安裝檔 SHA256 一致，證明重複快照完整。
- **本檔更新**：推送後回填驗證數據，為緊接其後的文字提交；實際部署內容以上面 `7e3d99f` 為準。

### 第三次推送（影片整合）

- **內容提交**：`d68c0bc4f4dd9efa2972a05bcb090b72f972cde4`，推送輸出 `50687e4..d68c0bc  main -> main`（fast-forward）。
- **同步檢驗**：本機／遠端 HEAD 皆為 `d68c0bc`，工作區 clean；`git ls-tree -r --name-only origin/main` 回傳 **357 檔**，其中 `docs/img/*.svg` 10 張、`*.md` 19 份。
- **Raw 抽驗**：`docs/VIDEO-INDEX.md` 與 `Class03-2026-12-06/README.md` 已由 GitHub Raw 實際抓取，確認播放清單、5 支影片 ID 與「2 部無法播放」狀態如實呈現。
- **查證來源**：播放清單以瀏覽器讀取頁面文字（`3 部影片・已隱藏 2 部無法播放的影片`）；影片標題與作者以 YouTube oEmbed 驗證；每日直播 ID 由三份筆記交叉確認。

### 第四次推送（Class03 筆記更新）

- **內容提交**：`c96eb2ed48c71d0ea103b8c8f219525a52a8c76a`，推送輸出 `a3db5b4..c96eb2e  main -> main`（fast-forward）。
- **同步檢驗**：本機／遠端 HEAD 皆為 `c96eb2e`，工作區 clean；`git ls-tree -r --name-only origin/main` 回傳 **358 檔**，其中 `docs/img/*.svg` 11 張、`*.md` 19 份；Class03 DOCX blob 為 `e1d3d211685906b2cc9836781c88ff171d00661c`。
- **Raw 抽驗**：`Class03-2026-12-06/README.md` 與 `docs/img/adc-dac-uart-flow.svg` 已由 GitHub Raw 抓取確認內容完整。
- **內容查證**：以 DOCX XML 解析比對新舊文字，確認新增段落包含 ADC 公式、12-bit 範圍、SPS、16 點平均、`FILTER_SIZE=8` 移動平均、`Cy_AutAnalog_*` 與 `setvbuf/getchar/printf` 的 UART 收發範例。

### 第五次推送（Class04 USB HID）

- **內容提交**：`1e287f772292591fcd8ccd197f4e0973fcc7eb41`，推送輸出 `ea90042..1e287f7  main -> main`（fast-forward）。
- **同步檢驗**：本機／遠端 HEAD 皆為 `1e287f7`，工作區 clean；`git ls-tree -r --name-only origin/main` 回傳 **362 檔**（315,460,585 bytes，300.8 MiB），其中 `docs/img/*.svg` 12 張、Mermaid 區塊 22 個、`.md` 21 份（含專案內嵌 README）；排除檢查（`.metadata`／`build/`／`~$`／`desktop.ini`）為空。
- **Raw 抽驗**：`Class04-2026-12-13/README.md`、`docs/img/class04-usb-hid-flow.svg`、`docs/img/course-timeline.svg`、`README.md`、`docs/VIDEO-INDEX.md` 已由 GitHub Raw 實際抓取（皆 HTTP 200，SVG 以 `<svg` 開頭完整）。
- **內容查證**：Class04 DOCX 以 `word/document.xml` 逐段比對 Class03 DOCX（529 → 546 段，只增不減），新增為 `@2026-12-13-Class04` 段落：直播 `kY3t5c0mj9I`、Kit-17 USB HID 滑鼠、Kit-18 USB HID 錄音、cm33_s → cm33_ns → cm55 順序與官方錄音範例；影片標題以 YouTube oEmbed 實測（`202611213-infineon-day4`，Powen Ko）。
- **本檔更新**：推送後回填驗證數據，為緊接其後的文字提交；實際部署內容以上面 `1e287f7`（＋本紀錄提交）為準。

### 第六次推送（Class05 與 Class04 補齊＋YT 回填）

- **內容提交**：`d92f888e171507f786a9f2160422b7c573f73f0a`，推送輸出 `0971de1..d92f888  main -> main`（fast-forward）。
- **同步檢驗**：本機／遠端 HEAD 皆為 `d92f888`，工作區 clean；`git ls-tree -r --name-only origin/main` 回傳 **368 檔**（327,293,572 bytes，312.1 MiB），其中 `docs/img/*.svg` 13 張、Mermaid 區塊 25 個、`.md` 24 份；單檔最大 42.62 MB；排除檢查（`.metadata`／`build/`／`~$`／`desktop.ini`）為空；入庫前憑證掃描 0 命中。
- **Raw 抽驗**：`Class05-2026-12-20/README.md`、`docs/YT-DESCRIPTIONS.md`、`docs/img/class04-wifi-ble-flow.svg` 已由 GitHub Raw 實際抓取（皆 HTTP 200）。
- **內容查證**：Class05 DOCX 逐段比對（559 → 572 段，只增不減，新增 `@2026-12-20-Class05` 章節：直播 `IHSoea5vZGY` 與 DEEPCRAFT Studio Kit-25；內容提交後 09:32 的更新存檔已併入本紀錄提交）；Class04 DOCX 下午增補版（559 段，含 Kit-19／20、HTTPS、`server.py`）；`day4.md` 遮蔽教室 WiFi 憑證與範例 EC 私鑰後入庫，DOCX 本體經 XML 掃描不含憑證文字。
- **播放清單整合**：`PLQQS_pMMWPng` 12-20 RSS 實測 2 部公開可播（`L5U1AweIKVA`、`-NZW7gCwP8Y`），已同步更新 README、`COURSE-MAP`、`VIDEO-INDEX` 與三張總覽 SVG。
- **YT 說明欄回填（2026-12-20）**：以留五針帳號執行——自有 3 支（`L5U1AweIKVA`、`zKocrNGLTTI`、`-NZW7gCwP8Y`）說明欄已儲存並以公開頁 `shortDescription` 複驗含 GitHub 區塊；Powen Ko 4 支留言已送出（公開頁暫未顯示，疑待頻道主審核，不重複送出）；Class05 `IHSoea5vZGY` 為 upcoming 無留言框，待直播結束補留言。明細見 [YT-DESCRIPTIONS.md](YT-DESCRIPTIONS.md) 第 3 節。
- **本檔更新**：推送後回填驗證數據，為緊接其後的文字提交；實際部署內容以上面 `d92f888`（＋本紀錄提交）為準。

---

## 7. 注意事項

- `git push` 的進度訊息走 stderr，PowerShell 可能顯示為 ErrorRecord；**不要只看退出碼**，必須比對 `git ls-remote origin main` 與 `git rev-parse HEAD`。
- 日後若再新增 Eclipse 工作區，請確認 `.metadata/` 仍被忽略；若新增 ModusToolbox 專案，`build/` 也應維持忽略。
- Google Drive 講義資料夾需登入／JavaScript 才能列檔；本機 `day1/`、`day2/`、`Class03` 內的 DOCX／PDF 為課堂當日快照，做為離線依據。

---

*最後更新：2026-12-20（完成第六次推送與完成後檢驗：368 檔／312.1 MiB、本機／遠端 HEAD 一致、Class05 與 Class04 WiFi／BLE 已入庫、播放清單 RSS 整合、YT 說明欄回填 3 支完成＋4 支留言送出）*
