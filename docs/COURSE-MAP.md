# 教材地圖（COURSE MAP）

本檔是 [README.md](../README.md) 的逐檔索引：列出入庫的約 **368 個檔案**（2026-12-20 第六次推送後）、用途、新舊路徑對照、技能矩陣、影片索引與建議閱讀順序。體例延續 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0) 的「逐堂教材清單」。

[![教材重組對照](img/reorg-map.svg)](img/reorg-map.svg)

---

## 1. 檔案總表

### 1.1 `Class01-2026-11-22/`（13 檔／60.8 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `README.md` | — | 導覽 | 第一堂重點、直播與講義連結 |
| `day1.md` | 0.72 MB | 筆記 Markdown | 由 DOCX 轉出的當日筆記，含 base64 內嵌截圖；MTB 下載、Launcher 異常處理、VS Code／MobaXterm 安裝 |
| `day1/day1.docx` | 1.93 MB | 筆記 | 直播／講義／HackMD 連結與工具清單（由舊健行資料夾移入） |
| `day1/KIT_PSE84_AI quick start guide.pdf` | 4.61 MB | 手冊 | 板卡快速上手、接線與第一次燒錄 |
| `day1/KIT_PSE84_AI user guide.pdf` | 9.08 MB | 手冊 | 完整硬體架構、KitProg3、感測器與介面說明 |
| `Class01-2026-11-21-Automotive-SoC-Infineon A-Notes.docx` | 3.60 MB | 筆記 | 累積授課筆記：DEEPCRAFT、TFLM、**error 991533 修復紀實**、Blinky macro |
| `Day1-2026-11-21.docx` | 0.06 MB | 筆記 | 當日基礎連結清單 |
| `Agenda-FFD51C87....jpg` | 0.16 MB | 圖片 | 課程議程圖 |
| `21-Backup/launcher.conf` | <0.01 MB | 設定備份 | Launcher Service 設定（通訊埠 60000） |
| `21-Backup/oauth-login.settings.json` | <0.01 MB | 設定備份 | Infineon SSO OAuth 端點（**不含 token**） |
| `21-Backup/update-metadata.json` | <0.01 MB | 設定備份 | 更新的中繼資料 |
| `21-Backup/新文字文件.txt` | <0.01 MB | 筆記 | 本機資源路徑備註 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB | 安裝檔 | ModusToolbox 1.8.0 安裝程式 |

### 1.2 `Class02-2026-11-29/`（16 檔／86.1 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `README.md` | — | 導覽 | 第二堂重點、直播與講義連結 |
| `day2.md` | 2.75 MB | 筆記 Markdown | `day2.docx` 的 Markdown 版，含完整 GPIO／按鈕範例程式碼與 base64 截圖 |
| `day2/day2.docx` | 3.98 MB | 筆記 | 第二堂原始筆記 |
| `day2/IMG_9140.jpg`、`IMG_9145.jpg`、`IMG_9146.jpg` | 1.65～2.40 MB | 照片 | 課堂板卡接線／外接按鈕實拍 |
| `day2/KIT_PSE84_AI quick start guide.pdf` | 4.61 MB | 手冊 | 快速上手（單堂獨立取用副本） |
| `day2/KIT_PSE84_AI user guide.pdf` | 9.08 MB | 手冊 | 完整使用者指南（單堂獨立取用副本） |
| `day2/infineon-kit-pse84-ai-qsg-usermanual-en.pdf` | 4.61 MB | 手冊 | 快速上手指南（官方英文檔名副本） |
| `day2/infineon-kit-pse84-ai-user-guide-usermanual-en.pdf` | 9.08 MB | 手冊 | 使用者指南（官方英文檔名副本） |
| `Class02-2026-11-22-Automotive-SoC-Infineon A-Notes.docx` | 5.65 MB | 筆記 | 延續 Class01，新增 `@2026-11-29`：`Cy_GPIO_Inv`、GPIO_PRT16、SW1／LED 腳位 |
| `21-Backup/*`（4 檔） | <0.01 MB | 設定備份 | 同 Class01 的 Launcher 設定快照 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB | 安裝檔 | 與 Class01 位元相同（重複快照，刻意保留） |

> `day2/` 內兩組 PDF 內容兩兩相同，僅檔名不同；與 INDUSTRY-4.0 相同，**刻意不去重**，確保單堂可獨立取用。

### 1.3 `Class03-2026-12-06/`（9 檔／約 48.8 MB，含 `day3.md`）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `README.md` | — | 導覽 | 第三堂導覽（直播 `kXXhhUJFgtk`、與前兩堂的差異） |
| `day3.md` | 2.16 MB | 筆記 Markdown | DOCX 的 Markdown 版（2026-12-13 補入）：ADC Ch13／DAC Ch14／UART Ch16／USB HID Ch17・18 連結、Dual UART 與 CH340 接線程式，含 base64 截圖 |
| `Class03-2026-12-06.docx` | 7.80 MB | 筆記 | 累積筆記：前段沿用 11-22／11-29；`@Class03-2026-12-06` 起新增 ADC 觀念（Vref／12-bit／SPS）、軟體濾波、Autonomous Analog SAR ADC、DAC 與 UART 收發範例 |
| `21-Backup/*`（4 檔） | <0.01 MB | 設定備份 | Launcher 設定快照 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB | 安裝檔 | 第三堂仍沿用同一份 1.8.0 安裝檔 |

> Class03 的 DOCX 是**累積快照**：`@2026-11-22-`、`@2026-11-29-Sunday`、`@Class03-2026-12-06` 三段並存，適合用關鍵字切分閱讀。

### 1.3bis `Class04-2026-12-13/`（4 檔／約 11.1 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `README.md` | — | 導覽 | 第四堂導覽（直播 `kY3t5c0mj9I`＋存檔 `-NZW7gCwP8Y`、USB HID、WiFi／BLE） |
| `day4.md` | 1.20 MB | 筆記 Markdown | DOCX Markdown 版（2026-12-20 補入）：`audio.h` 48 kHz／24-bit／2ch、HTTPS Client／Server 步驟、自簽憑證流程、Flask `server.py`、BLE Find Me；**WiFi 憑證與 EC 私鑰已遮蔽**（見該檔首行備註） |
| `day4-attach1-IMG_9294.jpg` | 1.83 MB | 照片 | KIT_PSE84_AI 板卡實拍（Type-C 供電、LED 亮起） |
| `Class04-2026-12-13.docx` | 8.07 MB | 筆記 | 累積筆記超集：經 DOCX XML 逐段比對（529 → 559 段，含 12-13 下午增補），**只有新增沒有刪除**；`@2026-12-13-Class04` 起新增 Kit-17 USB HID 滑鼠 1（`r1KFPFzgmx`）、Kit-18 錄音（`H1VDuFzgmg`）、cm33_s → cm33_ns → cm55 順序、Kit-19 WiFi scan（`SJ9RVKox7g`）與 HTTP TEST |

> Class04 **沒有**新增安裝檔或 `21-Backup/` 快照——環境沿用 1.8.0，重點是 USB 裝置、WiFi／HTTPS 與 BLE 範例；Word 鎖定檔 `~$ass04-2026-12-13.docx` 若存在依 `.gitignore` 排除。

### 1.3ter `Class05-2026-12-20/`（2 檔／8.1 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `README.md` | — | 導覽 | 第五堂導覽（直播 `IHSoea5vZGY`、累積筆記目前進度；先前誤植的 Class04 副本已更正） |
| `Class05-2026-12-20.docx` | 8.07 MB | 筆記 | 累積筆記超集：逐段比對（559 → 572 段），**只有新增沒有刪除**；`@2026-12-20-Class05` 起記錄本堂直播、講義 Drive 與 DEEPCRAFT Studio Kit-25（HackMD `B1XLy3EZXe`、官方下載連結；課堂進行中，另增 `day5.md` 待課後） |

### 1.4 `code/`（303 檔／94.8 MB）

| 路徑 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `README.md` | — | 導覽 | 原始碼與 RAR 專案索引 |
| `01-helloWorld_IDE/PSOC_Edge_Hello_World.rar` | 21.85 MB | 專案封存 | Eclipse `mtw` 版 Hello World |
| `02-VScode-HelloWorld/vs-01-helloworld.rar` | 12.37 MB | 專案封存 | VS Code 版 Hello World |
| `03-VSCode-GPIO-輸出LED_Port_16_Pin_0/vs-01-helloworld.rar` | 12.40 MB | 專案封存 | 外接 LED（P16.0） |
| `04-VSCode-GPIO-輸出3LED_霹靂燈_P16.6_p17.4_p17.3/vs-01-helloworld.rar` | 12.40 MB | 專案封存 | 三顆外接 LED 輪流點亮 |
| `05_VSCode-GPIO-輸入板子上的按鈕-控制板子上的3LED/vs-01-helloworld.rar` | 12.41 MB | 專案封存 | 讀 SW1 控制板載 LED1~3 |
| `06-VSCode-GPIO-外邊的按鈕和LED燈/hello.rar` | 12.35 MB | 專案封存 | 外部按鈕 P17.4 → 外部 LED P17.3 |
| `LED_example.txt` | <0.01 MB | 程式片段 | LED 控制程式摘錄 |
| `vs_code_02_led/`（295 檔） | 12.3 MB | ModusToolbox 專案 | BSP、三個核心專案、`libs/`、`configs/`、`.vscode/`、Doxygen 文件 |

[![程式專案地圖](img/code-archive-map.svg)](img/code-archive-map.svg)

### 1.5 根目錄與 `docs/`

| 檔案 | 用途 |
| --- | --- |
| `README.md`、`LICENSE`、`.gitignore`、`image.png` | 總覽、授權、排除規則與板卡圖片 |
| `docs/COURSE-MAP.md` | 本頁 |
| `docs/REPO-ANALYSIS.md` | 技術解析 |
| `docs/PUSH-RECORD.md` | 推送與驗證紀錄 |
| `docs/VIDEO-INDEX.md` | 播放清單與 8 支影片的資料夾對應、查證方式 |
| `docs/YT-DESCRIPTIONS.md` | 每集 YouTube 說明欄／留言回填文案與執行狀態 |
| `docs/img/*.svg`（13 張） | 倉庫結構、時間軸、重組對照、工具鏈、AI 流程、板卡、GPIO、ADC／DAC／UART、程式專案、修復流程、影片對應、Class04 USB HID、Class04 WiFi／BLE |

---

## 2. 新舊路徑對照（本次整理）

| 舊路徑（`2026-健行-infineon-edgeAI/`） | 新路徑 | 處置 |
| --- | --- | --- |
| `day1/day1.docx` | `Class01-2026-11-22/day1/day1.docx` | 移動 |
| `day1/KIT_PSE84_AI quick start guide.pdf` | `Class01-2026-11-22/day1/...` | 移動 |
| `day1/KIT_PSE84_AI user guide.pdf` | `Class01-2026-11-22/day1/...` | 移動 |
| `00-軟體/ModusToolboxSetupInstaller_1.7.1.1738_...exe` | — | 移除（40.29 MB，1.8.0 已足以重現環境） |
| `關閉Win11智慧型應用程式管理/0.png` ～ `4.png` | — | 移除（Macro 與 `day1.md` 已保留操作說明） |
| `FFD51C87BB76C6F8D30F6E1D67AAF1431F8D8444.jpg` | `Class01-2026-11-22/Agenda-FFD51C87....jpg` | 由 Class01 同名快照取代 |
| `README.md` | `Class01`、`Class02`、`Class03`、`code/` 各自 README | 拆分為四份導覽 |

> Git 將其中 4 個完全相同的檔案偵測為 rename，其餘 7 個為 delete；這是**教材重新歸檔**，不是內容遺失。

---

## 3. 技能矩陣

| 技能 | Class 01 | Class 02 | Class 03 | Class 04 | Class 05 | `code/` | 對應教材 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| 車用 MCU／Edge AI 概論 | ● | ● | ● | ● | ● | | 五份筆記、product page 連結 |
| 板卡硬體認識 | ● | ● | | ● | | | `day1/` 兩份 PDF、`board-block.svg`、`day4-attach1-IMG_9294.jpg` |
| Win11 環境前置 | ● | | | | | | `day1.md`、健行截圖（已移除，說明保留） |
| ModusToolbox 1.8.0 安裝 | ● | ● | ● | | | | 三份安裝檔（Class04／05 沿用 1.8.0＋tools_3.9） |
| Launcher 故障修復（991533） | ● | | ● | | | | Class01 筆記、`21-Backup/` |
| Eclipse `mtw`／BSP | ● | | | | | ● | `01-helloWorld_IDE.rar`、`vs_code_02_led/` |
| VS Code／Cortex-Debug／clangd | ● | ● | | | | ● | `day2.md`、`.vscode/`、`code-workspace` |
| DEEPCRAFT／AI Hub | ● | ● | ● | ● | ● | | 五份筆記 |
| TensorFlow Lite Micro | ● | ● | | | | | Class01／Class02 筆記 |
| GPIO／按鈕／LED 實作 | ● | ● | | | | ● | `day2.md`、六份 RAR、`vs_code_02_led/` |
| 資料收集規範（每類 ≥200 筆） | ● | | ● | | | | Class01／Class03 筆記 |
| ADC 類比輸入／SAR | | | ● | | | | Class03 筆記、`adc-dac-uart-flow.svg` |
| DAC 類比輸出 | | | ● | | | | Class03 筆記（Ch14） |
| UART 收發／printf | | ● | ● | | | | `day2.md`、Class03 筆記（Ch16）、`day3.md` |
| USB HID 滑鼠／錄音 | | | ● | ● | | | `day3.md` Ch17／18、`day4.md` audio.h、`class04-usb-hid-flow.svg` |
| 多核心啟動順序 cm33_s→ns→cm55 | ● | ● | ● | ● | ● | ● | `vs_code_02_led/` 三核心專案、Class04 筆記明記順序 |
| WiFi Scan／HTTPS Client・Server | | | | ● | | | `day4.md` Kit-19、`secure_http_*.h`、`generate_ssl_certs.sh`、`class04-wifi-ble-flow.svg` |
| BLE Find Me | | | | ● | | | `day4.md` Kit-20、AIROC Connect APP |
| Python Flask server.py | | | | ● | | | `day4.md`（SQLite／CSV 記錄、網頁查看） |

> ● 已實作／已記錄；Class03 早段仍保留「UART 讀取還沒做」的舊標記，但後段已補上完整收發程式，故列為 ●。

---

## 4. 建議閱讀順序

```mermaid
flowchart TB
    A["1. README.md<br/>掌握全貌與版控政策"] --> B["2. Class01/day1.md + day1/<br/>day1.docx 與兩份 PDF"]
    B --> C["3. docs/REPO-ANALYSIS.md 第 3、5 節<br/>991533 修復紀實"]
    C --> D["4. Class02/day2.md<br/>Edge AI + GPIO + 按鈕"]
    D --> E["5. docs/img/gpio-pin-map.svg<br/>腳位對應"]
    E --> F["6. code/README.md + vs_code_02_led/<br/>對照課堂程式"]
    F --> G["7. Class03-2026-12-06.docx + day3.md<br/>@Class03：ADC／DAC／UART"]
    G --> I["8. docs/img/adc-dac-uart-flow.svg<br/>類比輸入與序列輸出"]
    I --> J["9. Class04-2026-12-13.docx<br/>@2026-12-13-Class04：USB HID"]
    J --> K["10. docs/img/class04-usb-hid-flow.svg<br/>USB HID 與啟動順序"]
    K --> L["11. Class04/day4.md<br/>WiFi / HTTPS / BLE（憑證已遮蔽）"]
    L --> M["12. Class05-2026-12-20.docx<br/>@2026-12-20-Class05 章首"]
    M --> N["13. docs/img/class04-wifi-ble-flow.svg<br/>WiFi/BLE 與 HTTPS 流程"]
    N --> H["14. docs/PUSH-RECORD.md<br/>版控與驗證紀錄"]
```

---

## 5. 上課影片索引

播放清單 [`PLQQS_pMMWPng`](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) 與授課筆記中的直播影片，已逐一寫入各堂 README。完整總表見 [VIDEO-INDEX.md](VIDEO-INDEX.md)，對應圖見 [video-map.svg](img/video-map.svg)。

| 堂次 | 影片 ID | 原始標題 | 狀態 |
| --- | --- | --- | --- |
| Class 01 | `VLFchBEuYNE` | `20261122-infineon-day1` | 直播（筆記記錄） |
| Class 02 | `7Y949APfjII` | `20261129-infineon-day2` | 直播（筆記記錄） |
| Class 03 | `kXXhhUJFgtk` | `202611206-infineon-day3` | 直播（筆記記錄） |
| Class 03 | `L5U1AweIKVA` | `Class03-20261206-...班1` | ✅ 播放清單 RSS 可播放 |
| Class 03 | `zKocrNGLTTI` | `Class03-20261206-...班` | 同日存檔 |
| Class 04 | `kY3t5c0mj9I` | `202611213-infineon-day4` | 直播（筆記＋oEmbed 驗證） |
| Class 04 | `-NZW7gCwP8Y` | `Class04-20261213-...班` | ✅ 播放清單 RSS 可播放（留五針存檔） |
| Class 05 | `IHSoea5vZGY` | `202611220-infineon-day5` | 直播（筆記＋oEmbed／watch 頁驗證） |
| `code/` | `7Y949APfjII`、`L5U1AweIKVA` | GPIO／按鈕講解 | 程式對照 |

> 2026-12-20 以播放清單 RSS 實測：公開可播 2 部（Class03 班1、Class04 班）；頁面另有無法播放影片隱藏。本表保留所有可查證 ID，以 oEmbed／watch 頁驗證標題與作者；每集 YT 說明欄／留言回填狀態見 [YT-DESCRIPTIONS.md](YT-DESCRIPTIONS.md)。

---

## 6. 排除清單（不在 repo 內）

| 項目 | 數量 | 大小 | 原因 |
| --- | --- | :---: | --- |
| `**/.metadata/`（Eclipse + EBWebView） | 約 1,218 檔 | 約 217 MB | 瀏覽器 Cookies、Login Data、GPU/Shader 快取；含個資且非教材 |
| `code/vs_code_02_led/build/` | 1,704 檔 | 約 51 MB | `.o/.d/.rsp/.elf/.hex` 等可重建產物 |
| `~$*.docx`、`~WRL*.tmp`、`*.tmp` | 2 檔 | 約 5.2 MB | Word 鎖定／損毀暫存檔 |
| `desktop.ini` | 1 檔 | <1 KB | Windows 資料夾中繼資料檔 |

> 完整排除規則見 [../.gitignore](../.gitignore)，政策說明見 [README 第 8 節](../README.md#8-版控與檔案政策)。

---

*最後更新：2026-12-20（新增 Class05、擴充 Class04 至 4 檔含 `day4.md` 遮蔽版；逐檔清單擴充至約 368 檔）*
