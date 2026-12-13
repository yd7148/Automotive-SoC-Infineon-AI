# Class 03｜2026-12-06 第三堂課、類比輸入與 UART

本資料夾是**第三堂課快照**。與前兩堂不同，本堂沒有新增 `day3/` 子資料夾，而是把累積筆記單獨成檔：前半沿用 `@2026-11-22-`、`@2026-11-29-Sunday` 的內容（直播、講義、DEEPCRAFT／TFLM、991533 修復、`Cy_GPIO_Inv`、SW1 腳位），末段以 `@Class03-2026-12-06` 標記當日重點——**ADC 類比輸入、DAC、UART 收發**。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/kXXhhUJFgtk?feature=share |
| 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo?usp=sharing |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| MTB 安裝教學 | https://youtu.be/tOk3Q9gtFdk |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |
| ADC／UART 補充 | [HackMD 7pSPFioBS5q1xiBN8X1ccQ](https://hackmd.io/7pSPFioBS5q1xiBN8X1ccQ?both) · [Ch13 ADC](https://hackmd.io/@PowenKo/HymrML4bfg) · [Ch14 DAC](https://hackmd.io/@PowenKo/SyIJ5Iubzx) · [Ch16 UART](https://hackmd.io/@PowenKo/Sy4-Wb9bMx) |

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
| `Class03-2026-12-06.docx` | 累積筆記（7.80 MB）：前段沿用前兩堂；`@Class03-2026-12-06` 起新增 ADC 觀念（Vref／12-bit／取樣率）、軟體濾波、Autonomous Analog SAR ADC 範例、DAC 與 UART 收發程式；仍保留「UART 讀取還沒做」的舊標記，後段已補上程式 |
| `day3.md` | 本 DOCX 的 Markdown 轉換版（2.16 MB，2026-12-13 補入）：含 ADC（Ch13）／DAC（Ch14）／UART（Ch16）／USB HID（Ch17／18）HackMD 連結與完整程式碼，內嵌 base64 截圖；與 `day1.md`／`day2.md` 體例一致 |
| `21-Backup/` | Launcher 設定快照（4 檔），與前兩堂相同 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB，第三堂仍沿用同一份 1.8.0 安裝檔 |
| `~$ass03-2026-12-06.docx` | Word 鎖定檔，依 `.gitignore` 排除，未上傳 |

## 本堂重點

```mermaid
flowchart TB
    A["@2026-11-22 延續<br/>Live / 講義 / HackMD"] --> B["@2026-11-29 延續<br/>DEEPCRAFT / TFLM / GPIO"]
    B --> C["@Class03-2026-12-06<br/>Live kXXhhUJFgtk"]
    C --> D["ADC 觀念<br/>Vref 3.3V · 12-bit 0~4095<br/>Vin / Vref × 4095"]
    C --> E["取樣與濾波<br/>SPS · 簡單平均 · 移動平均"]
    D --> F["Autonomous Analog<br/>Cy_AutAnalog_Init / Enable<br/>SAR_ReadResult → UART printf"]
    E --> F
    C --> G["DAC 輸出<br/>與 UART 收發<br/>setvbuf / getchar / printf"]
    F --> H["code/ 六份 RAR<br/>與 vs_code_02_led"]
    G --> H
```

[![ADC／DAC／UART 流程](../docs/img/adc-dac-uart-flow.svg)](../docs/img/adc-dac-uart-flow.svg)

> 本資料夾的 README 先前誤植為 Class02 內容，已於本次整理更正。Class03 的價值在於「累積筆記的最終快照」：把前兩堂的除錯知識、GPIO 腳位，以及第三堂的類比輸入與通訊範例放在同一份文件裡，適合用 `@` 關鍵字切段閱讀。

延伸閱讀：[README 第 6 節原始碼](../README.md#6-原始碼與範例)、[REPO-ANALYSIS 第 6.3 節 ADC／DAC／UART](../docs/REPO-ANALYSIS.md#63-adcdacuart-延伸)、[GPIO 腳位圖](../docs/img/gpio-pin-map.svg)。
