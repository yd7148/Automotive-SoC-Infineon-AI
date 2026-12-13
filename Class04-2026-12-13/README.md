# Class 04｜2026-12-13 USB HID 滑鼠、錄音與多核心啟動順序

本資料夾是**第四堂課快照**。與 Class03 相同，採「累積筆記」模式：`Class04-2026-12-13.docx` 是 Class03 筆記的完整超集（段落 529 → 546 段，經 DOCX XML 逐段比對，**只有新增、沒有刪除**），末段以 `@2026-12-13-Class04` 標記當日重點——**USB HID 滑鼠（Kit-17）、USB HID 錄音（Kit-18），以及 CM33_s → CM33_ns → CM55 的程式執行順序**。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/kY3t5c0mj9I?feature=share |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo?usp=sharing |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |
| Kit-17 USB HID 滑鼠 1 | [HackMD r1KFPFzgmx](https://hackmd.io/@PowenKo/r1KFPFzgmx) |
| Kit-18 USB HID 錄音 | [HackMD H1VDuFzgmg](https://hackmd.io/@PowenKo/H1VDuFzgmg) |
| 官方範例 | [mtb-example-psoc-edge-usb-device-audio-recorder](https://github.com/Infineon/mtb-example-psoc-edge-usb-device-audio-recorder) |
| 延伸 HackMD | [uP-x3m_6TQClg_-TpeXbLg](http://hackmd.io/uP-x3m_6TQClg_-TpeXbLg?both) |

## 上課影片

| 影片 | 原始標題 | 作者 | 說明 |
| --- | --- | --- | --- |
| [▶ kY3t5c0mj9I](https://www.youtube.com/watch?v=kY3t5c0mj9I) | `202611213-infineon-day4`（oEmbed 回傳原文） | Powen Ko（柯博文老師） | 本堂直播，對應累積筆記的 `@2026-12-13-Class04` 段落 |

> 完整索引與查證方式見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)。

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `Class04-2026-12-13.docx` | 累積筆記（7.92 MB，SHA256 前 16 碼 `27980FF2345B2939`）：前段沿用 Class01～03 全部內容；`@2026-12-13-Class04` 起新增直播／講義連結、Kit-17 USB HID 滑鼠、Kit-18 USB HID 錄音、Code 執行順序（cm33_s → cm33_ns → cm55）與官方錄音範例連結 |
| `README.md` | 本頁 |
| `~$ass04-2026-12-13.docx` | Word 鎖定檔（編輯中），依 `.gitignore` 的 `~$*` 排除，未上傳 |

> 本堂**沒有**新增 ModusToolbox 安裝檔快照、也沒有 `21-Backup/`：12-13 的重點是 USB 裝置範例與多核心啟動順序，環境沿用 Class01～03 的 1.8.0；`code/` 內亦未新增封存，官方錄音範例以下方 GitHub 連結為準。

## 本堂重點

```mermaid
flowchart TB
    A["@2026-12-13-Class04<br/>Live kY3t5c0mj9I<br/>講義 Drive / 短網址"] --> B["Kit-17 USB HID 滑鼠 1<br/>HackMD r1KFPFzgmx"]
    A --> C["Kit-18 USB HID 錄音<br/>HackMD H1VDuFzgmg"]
    C --> D["官方範例<br/>mtb-example-psoc-edge-<br/>usb-device-audio-recorder"]
    B --> E["Code 執行順序<br/>筆記明記三段順序"]
    C --> E
    D --> E
    E --> F1["1. CM33 安全專案 cm33_s<br/>安全啟動 · 設定信任域"]
    F1 --> F2["2. CM33 非安全應用 cm33_ns<br/>主控 · 啟用 CM55"]
    F2 --> F3["3. CM55 應用 cm55<br/>AI 推論 / USB 裝置主體"]
    F3 --> G["USB HID 滑鼠 / 錄音裝置<br/>USB 列舉 → Host 辨識"]
```

[![USB HID 與多核心啟動流程](../docs/img/class04-usb-hid-flow.svg)](../docs/img/class04-usb-hid-flow.svg)

### Code 執行順序解析

筆記在 `@2026-12-13-Class04` 段落明確寫出三段執行順序，這是理解 PSoC Edge 異質多核心啟動的關鍵：

| 順序 | 專案 | 角色 | 與既有程式的對應 |
| --- | --- | --- | --- |
| 1 | `cm33_s`（CM33 安全專案） | 安全啟動、信任域與記憶體分區設定 | `vs_code_02_led/proj_cm33_s/`；`__TZ_set_MSP_NS` 切換到非安全堆疊 |
| 2 | `cm33_ns`（CM33 非安全應用程式） | 一般應用主控，呼叫 `Cy_SysEnableCM55(...)` 啟用 CM55 | `vs_code_02_led/proj_cm33_ns/main.c` 的 `CM55_APP_BOOT_ADDR` |
| 3 | `cm55`（CM55 應用程式） | 高效能核心，承載 AI 推論與 USB 裝置主體 | `vs_code_02_led/proj_cm55/` |

> 順序不能倒過來：CM33_s 先完成安全設定，CM33_ns 才能在非安全域執行並啟動 CM55；若 CM55 的記憶體配置變更，`CM55_APP_BOOT_ADDR` 必須同步更新（見 [REPO-ANALYSIS 第 2.1 節](../docs/REPO-ANALYSIS.md#21-硬體重點來自官方-bsp-與-vs_code_02_led)）。

### 為什麼 USB HID 是第四堂的主題

前三堂的路徑是「GPIO（數位）→ ADC／DAC（類比）→ UART（序列）」，第四堂把通訊介面從 UART 推向 **USB 裝置（Device）**：

- **Kit-17 USB HID 滑鼠 1**：板子列舉為人類介面裝置（HID），電腦端直接以滑鼠驅動辨識，不需另裝驅動程式。
- **Kit-18 USB HID 錄音**：以 USB 裝置音訊／HID 路徑錄音，對應 Infineon 官方範例 `mtb-example-psoc-edge-usb-device-audio-recorder`，是 Edge AI「感測（麥克風）→ 模型 → 推論」的前置——先把音訊以標準 USB 裝置形態送出電腦端，再談模型部署。

延伸閱讀：[README 第 5 節硬體與工具](../README.md#5-硬體與工具)、[REPO-ANALYSIS 第 6.4 節 USB HID](../docs/REPO-ANALYSIS.md#64-usb-hid-滑鼠與錄音class04)、[工具鏈流程圖](../docs/img/toolchain-flow.svg)。
