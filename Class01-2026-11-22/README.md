# Class 01｜2026-11-21／22 環境建置與故障修復

本資料夾是**車用 SoC／Infineon Edge AI 的第一堂課快照**：ModusToolbox™ 1.8.0 安裝、Launcher Service 災難修復、Eclipse `mtw` 工作區與 Blinky 入門。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/VLFchBEuYNE?feature=share |
| 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| 官方 BSP | https://infineon.github.io/TARGET_KIT_PSE84_AI/html/index.html |

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `Class01-2026-11-21-Automotive-SoC-Infineon A-Notes.docx` | 累積筆記：產品頁、DEEPCRAFT／AI Hub、TFLM、資料收集守則、**error 991533 修復紀實**、Blinky macro、官方範例連結 |
| `Day1-2026-11-21.docx` | 當日基礎連結清單 |
| `Agenda-FFD51C87....jpg` | 課程議程圖 |
| `21-Backup/` | Launcher 設定快照：`launcher.conf`、`oauth-login.settings.json`、`update-metadata.json`、`新文字文件.txt` |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | ModusToolbox 1.8.0 安裝檔（40.64 MB，SHA256 前 16 碼 `D9D9E752EC82A563`） |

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

完整的故障時序與狀態圖見 [`docs/REPO-ANALYSIS.md`](../docs/REPO-ANALYSIS.md)；修復流程 SVG 見 [`docs/img/setup-repair-flow.svg`](../docs/img/setup-repair-flow.svg)。

> `01-Eclipse-mtw/` 工作區快取（含瀏覽器 Cookies／Login Data）已依 `.gitignore` 排除，未上傳。
