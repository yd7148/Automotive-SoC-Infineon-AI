# 車用 SoC × Infineon Edge AI｜課程教材庫

[![倉庫結構](docs/img/repo-structure.svg)](docs/img/repo-structure.svg)

本倉庫收錄 **2026-11-21 ～ 2026-12-20** 期間「Automotive SoC／Infineon PSoC™ Edge E84 AI Kit」課程的原始講義、筆記、板卡手冊、環境安裝截圖、韌體原始碼與 ModusToolbox™ 安裝程式。主題橫跨 **板卡與環境前置 → ModusToolbox 安裝與 Launcher 故障修復 → DEEPCRAFT／TFLM 邊緣 AI → VS Code＋GPIO 按鈕與 LED 實作 → ADC／DAC／UART 類比輸入與序列通訊 → USB HID 滑鼠／錄音與多核心啟動順序 → WiFi Scan／HTTPS Client・Server 與 BLE Find Me → RAR 專案封存**。

文件體例參考 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0)：根目錄 README 做「索引與導覽」，`docs/` 存放教材地圖、推送紀錄與解析報告，`docs/img/` 存放 SVG 圖表，各堂課資料夾與 `code/` 各自附 README。

| 項目 | 內容 |
| --- | --- |
| 線上倉庫 | [https://github.com/yd7148/Automotive-SoC-Infineon-AI](https://github.com/yd7148/Automotive-SoC-Infineon-AI) |
| 預設分支 | `main`（線性提交） |
| 課程期間 | Class 01：2026-11-21／22；Class 02：2026-11-22／29；Class 03：2026-12-06；Class 04：2026-12-13；Class 05：2026-12-20 |
| 開發板 | Infineon **PSoC™ Edge E84 AI Kit（KIT_PSE84_AI）**、PSE846GPS2DBZC4A |
| 主要工具 | ModusToolbox™ 1.8.0、Eclipse `mtw`、VS Code＋Cortex-Debug＋clangd、KitProg3、DEEPCRAFT™ Studio、TensorFlow Lite for Microcontrollers |
| 上課直播 | [Class 01](https://youtube.com/live/VLFchBEuYNE?feature=share) · [Class 02](https://youtube.com/live/7Y949APfjII?feature=share) · [Class 03](https://youtube.com/live/kXXhhUJFgtk?feature=share) · [Class 04](https://youtube.com/live/kY3t5c0mj9I?feature=share) · [Class 05](https://youtube.com/live/IHSoea5vZGY?feature=share) |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |
| 講義雲端 | [Google Drive：2026-健行-infineon-edgeAI](https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo) · [短網址](http://www.powenko.com/?c=VFDLGi) |
| 文件語言 | 繁體中文 |

> 本頁只做「索引與導覽」。完整技術解析請見 [docs/REPO-ANALYSIS.md](docs/REPO-ANALYSIS.md)；逐檔清單見 [docs/COURSE-MAP.md](docs/COURSE-MAP.md)；版控與推送檢核見 [docs/PUSH-RECORD.md](docs/PUSH-RECORD.md)。

---

## 1. 課程主題地圖

```mermaid
flowchart LR
    subgraph P0["課前準備｜健行 Day1 教材"]
        A0["板卡介紹<br/>KIT_PSE84_AI"]
        A1["Win11 智慧型應用程式<br/>管理關閉"]
        A2["ModusToolbox 1.7.1<br/>安裝與修復"]
    end
    subgraph P1["Class 01｜11-21／22 環境建立"]
        B1["ModusToolbox 1.8.0<br/>Launcher Service 修復"]
        B2["Eclipse mtw 工作區<br/>BSP 與 Code Example"]
        B3["Blinky<br/>Cy_GPIO_Inv / 延遲"]
    end
    subgraph P2["Class 02｜11-22／29 進階實作"]
        C1["Edge AI 觀念<br/>DEEPCRAFT / TFLM"]
        C2["VS Code<br/>Cortex-Debug / clangd"]
        C3["GPIO：LED1~3 / SW1<br/>P7[0]、P16.0、P17.3/4"]
    end
    subgraph P3["Class 03｜12-06 程式封存"]
        D1["累積筆記 @Class03<br/>UART 讀取尚未完成"]
        D2["code/ 原始碼<br/>RAR 專案 + vs_code_02_led"]
        D3["六份 GPIO 練習<br/>由 IDE 到 VS Code"]
        D4["ADC／DAC／UART<br/>SAR、濾波、printf 收發"]
    end
    subgraph P4["Class 04｜12-13 USB HID / WiFi / BLE"]
        E1["累積筆記 @2026-12-13-Class04<br/>Class03 DOCX 的超集"]
        E2["Kit-17 USB HID 滑鼠 1<br/>HID 裝置列舉"]
        E3["Kit-18 USB HID 錄音<br/>官方 audio recorder 範例"]
        E4["Code 執行順序<br/>cm33_s → cm33_ns → cm55"]
        E5["Kit-19/20 WiFi / HTTPS<br/>BLE Find me · server.py"]
    end
    subgraph P5["Class 05｜12-20 延續中"]
        F1["累積筆記 @2026-12-20-Class05<br/>Class04 DOCX 的超集"]
        F2["直播 IHSoea5vZGY<br/>day5"]
    end
    A0 --> A1 --> A2 --> B1 --> B2 --> B3 --> C1 --> C2 --> C3 --> D1 --> D2 --> D3 --> D4 --> E1 --> E2 --> E3 --> E4 --> E5 --> F1 --> F2
```

```mermaid
flowchart TB
    REPO["Automotive-SoC-Infineon-AI"] --> C1["Class01-2026-11-22<br/>環境建置與故障修復"]
    REPO --> C2["Class02-2026-11-29<br/>Edge AI 與 GPIO 進階"]
    REPO --> C3["Class03-2026-12-06<br/>第三堂課與程式封存"]
    REPO --> C4["Class04-2026-12-13<br/>USB HID 與多核心啟動順序"]
    REPO --> C5["Class05-2026-12-20<br/>第五堂課（延續中）"]
    REPO --> CODE["code/<br/>六份 RAR 專案 + 一份完整 MTB 專案"]
    REPO --> DOC["README.md / docs/<br/>索引、地圖、解析與推送紀錄"]

    C1 --> C11["day1.md + day1/<br/>day1.docx、兩份 KIT_PSE84_AI PDF"]
    C1 --> C12["21-Backup<br/>Launcher 設定快照"]
    C1 --> C13["MTB 1.8.0 安裝包"]

    C2 --> C21["day2.md + day2/<br/>day2.docx、三張照片、四份 PDF"]
    C2 --> C22["21-Backup<br/>Launcher 設定快照"]
    C2 --> C23["MTB 1.8.0 安裝包"]

    C3 --> C31["Class03-2026-12-06.docx + day3.md<br/>累積筆記，含 @Class03 段落"]
    C3 --> C32["MTB 1.8.0 安裝包"]
    C3 --> C33["21-Backup<br/>Launcher 設定快照"]

    C4 --> C41["Class04-2026-12-13.docx + day4.md<br/>累積筆記超集，含 @2026-12-13-Class04"]
    C4 --> C42["Kit-17 USB HID 滑鼠 1"]
    C4 --> C43["Kit-18 USB HID 錄音<br/>+ cm33_s→ns→cm55 順序"]
    C4 --> C44["Kit-19/20 WiFi·HTTPS·BLE<br/>+ IMG_9294 板卡實拍"]

    C5 --> C51["Class05-2026-12-20.docx<br/>累積筆記超集，含 @2026-12-20-Class05"]
    C5 --> C52["直播 IHSoea5vZGY day5<br/>主題待課後補入"]

    CODE --> K1["01-helloWorld_IDE.rar"]
    CODE --> K2["02~05-VSCode GPIO 練習.rar"]
    CODE --> K3["06-VSCode 外接按鈕與 LED.rar"]
    CODE --> K4["vs_code_02_led/<br/>BSP + proj_cm33/cm55 + .vscode"]
```

### 課程時間軸（SVG）

[![課程時間軸](docs/img/course-timeline.svg)](docs/img/course-timeline.svg)

> 教材重組路徑（舊 `2026-健行-infineon-edgeAI/` → `Class01/day1/`、`Class02/day2/`）見 [docs/img/reorg-map.svg](docs/img/reorg-map.svg)。

### 上課影片對應（SVG）

[![影片與資料夾對應](docs/img/video-map.svg)](docs/img/video-map.svg)

> 播放清單 `PLQQS_pMMWPng`（留五針建立）2026-12-20 以 RSS 實測有 2 部公開可播存檔（Class03 班1 `L5U1AweIKVA`、Class04 班 `-NZW7gCwP8Y`）；8 支可查證影片（5 支每日直播＋3 支存檔）的完整索引、各集對應資料夾與 YouTube 說明欄回填狀態見 [docs/VIDEO-INDEX.md](docs/VIDEO-INDEX.md) 與 [docs/YT-DESCRIPTIONS.md](docs/YT-DESCRIPTIONS.md)。

---

## 2. 目錄結構

```text
Automotive-SoC-Infineon-AI/
├─ Class01-2026-11-22/
│  ├─ README.md                     # 第一堂導覽
│  ├─ day1.md                       # 筆記 Markdown 版（含 base64 截圖）
│  ├─ day1/                         # day1.docx + KIT_PSE84_AI 兩份 PDF
│  ├─ Class01-2026-11-21-...-Notes.docx
│  ├─ Day1-2026-11-21.docx
│  ├─ Agenda-FFD51C87....jpg
│  ├─ 21-Backup/                    # launcher.conf / oauth-login.settings.json 等
│  └─ ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe
├─ Class02-2026-11-29/
│  ├─ README.md
│  ├─ day2.md                       # 第二堂筆記 Markdown 版
│  ├─ day2/                         # day2.docx、IMG_9140/9145/9146.jpg、四份 PDF
│  ├─ Class02-2026-11-22-...-Notes.docx
│  ├─ 21-Backup/
│  └─ ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe
├─ Class03-2026-12-06/
│  ├─ README.md
│  ├─ day3.md                       # 筆記 Markdown 版（含 base64 截圖）
│  ├─ Class03-2026-12-06.docx       # 累積筆記，含 @Class03-2026-12-06 段落
│  ├─ 21-Backup/
│  └─ ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe
├─ Class04-2026-12-13/
│  ├─ README.md                     # 第四堂導覽（USB HID / WiFi / BLE）
│  ├─ day4.md                       # 筆記 Markdown 版（含 WiFi/HTTPS/BLE，憑證已遮蔽）
│  ├─ day4-attach1-IMG_9294.jpg     # 板卡實拍
│  └─ Class04-2026-12-13.docx       # 累積筆記超集，含 @2026-12-13-Class04 段落
├─ Class05-2026-12-20/
│  ├─ README.md                     # 第五堂導覽（累積筆記延續中）
│  └─ Class05-2026-12-20.docx       # 累積筆記超集，含 @2026-12-20-Class05 段落
├─ code/
│  ├─ README.md                     # 原始碼導覽
│  ├─ 01-helloWorld_IDE/            # PSOC_Edge_Hello_World.rar
│  ├─ 02-VScode-HelloWorld/         # vs-01-helloworld.rar
│  ├─ 03-VSCode-GPIO-輸出LED_Port_16_Pin_0/
│  ├─ 04-VSCode-GPIO-輸出3LED_霹靂燈_P16.6_p17.4_p17.3/
│  ├─ 05_VSCode-GPIO-輸入板子上的按鈕-控制板子上的3LED/
│  ├─ 06-VSCode-GPIO-外邊的按鈕和LED燈/
│  ├─ LED_example.txt
│  └─ vs_code_02_led/               # 完整 ModusToolbox 專案（build/ 已排除）
├─ docs/
│  ├─ COURSE-MAP.md                 # 逐檔清單、技能矩陣、建議閱讀順序
│  ├─ REPO-ANALYSIS.md              # 詳細說明與技術解析（Mermaid / SVG）
│  ├─ PUSH-RECORD.md                # 推送流程、指令與驗證紀錄
│  └─ img/                          # SVG 圖表
├─ image.png
├─ README.md
└─ .gitignore
```

> 原始資料夾另有各堂的 `01-Eclipse-mtw/.metadata/`（Eclipse／EBWebView 快取，含瀏覽器 Cookies 與 Login Data）、`code/vs_code_02_led/build/`（可重建的 `.o/.elf/.hex` 等），依 [版控政策](#8-版控與檔案政策) 排除，未上傳。

---

## 3. 教材索引

| # | 資料夾 | 日期 | 主題 | 代表教材 |
| --- | --- | --- | --- | --- |
| 01 | `Class01-2026-11-22` | 2026-11-21／22 | ModusToolbox 安裝、Launcher Service 修復、Blinky | `day1.md`、`day1/day1.docx`、`Class01-...-Notes.docx` |
| 02 | `Class02-2026-11-29` | 2026-11-22／29 | Edge AI 流程、DEEPCRAFT／TFLM、VS Code、GPIO／SW1 | `day2.md`、`day2/day2.docx`、`Class02-...-Notes.docx` |
| 03 | `Class03-2026-12-06` | 2026-12-06 | 第三堂課：累積筆記延續、UART 待做、專案封存 | `Class03-2026-12-06.docx`、`day3.md` |
| 04 | `Class04-2026-12-13` | 2026-12-13 | 第四堂課：USB HID 滑鼠／錄音、多核心啟動順序、WiFi／HTTPS、BLE Find Me | `Class04-2026-12-13.docx` 的 `@2026-12-13-Class04` 段落、`day4.md` |
| 05 | `Class05-2026-12-20` | 2026-12-20 | 第五堂課：累積筆記延續、DEEPCRAFT Studio（Kit-25） | `Class05-2026-12-20.docx` 的 `@2026-12-20-Class05` 段落 |
| C | `code/` | 2026-11-29 ～ 12-06 | Hello World 與 GPIO 練習原始碼 | 六份 `.rar`、`vs_code_02_led/`、`LED_example.txt` |

> 原「2026-健行-infineon-edgeAI」資料夾已於本次整理中拆解：`day1.docx` 與兩份 KIT_PSE84_AI PDF 移入 `Class01/day1/`；`1.7.1` 安裝檔、Win11 設定截圖與議程圖不再保留。完整新舊對照見 [reorg-map.svg](docs/img/reorg-map.svg)。

---

## 4. 建議學習路徑

```mermaid
flowchart LR
    S["開始"] --> A["讀 Class01/day1<br/>day1.docx + 兩份 PDF"]
    A --> B["依day1.md / 991533 修復紀實<br/>完成 ModusToolbox 1.8.0"]
    B --> C{"Launcher 服務正常？"}
    C -->|"否"| D["清無效登錄鍵<br/>重裝 3.0.8 → 重啟 Setup"]
    C -->|是| E["Eclipse mtw / VS Code<br/>建立 BSP 與 Blinky"]
    D --> E
    E --> F["Class02/day2.md<br/>DEEPCRAFT → TFLM → GPIO"]
    F --> G["code/ 動手<br/>RAR 解包 + vs_code_02_led"]
    G --> H["Class03 筆記<br/>UART 讀取延伸"]
    H --> J["Class04 筆記<br/>USB HID 滑鼠／錄音<br/>cm33_s→ns→cm55"]
    J --> K["Class05 筆記<br/>@2026-12-20-Class05 章首"]
    K --> I["docs/REPO-ANALYSIS.md<br/>回顧技術脈絡"]
```

[![工具鏈流程](docs/img/toolchain-flow.svg)](docs/img/toolchain-flow.svg)

---

## 5. 硬體與工具

### 5.1 KIT_PSE84_AI 板卡（摘自官方 BSP 文件）

| 項目 | 規格 |
| --- | --- |
| MCU | PSoC™ Edge E84（PSE846GPS2DBZC4A），CM33 安全／非安全＋CM55 異質多核心 |
| 記憶體 | 512-Mbit QSPI Flash、128-Mbit Octal RAM |
| 無線 | LBEE5HY2FY Wi-Fi／Bluetooth® 模組 |
| 感測器 | 6 軸 IMU、3 軸磁力計、氣壓計、濕度計、雷達、類比／數位麥克風 |
| 介面 | KitProg3 板載燒錄器、R-Pi 相容 MIPI-DSI、USB Type-C、擴充 IO |
| 使用者介面 | LED1（P10.7）／LED2（P10.5）／LED3（P20.6）、按鈕 SW1（P7[0]，1KΩ 下拉） |
| 外接 GPIO | P16.0、P16.6、P17.3、P17.4（BSP 預設為相機／TCPWM，需改回 GPIO） |
| 電壓 | 1.8 V／3.3 V（MCU 與周邊電源域） |

[![板卡功能區塊](docs/img/board-block.svg)](docs/img/board-block.svg)

[![GPIO 腳位對應](docs/img/gpio-pin-map.svg)](docs/img/gpio-pin-map.svg)

[![ADC／DAC／UART 流程](docs/img/adc-dac-uart-flow.svg)](docs/img/adc-dac-uart-flow.svg)

[![USB HID 與多核心啟動流程](docs/img/class04-usb-hid-flow.svg)](docs/img/class04-usb-hid-flow.svg)

[![WiFi／BLE／HTTPS 流程](docs/img/class04-wifi-ble-flow.svg)](docs/img/class04-wifi-ble-flow.svg)

### 5.2 工具對照

| 工具 | 用途 | 相關檔案 |
| --- | --- | --- |
| ModusToolbox™ 1.8.0 | BSP、程式碼範例、建置工具鏈 | 三份 `ModusToolboxSetupInstaller_1.8.0.1783_...exe` |
| Eclipse `mtw` | 原生 IDE 工作區（`01-Eclipse-mtw/`，快取已排除） | 筆記中的 `BLINKY_LED_DELAY_MSEC` |
| VS Code＋Cortex-Debug＋clangd | 替代編輯器與除錯／靜態分析 | `day2.md`、`.vscode/`、`vs_code_02_led.code-workspace` |
| DEEPCRAFT™ Studio／AI Hub | 邊緣 AI 模型訓練與部署 | 筆記中的 AI Hub 連結 |
| TensorFlow Lite for Microcontrollers | MCU 端推論 | 筆記中的 TFLM 連結 |
| KitProg3 | 板載燒錄與除錯 | `KIT_PSE84_AI user guide.pdf` |
| MobaXterm | 序列埠／終端機 | `day1.md` |
| Autonomous Analog／SAR ADC | 類比輸入、12-bit 轉換、軟體濾波 | `Class03-2026-12-06.docx`、`cy_autanalog*.h` |
| USB CH340 | 外接 UART 序列通訊 | Class03 筆記 Ch16、`day3.md` |
| USB Device / HID | 板子列舉為滑鼠／錄音裝置 | Class04 筆記 Kit-17／18、官方 audio recorder 範例 |
| Wi-Fi / HTTPS（CYW55513） | WiFi scan、HTTPS Client／Server、自簽憑證、Flask `server.py` | `day4.md` Kit-19、`secure_http_*.h`、`generate_ssl_certs.sh` |
| BLE / AIROC Connect | BLE Find Me 裝置搜尋定位 | `day4.md` Kit-20、官方 airoc-connect Android／iOS |
| 7-Zip／WinRAR | 解開 `code/` 內六份 `.rar` 專案 | `code/*/*.rar` |

---

## 6. 原始碼與範例

[![程式專案地圖](docs/img/code-archive-map.svg)](docs/img/code-archive-map.svg)

`code/` 收錄六份以 RAR 封存的課堂專案，以及一份解除封裝的完整 ModusToolbox 專案 `vs_code_02_led/`。後者保留 `bsps/TARGET_APP_KIT_PSE84_AI/`、`proj_cm33_ns/`、`proj_cm33_s/`、`proj_cm55/` 與 `.vscode/` 設定，是理解 BSP 與多核心啟動流程的最佳範本。

| 路徑 | 內容 |
| --- | --- |
| `01-helloWorld_IDE/` | Eclipse `mtw` 版 Hello World（`PSOC_Edge_Hello_World.rar`） |
| `02-VScode-HelloWorld/` | VS Code 版 Hello World |
| `03-...GPIO-輸出LED_Port_16_Pin_0/` | 以 `Cy_GPIO_Inv(GPIO_PRT16, 0U)` 驅動外接 LED |
| `04-...GPIO-輸出3LED_霹靂燈.../` | P16.6／P17.4／P17.3 三色輪流點亮 |
| `05_...GPIO-輸入板子上的按鈕.../` | 讀取 SW1（P7[0]）控制板載三顆 LED |
| `06-...GPIO-外邊的按鈕和LED燈/` | 外部按鈕（P17.4）→ 外部 LED（P17.3） |
| `vs_code_02_led/` | 完整 MTB 工作區：BSP、三個核心專案、除錯設定 |
| `LED_example.txt` | LED 控制程式片段 | 

> 所有 `.rar` 皆為課堂原始封存，刻意不解壓去重；`build/` 與 `.o/.elf/.hex` 等產物已排除，可依 `Makefile` 重建。詳見 [code/README.md](code/README.md)。

---

## 7. 外部資源

| 資源 | 連結 |
| --- | --- |
| Class 01 直播 | https://youtube.com/live/VLFchBEuYNE?feature=share |
| Class 02 直播 | https://youtube.com/live/7Y949APfjII?feature=share |
| Class 03 直播 | https://youtube.com/live/kXXhhUJFgtk?feature=share |
| Class 04 直播 | https://youtube.com/live/kY3t5c0mj9I?feature=share |
| Class 05 直播 | https://youtube.com/live/IHSoea5vZGY?feature=share |
| 講義 Google Drive | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| 講義短網址 | http://www.powenko.com/?c=VFDLGi |
| Jetson nano 講義 | https://drive.google.com/drive/folders/1-4GG-kUfrkhAgmqCxYnku2FehVBoBCUW |
| Infineon 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| HackMD：板卡介紹／MTB 安裝／VS Code／GPIO／按鈕 | [1](https://hackmd.io/@PowenKo/S143m0JJQxx) · [2](https://hackmd.io/@PowenKo/rySlo0ykml) · [3](https://hackmd.io/@PowenKo/B1Ohs0yyXe) · [4](https://hackmd.io/@PowenKo/rkY_izF17g) · [9](https://hackmd.io/@PowenKo/B1vkG5Pxze) |
| HackMD：Kit-13 ADC／14 DAC／16 UART／17 USB HID 滑鼠／18 USB HID 錄音／19 WiFi／20 BLE | [13](https://hackmd.io/@PowenKo/HymrML4bfg) · [14](https://hackmd.io/@PowenKo/SyIJ5Iubzx) · [16](https://hackmd.io/@PowenKo/Sy4-Wb9bMx) · [17](https://hackmd.io/@PowenKo/r1KFPFzgmx) · [18](https://hackmd.io/@PowenKo/H1VDuFzgmg) · [19 scan](https://hackmd.io/@PowenKo/SJ9RVKox7g) · [19 client](https://hackmd.io/@PowenKo/H1eO-coeQg) · [20 BLE](https://hackmd.io/@PowenKo/HyH3Hpsx7l) |
| Infineon 官方錄音範例 | [mtb-example-psoc-edge-usb-device-audio-recorder](https://github.com/Infineon/mtb-example-psoc-edge-usb-device-audio-recorder) |
| KIT_PSE84_AI BSP | https://infineon.github.io/TARGET_KIT_PSE84_AI/html/index.html |
| Infineon 程式範例 | https://github.com/Infineon/Code-Examples-for-ModusToolbox-Software |
| DEEPCRAFT AI Hub | https://www.infineon.com/psocdeveloper/ai-hub |
| TensorFlow Lite Micro | https://www.tensorflow.org/lite/microcontrollers?hl=zh-tw |
| AN235935 | Getting started with PSOC™ Edge on ModusToolbox™ |

### 7.1 播放清單與影片對照

| 堂次 | 影片 | 原始標題 | 對照資料夾 |
| --- | --- | --- | --- |
| Class 01 | [VLFchBEuYNE](https://www.youtube.com/watch?v=VLFchBEuYNE) | `20261122-infineon-day1` | [Class01-2026-11-22/](Class01-2026-11-22/README.md) |
| Class 02 | [7Y949APfjII](https://www.youtube.com/watch?v=7Y949APfjII) | `20261129-infineon-day2` | [Class02-2026-11-29/](Class02-2026-11-29/README.md) |
| Class 03 | [kXXhhUJFgtk](https://www.youtube.com/watch?v=kXXhhUJFgtk) · [L5U1AweIKVA](https://www.youtube.com/watch?v=L5U1AweIKVA) · [zKocrNGLTTI](https://www.youtube.com/watch?v=zKocrNGLTTI) | `day3` / `...班1` / `...班` | [Class03-2026-12-06/](Class03-2026-12-06/README.md) |
| Class 04 | [kY3t5c0mj9I](https://www.youtube.com/watch?v=kY3t5c0mj9I) | `202611213-infineon-day4`（oEmbed 原文） | [Class04-2026-12-13/](Class04-2026-12-13/README.md) |
| Class 04 存檔 | [-NZW7gCwP8Y](https://www.youtube.com/watch?v=-NZW7gCwP8Y) | `Class04-20261213-...班`（留五針，播放清單 RSS 可播） | [Class04-2026-12-13/](Class04-2026-12-13/README.md) |
| Class 05 | [IHSoea5vZGY](https://www.youtube.com/watch?v=IHSoea5vZGY) | `202611220-infineon-day5` | [Class05-2026-12-20/](Class05-2026-12-20/README.md) |
| 程式 | [7Y949APfjII](https://www.youtube.com/watch?v=7Y949APfjII) · [L5U1AweIKVA](https://www.youtube.com/watch?v=L5U1AweIKVA) | GPIO／按鈕講解 | [code/](code/README.md) |

> Google Drive 資料夾需登入／JavaScript 才能列出檔案，本機 `day1/`、`day2/`、`Class03` 內的 DOCX／PDF 為其在課堂當日的快照，做為離線查閱依據。

---

## 8. 版控與檔案政策

```mermaid
flowchart TB
    W["本機工作目錄<br/>D:\Automotive-SoC-Infineon AI"] -->|git add| I["索引 Index"]
    I -->|git commit| L["本機 main"]
    L -->|git push| R["GitHub<br/>yd7148/Automotive-SoC-Infineon-AI"]
    R -->|git fetch| L

    IG[".gitignore"] -.排除.-> X1["**/.metadata/<br/>Eclipse / EBWebView 快取"]
    IG -.-> X2["~$* / ~WRL*.tmp / *.tmp"]
    IG -.-> X3["desktop.ini / Thumbs.db"]
    IG -.-> X4["__pycache__ / *.pyc / .venv"]
    IG -.-> X5["**/build/ / *.o / *.d / *.rsp / *.elf / *.hex / *.map"]
```

- **分支策略**：單一 `main` 分支，線性提交；本次（2026-12-20）為第六次教材推送，新增 Class05、`day4.md` 與 YT 說明欄對照文件。
- **入庫規模**：約 **368 檔／約 312 MiB**（教材含 3 份 40.64 MB 安裝檔、六份 RAR 專案、完整 MTB 專案原始碼、Class04／05 累積筆記、影片索引、USB HID 與 WiFi／BLE 解析；實際值以 [PUSH-RECORD](docs/PUSH-RECORD.md) 驗證節為準）。
- **排除項目**：Eclipse／EBWebView `.metadata/`（含 Cookies／Login Data）、Word 鎖定與暫存檔、`desktop.ini`、Python 快取，以及 `code/vs_code_02_led/build/` 內 1,704 個可重建產物（約 51 MB）。
- **大型檔案**：單檔最大 40.64 MB < GitHub 100 MB 硬上限，未使用 Git LFS。
- **授權**：本機無 Git／gh，使用 MinGit 可攜版＋GitHub Device Flow；詳見 [docs/PUSH-RECORD.md](docs/PUSH-RECORD.md)。
- **免責**：`.exe` 與 `.rar` 為課堂用教材封存，僅供教學參考；安裝前請自行確認來源與授權。

---

## 9. 文件索引

| 文件 | 說明 |
| --- | --- |
| [README.md](README.md) | 本頁：總覽、教材索引、硬體工具、原始碼與版控政策 |
| [docs/COURSE-MAP.md](docs/COURSE-MAP.md) | 逐檔清單、新舊路徑對照、技能矩陣與閱讀順序 |
| [docs/REPO-ANALYSIS.md](docs/REPO-ANALYSIS.md) | 專案說明與技術解析（架構、工具鏈、AI 流程、GPIO、故障案例） |
| [docs/PUSH-RECORD.md](docs/PUSH-RECORD.md) | 推送流程、指令、檢核清單與驗證紀錄 |
| [docs/VIDEO-INDEX.md](docs/VIDEO-INDEX.md) | 播放清單與 8 支影片的資料夾對應、查證方式 |
| [docs/YT-DESCRIPTIONS.md](docs/YT-DESCRIPTIONS.md) | 每集 YouTube 說明欄／留言回填文案與執行狀態 |
| [docs/img/repo-structure.svg](docs/img/repo-structure.svg) | 倉庫結構總覽圖 |
| [docs/img/course-timeline.svg](docs/img/course-timeline.svg) | 三堂課時間軸 |
| [docs/img/reorg-map.svg](docs/img/reorg-map.svg) | 教材重組新舊路徑對照 |
| [docs/img/toolchain-flow.svg](docs/img/toolchain-flow.svg) | 開發工具鏈流程圖 |
| [docs/img/edge-ai-pipeline.svg](docs/img/edge-ai-pipeline.svg) | 邊緣 AI 訓練／部署流程圖 |
| [docs/img/board-block.svg](docs/img/board-block.svg) | KIT_PSE84_AI 功能區塊圖 |
| [docs/img/gpio-pin-map.svg](docs/img/gpio-pin-map.svg) | GPIO 腳位與按鈕／LED 對應圖 |
| [docs/img/code-archive-map.svg](docs/img/code-archive-map.svg) | `code/` 專案封存與原始碼結構圖 |
| [docs/img/video-map.svg](docs/img/video-map.svg) | 播放清單與各堂資料夾對應圖 |
| [docs/img/adc-dac-uart-flow.svg](docs/img/adc-dac-uart-flow.svg) | ADC／DAC／UART 與 Autonomous Analog 流程圖 |
| [docs/img/class04-usb-hid-flow.svg](docs/img/class04-usb-hid-flow.svg) | Class04 USB HID 滑鼠／錄音與多核心啟動順序圖 |
| [docs/img/class04-wifi-ble-flow.svg](docs/img/class04-wifi-ble-flow.svg) | Class04 下午 WiFi／HTTPS／BLE 流程圖 |
| [docs/img/setup-repair-flow.svg](docs/img/setup-repair-flow.svg) | error 991533 修復流程圖 |
| [Class01-2026-11-22/README.md](Class01-2026-11-22/README.md) | Class 01 導覽 |
| [Class02-2026-11-29/README.md](Class02-2026-11-29/README.md) | Class 02 導覽 |
| [Class03-2026-12-06/README.md](Class03-2026-12-06/README.md) | Class 03 導覽 |
| [Class04-2026-12-13/README.md](Class04-2026-12-13/README.md) | Class 04 導覽（USB HID / WiFi / BLE） |
| [Class05-2026-12-20/README.md](Class05-2026-12-20/README.md) | Class 05 導覽（累積筆記延續中） |
| [code/README.md](code/README.md) | 原始碼與 RAR 專案導覽 |

---

*文件最後更新：2026-12-20（新增 Class05 筆記章首、`day4.md`（WiFi 憑證已遮蔽）與 `class04-wifi-ble-flow.svg`、播放清單 RSS 整合與 `docs/YT-DESCRIPTIONS.md`）*
