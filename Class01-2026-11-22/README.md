# Class 01｜2026-11-21／22 環境建置與故障修復

本資料夾是**車用 SoC／Infineon Edge AI 的第一堂課快照**：ModusToolbox™ 1.8.0 安裝、Launcher Service 災難修復、Eclipse `mtw` 工作區與 Blinky 入門。本次整理已把原「健行 Day1」的 `day1.docx` 與兩份 KIT_PSE84_AI PDF 就地移入 `day1/`，使本堂成為可獨立取用的完整單元。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/VLFchBEuYNE?feature=share |
| 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| 官方 BSP | https://infineon.github.io/TARGET_KIT_PSE84_AI/html/index.html |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |

## 上課影片

| 影片 | 原始標題 | 日期 | 說明 |
| --- | --- | --- | --- |
| [▶ VLFchBEuYNE](https://www.youtube.com/watch?v=VLFchBEuYNE) | `20261122-infineon-day1`（Powen Ko） | 2026-11-22 | 本堂直播：模組介紹、MTB 安裝、Launcher 修復與 Blinky；對應 `day1.md`、`day1/day1.docx` 與兩份 KIT_PSE84_AI PDF |

> 播放清單 `PLQQS_pMMWPng` 共 3 部影片，其中 2 部目前遭 YouTube 標記為無法播放；完整影片索引見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)。

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `day1.md` | 當日筆記的 Markdown 版（0.72 MB）：直播、問卷、講義、HackMD、MTB 下載位置、Launcher 資源路徑、MobaXterm／VS Code 安裝截圖（base64 內嵌） |
| `day1/day1.docx` | 原始 Word 筆記（1.93 MB），由舊健行資料夾移入 |
| `day1/KIT_PSE84_AI quick start guide.pdf` | 4.61 MB，板卡快速上手 |
| `day1/KIT_PSE84_AI user guide.pdf` | 9.08 MB，硬體架構、KitProg3、感測器與介面 |
| `Class01-2026-11-21-Automotive-SoC-Infineon A-Notes.docx` | 累積筆記：產品頁、DEEPCRAFT／AI Hub、TFLM、資料收集守則、**error 991533 修復紀實**、Blinky macro、官方範例連結 |
| `Day1-2026-11-21.docx` | 當日基礎連結清單 |
| `Agenda-FFD51C87....jpg` | 課程議程圖（取代舊資料夾中的同名照片） |
| `21-Backup/` | Launcher 設定快照：`launcher.conf`、`oauth-login.settings.json`、`update-metadata.json`、`新文字文件.txt` |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB，SHA256 前 16 碼 `D9D9E752EC82A563` |

## 本堂重點

```mermaid
flowchart TB
    A["安裝 MTB 1.8.0"] --> B{"Launcher 服務是否正常？"}
    B -->|"error 991533"| C["備份登錄鍵 → 清無效鍵<br/>→ 重跑 3.0.8 installer → 重啟 Setup"]
    B -->|是| D["啟動 Eclipse mtw"]
    C --> D
    D --> E["BSP / Code Example<br/>BLINKY_LED_DELAY_MSEC = 100U"]
    E --> F["DEEPCRAFT + TFLM<br/>每分類至少 200 筆資料"]
```

完整的故障時序與狀態圖見 [`docs/REPO-ANALYSIS.md`](../docs/REPO-ANALYSIS.md)；修復流程 SVG 見 [`docs/img/setup-repair-flow.svg`](../docs/img/setup-repair-flow.svg)；新舊路徑對照見 [`docs/img/reorg-map.svg`](../docs/img/reorg-map.svg)。

> `01-Eclipse-mtw/` 工作區快取（含瀏覽器 Cookies／Login Data）已依 `.gitignore` 排除，未上傳。原健行資料夾的 MTB 1.7.1 安裝檔與 Win11 設定截圖亦已移除，操作說明保留於 `day1.md`。
