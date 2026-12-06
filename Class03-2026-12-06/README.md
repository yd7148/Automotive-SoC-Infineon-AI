# Class 03｜2026-12-06 第三堂課與程式封存

本資料夾是**第三堂課快照**。與前兩堂不同，本堂沒有新增 `day3/` 子資料夾，而是把累積筆記單獨成檔：前半沿用 `@2026-11-22-`、`@2026-11-29-Sunday` 的內容（直播、講義、DEEPCRAFT／TFLM、991533 修復、`Cy_GPIO_Inv`、SW1 腳位），末段以 `@Class03-2026-12-06` 標記當日重點。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/kXXhhUJFgtk?feature=share |
| 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo?usp=sharing |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| MTB 安裝教學 | https://youtu.be/tOk3Q9gtFdk |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |

## 上課影片

| 影片 | 原始標題 | 作者 | 說明 |
| --- | --- | --- | --- |
| [▶ kXXhhUJFgtk](https://www.youtube.com/watch?v=kXXhhUJFgtk) | `202611206-infineon-day3`（標題原文如此） | Powen Ko | 本堂直播，對應累積筆記的 `@Class03-2026-12-06` 段落 |
| [▶ L5U1AweIKVA](https://www.youtube.com/watch?v=L5U1AweIKVA) | `Class03-20261206-車載系統系統晶片Infineon AI 通訊程式班1` | 留五針 | ✅ **播放清單中唯一可播放的影片**，課堂當日存檔 |
| [▶ zKocrNGLTTI](https://www.youtube.com/watch?v=zKocrNGLTTI) | `Class03-20261206-車載系統系統晶片Infineon AI 通訊程式班` | 留五針 | 同日另一段存檔，與 `code/` 的 GPIO 練習互相對照 |

> 播放清單 `PLQQS_pMMWPng` 由留五針建立，共 3 部影片；另有 2 部目前被 YouTube 標記為無法播放而隱藏。完整索引與查證方式見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)。

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `Class03-2026-12-06.docx` | 累積筆記（5.94 MB）：含 `@Class03-2026-12-06` 段落、Immersive Translate、官方 BSP／範例連結、DEEPCRAFT AI Hub 資料量規則、991533 修復紀實、GPIO 片段；末段註記 **「UART 讀取還沒做」** |
| `21-Backup/` | Launcher 設定快照（4 檔），與前兩堂相同 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB，第三堂仍沿用同一份 1.8.0 安裝檔 |
| `~$ass03-2026-12-06.docx` | Word 鎖定檔，依 `.gitignore` 排除，未上傳 |

## 本堂重點

```mermaid
flowchart TB
    A["@2026-11-22 延續<br/>Live / 講義 / HackMD"] --> B["@2026-11-29 延續<br/>DEEPCRAFT / TFLM / GPIO"]
    B --> C["@Class03-2026-12-06<br/>Live kXXhhUJFgtk"]
    C --> D["DEEPCRAFT / 資料量規則<br/>每類 ≥ 200 筆"]
    C --> E["991533 修復紀實延續"]
    C --> F["UART 讀取<br/>◐ 待辦"]
    D --> G["code/ 六份 RAR<br/>與 vs_code_02_led"]
    E --> G
```

> 本資料夾的 README 先前誤植為 Class02 內容，已於本次整理更正。Class03 的價值在於「累積筆記的最終快照」：把前兩堂的除錯知識與第三堂的待辦放在同一份文件裡，適合用 `@` 關鍵字切段閱讀。

延伸閱讀：[README 第 6 節原始碼](../README.md#6-原始碼與範例)、[REPO-ANALYSIS 第 6 節 GPIO](../docs/REPO-ANALYSIS.md#6-gpio-實作解析從-blinky-到按鈕)、[GPIO 腳位圖](../docs/img/gpio-pin-map.svg)。
