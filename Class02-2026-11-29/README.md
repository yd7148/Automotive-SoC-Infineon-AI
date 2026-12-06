# Class 02｜2026-11-22／29 Edge AI 與 GPIO 進階

本資料夾是**第二堂課快照**：延續 Class01 的累積筆記，新增 `@2026-11-29` 段落，內容轉向 Edge AI 流程、VS Code 除錯與 GPIO／按鈕實作。本次整理新增 `day2/` 子資料夾，收錄原始 Word 筆記、課堂照片與四份 PDF；Markdown 版 `day2.md` 置於本層，便於直接預覽。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/7Y949APfjII?feature=share |
| 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| Jetson nano 講義 | https://drive.google.com/drive/folders/1-4GG-kUfrkhAgmqCxYnku2FehVBoBCUW |
| HackMD：GPIO／按鈕 | [GPIO](https://hackmd.io/@PowenKo/rkY_izF17g) · [按鈕](https://hackmd.io/@PowenKo/B1vkG5Pxze) |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |

## 上課影片

| 影片 | 原始標題 | 日期 | 說明 |
| --- | --- | --- | --- |
| [▶ 7Y949APfjII](https://www.youtube.com/watch?v=7Y949APfjII) | `20261129-infineon-day2`（Powen Ko） | 2026-11-29 | 本堂直播：DEEPCRAFT／TFLM、VS Code 除錯、GPIO 與 SW1；對應 `day2.md`、`day2/day2.docx` 與 `code/` 內 GPIO 範例 |
| [▶ VLFchBEuYNE](https://www.youtube.com/watch?v=VLFchBEuYNE) | `20261122-infineon-day1`（前一堂） | 2026-11-22 | 環境建立與 991533 修復，供銜接參考（見 [Class01](../Class01-2026-11-22/README.md)） |

> 播放清單 `PLQQS_pMMWPng` 共 3 部影片，其中 2 部目前遭 YouTube 標記為無法播放；完整影片索引見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)。

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `day2.md` | 第二堂筆記的 Markdown 版（2.75 MB）：完整列出 `cybsp_init()`、`Cy_GPIO_Inv`、`Cy_GPIO_Write`、`Cy_GPIO_Read`、`SetDrivemode`、`SetHSIOM`、`Pin_FastInit` 等範例與 base64 截圖 |
| `day2/day2.docx` | 原始 Word 筆記（3.98 MB） |
| `day2/IMG_9140.jpg`、`IMG_9145.jpg`、`IMG_9146.jpg` | 課堂板卡接線／外接按鈕實拍 |
| `day2/KIT_PSE84_AI quick start guide.pdf`、`day2/KIT_PSE84_AI user guide.pdf` | 板卡手冊（單堂獨立取用副本） |
| `day2/infineon-kit-pse84-ai-qsg-usermanual-en.pdf`、`...-user-guide-usermanual-en.pdf` | 同內容的官方英文檔名副本，刻意保留不去重 |
| `Class02-2026-11-22-Automotive-SoC-Infineon A-Notes.docx` | 累積筆記（5.65 MB）：TFLM、Arduino 37 合一、`Cy_GPIO_Inv` 範例、`GPIO_PRT16`、SW1／LED 腳位說明 |
| `21-Backup/` | 與 Class01 相同的 Launcher 設定快照（4 檔） |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 與 Class01 位元相同的 1.8.0 安裝檔（刻意保留） |

## 本堂重點

```mermaid
flowchart LR
    A["Edge AI 觀念<br/>AI MCU / 邊緣運算"] --> B["DEEPCRAFT + TFLM"]
    B --> C["VS Code<br/>Cortex-Debug / clangd"]
    C --> D["GPIO 實作<br/>P16.0 / P16.6 / P17.3 / P17.4"]
    D --> E["Cy_GPIO_Inv(CYBSP_USER_LED1_PORT, PIN)<br/>Cy_SysLib_Delay(100U)"]
    D --> F["SW1 = P7[0]，1KΩ 下拉<br/>Cy_GPIO_Read → LED1~3"]
    E --> G["LED 閃爍與按鈕驗證"]
    F --> G
```

> 筆記中的 `aaa`、`OPENCODE DEBUG` 等字樣是授課過程的臨時標記，按原始快照保留，未做清理。完整的除錯推理（P16.0 高阻、P17.4 TCPWM 占用、CM55 覆寫 GPIO）見 [`docs/REPO-ANALYSIS.md` 第 6 節](../docs/REPO-ANALYSIS.md)，腳位圖見 [`docs/img/gpio-pin-map.svg`](../docs/img/gpio-pin-map.svg)。
