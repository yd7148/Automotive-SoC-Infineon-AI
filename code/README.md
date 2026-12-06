# code/｜課堂程式與專案封存

本資料夾收錄六份以 RAR 封存的課堂專案，以及一份解除封裝的完整 ModusToolbox™ 工作區 `vs_code_02_led/`。它是 [`day2.md`](../Class02-2026-11-29/day2.md) 中逐段講解程式碼的對應實作，也是從「環境安裝」走向「可重現韌體」的落點。

## 對照影片

| 影片 | 標題 | 對照內容 |
| --- | --- | --- |
| [▶ 7Y949APfjII](https://www.youtube.com/watch?v=7Y949APfjII) | `20261129-infineon-day2` | GPIO／SW1 程式碼講解，對應 `03～06` 號 RAR 與 `day2.md` |
| [▶ L5U1AweIKVA](https://www.youtube.com/watch?v=L5U1AweIKVA) | `Class03-20261206-...班1` | 播放清單中可播放的課堂錄影 |
| [▶ kXXhhUJFgtk](https://www.youtube.com/watch?v=kXXhhUJFgtk) | `202611206-infineon-day3` | 第三堂直播，對應 `Class03` 筆記 |

播放清單：[車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng)。完整影片索引見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)。

[![程式專案地圖](../docs/img/code-archive-map.svg)](../docs/img/code-archive-map.svg)

| 路徑 | 大小 | 說明 |
| --- | ---: | --- |
| `01-helloWorld_IDE/PSOC_Edge_Hello_World.rar` | 21.85 MB | Eclipse `mtw` 版 Hello World，`BLINKY_LED_DELAY_MSEC = 100U` |
| `02-VScode-HelloWorld/vs-01-helloworld.rar` | 12.37 MB | VS Code 版 Hello World，含 Cortex-Debug／clangd 設定 |
| `03-VSCode-GPIO-輸出LED_Port_16_Pin_0/vs-01-helloworld.rar` | 12.40 MB | `Cy_GPIO_Inv(GPIO_PRT16, 0U)` 驅動外接 LED |
| `04-VSCode-GPIO-輸出3LED_霹靂燈_P16.6_p17.4_p17.3/vs-01-helloworld.rar` | 12.40 MB | P16.6／P17.4／P17.3 三顆 LED 輪流點亮 |
| `05_VSCode-GPIO-輸入板子上的按鈕-控制板子上的3LED/vs-01-helloworld.rar` | 12.41 MB | 讀取 SW1（P7[0]），點亮板載 LED1／LED2／LED3 |
| `06-VSCode-GPIO-外邊的按鈕和LED燈/hello.rar` | 12.35 MB | 外部按鈕 P17.4 → 外部 LED P17.3，含 `Pin_FastInit` 與 10000 µs 延遲 |
| `LED_example.txt` | 1.4 KB | LED 控制程式片段 |
| `vs_code_02_led/`（295 檔） | 12.3 MB | 完整 MTB 工作區（原始碼與設定，無 `build/`） |

## vs_code_02_led/ 結構

```mermaid
flowchart LR
    R["vs_code_02_led/"] --> B["bsps/TARGET_APP_KIT_PSE84_AI/<br/>cybsp.* · GeneratedSource · config"]
    R --> N["proj_cm33_ns/ · proj_cm33_s/<br/>FreeRTOS + main.c"]
    R --> M["proj_cm55/<br/>CM55 應用"]
    R --> V[".vscode/ + 工作區檔案<br/>launch / tasks / settings"]
    R --> L["libs/ · configs/ · Makefile<br/>.clangd · .cyignore · openocd.tcl"]
    N --> K["Cy_SysEnableCM55<br/>多核心啟動"]
    M --> K
```

- `proj_cm33_ns/main.c` 透過 `Cy_SysEnableCM55(MXCM55, CM55_APP_BOOT_ADDR, CM55_BOOT_WAIT_TIME_USEC)` 啟用 CM55；memory map 改變時 `CM55_APP_BOOT_ADDR` 需同步更新。
- BSP 的 `config/GeneratedSource/cymem_*.ld/.icf`、`qspi_config.cfg`、`design.modus` 定義時脈、腳位、QSPI 與記憶體區段。
- `.vscode/launch.json`、`tasks.json` 與 `openocd.tcl` 展示 Cortex-Debug 接入方式；`.clangd` 提供靜態分析。
- `docs/html/`、`docs/xml/` 是 BSP 自動產生的 Doxygen 文件，可離線查閱 API。

## 版控說明

- 六份 `.rar` 保留課堂原始封存，**不解壓、不去重**，確保任一堂可獨立取用（與 INDUSTRY-4.0 一致）。
- `vs_code_02_led/build/` 內 1,704 個 `.o/.d/.rsp/.elf/.hex/.map` 約 51 MB 已由根 `.gitignore` 排除；需要韌體時以 `make` 重建。
- 最大單檔 21.85 MB < GitHub 100 MB 上限，未使用 Git LFS。

> RAR 解包需要 7-Zip／WinRAR；解包後請先確認 ModusToolbox 1.8.0 與 BSP 版本一致，再進行建置。
