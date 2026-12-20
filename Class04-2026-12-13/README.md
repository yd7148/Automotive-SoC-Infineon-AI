# Class 04｜2026-12-13 USB HID 滑鼠、錄音、WiFi 與 BLE

本資料夾是**第四堂課快照**。與 Class03 相同，採「累積筆記」模式：`Class04-2026-12-13.docx` 是 Class03 筆記的完整超集（段落 529 → 559 段，經 DOCX XML 逐段比對，**只有新增、沒有刪除**），末段以 `@2026-12-13-Class04` 標記當日重點。前半是 **USB HID 滑鼠（Kit-17）、USB HID 錄音（Kit-18）與多核心啟動順序**；下午（12-13 15:58 存檔版）再延伸 **Kit-19 WiFi scan／HTTPS Client、Kit-20 BLE Find me、HTTPS Server 自簽憑證與 Python Flask `server.py`**。`day4.md` 為本 DOCX 的 Markdown 版（2026-12-20 補入，含 `audio.h` 48 kHz／24-bit 錄音設定、HTTPS 憑證產生流程與 BLE Find Me 步驟）。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/kY3t5c0mj9I?feature=share |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo?usp=sharing |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |
| Kit-17 USB HID 滑鼠 1 | [HackMD r1KFPFzgmx](https://hackmd.io/@PowenKo/r1KFPFzgmx) |
| Kit-18 USB HID 錄音 | [HackMD H1VDuFzgmg](https://hackmd.io/@PowenKo/H1VDuFzgmg) · `audio.h`：2 聲道／24-bit PCM／48 kHz |
| Kit-19 WiFi scan | [HackMD SJ9RVKox7g](https://hackmd.io/@PowenKo/SJ9RVKox7g) |
| Kit-19 WiFi Client（HTTPS） | [HackMD H1eO-coeQg](https://hackmd.io/@PowenKo/H1eO-coeQg) · `PSOC_Edge_Wi-Fi_HTTPS_Client` |
| Kit-20 BLE Find me | [HackMD HyH3Hpsx7l](https://hackmd.io/@PowenKo/HyH3Hpsx7l) |
| 官方範例 | [mtb-example-psoc-edge-usb-device-audio-recorder](https://github.com/Infineon/mtb-example-psoc-edge-usb-device-audio-recorder) · [airoc-connect-android](https://github.com/Infineon/airoc-connect-android) · [airoc-connect-ios](https://github.com/Infineon/airoc-connect-ios) |
| 延伸 HackMD | [uP-x3m_6TQClg_-TpeXbLg](http://hackmd.io/uP-x3m_6TQClg_-TpeXbLg?both) |

## 上課影片

| 影片 | 原始標題 | 作者 | 說明 |
| --- | --- | --- | --- |
| [▶ kY3t5c0mj9I](https://www.youtube.com/watch?v=kY3t5c0mj9I) | `202611213-infineon-day4`（oEmbed 回傳原文） | Powen Ko（柯博文老師） | 本堂直播，對應累積筆記的 `@2026-12-13-Class04` 段落 |
| [▶ -NZW7gCwP8Y](https://www.youtube.com/watch?v=-NZW7gCwP8Y) | `Class04-20261213-車載系統系統晶片Infineon AI 通訊程式班` | 留五針 | ✅ **播放清單 `PLQQS_pMMWPng` 目前公開可播的存檔影片之一**（2026-12-20 以播放清單 RSS 實測），課堂當日存檔 |

> 完整索引與查證方式見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)；每集在本 repo 的對應說明見 [`docs/YT-DESCRIPTIONS.md`](../docs/YT-DESCRIPTIONS.md)。

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `Class04-2026-12-13.docx` | 累積筆記（8.07 MB，SHA256 前 16 碼 `023CFC95E662F983`，12-13 15:58 存檔）：前段沿用 Class01～03；`@2026-12-13-Class04` 起新增直播／講義連結、Kit-17 滑鼠、Kit-18 錄音、cm33_s → cm33_ns → cm55 順序、Kit-19 WiFi scan 與 HTTP TEST（`httpbin.org`、`pip install -r requirements.txt`、`LOG_API_KEY`、`python server.py`、modus-shell 路徑） |
| `day4.md` | DOCX 的 Markdown 版（1.20 MB，2026-12-20 補入）：含 `audio.h`（`AUDIO_IN_NUM_CHANNELS=2U`、24-bit、48 kHz）、WiFi HTTPS Client／Server 步驟（`secure_http_client.h`／`secure_http_server.h` 的 `WIFI_SSID`／`WIFI_PASSWORD`／`WIFI_SECURITY_TYPE`、`cy_wcm_security_t`）、自簽 SSL 憑證產生（modus-shell 的 `Cygwin.bat` → `./generate_ssl_certs.sh` → `secure_keys.h` 貼上憑證）、Flask `server.py`（SQLite／CSV 記錄、網頁查看）、BLE Find Me（裝置名 `Find Me Target`、Local Bluetooth Address） |
| `day4-attach1-IMG_9294.jpg` | 課堂板卡實拍（1.83 MB）：KIT_PSE84_AI 板面特寫，USB Type-C 供電中、紅色 LED 亮起 |
| `README.md` | 本頁 |
| `~$ass04-2026-12-13.docx` | 若編輯中產生的 Word 鎖定檔，依 `.gitignore` 的 `~$*` 排除，未上傳 |

> 安全處理（2026-12-20 入庫前）：`day4.md` 原始轉換含教室 WiFi 的 SSID／密碼明文與 `secure_keys.h` 範例的 EC 私鑰，已遮蔽為 `MY_WIFI_SSID`／`MY_WIFI_PASSWORD` 佔位符與「請重新產生憑證」的註記；DOCX 本體經掃描不含該憑證文字，惟內嵌截圖仍為原始畫面，使用本資料夾前請留意。

> 本堂**沒有**新增 ModusToolbox 安裝檔快照、也沒有 `21-Backup/`：12-13 的重點是 USB 裝置、WiFi／BLE 與 HTTPS 範例，環境沿用 Class01～03 的 1.8.0（`C:\Infineon\Tools\ModusToolbox\tools_3.9\modus-shell`）；WiFi／HTTPS 專案本身以下方 HackMD 與官方範例為準，暫未另行封存至 `code/`。

## 本堂重點

```mermaid
flowchart TB
    A["@2026-12-13-Class04<br/>Live kY3t5c0mj9I"] --> B["Kit-17 USB HID 滑鼠 1"]
    A --> C["Kit-18 USB HID 錄音<br/>audio.h 48kHz/24bit/2ch"]
    C --> D["官方 audio-recorder 範例"]
    A --> E["Code 執行順序<br/>筆記明記三段順序"]
    B --> E
    D --> E
    E --> F1["1. CM33 安全專案 cm33_s"]
    F1 --> F2["2. CM33 非安全應用 cm33_ns<br/>主控 · 啟用 CM55"]
    F2 --> F3["3. CM55 應用 cm55<br/>AI 推論 / USB 主體"]
    F3 --> G["USB HID 滑鼠 / 錄音裝置<br/>USB 列舉 → Host 辨識"]
    A --> H["下午延伸：Kit-19 WiFi scan<br/>HTTPS Client / Server"]
    H --> I["自簽 SSL 憑證<br/>generate_ssl_certs.sh → secure_keys.h"]
    H --> J["Python Flask server.py<br/>SQLite/CSV 記錄 · 網頁查看"]
    A --> K["Kit-20 BLE Find me<br/>Find Me Target · AIROC Connect APP"]
```

[![USB HID 與多核心啟動流程](../docs/img/class04-usb-hid-flow.svg)](../docs/img/class04-usb-hid-flow.svg)

[![WiFi／BLE／HTTPS 流程](../docs/img/class04-wifi-ble-flow.svg)](../docs/img/class04-wifi-ble-flow.svg)

### Code 執行順序解析

筆記在 `@2026-12-13-Class04` 段落明確寫出三段執行順序，這是理解 PSoC Edge 異質多核心啟動的關鍵：

| 順序 | 專案 | 角色 | 與既有程式的對應 |
| --- | --- | --- | --- |
| 1 | `cm33_s`（CM33 安全專案） | 安全啟動、信任域與記憶體分區設定 | `vs_code_02_led/proj_cm33_s/`；`__TZ_set_MSP_NS` 切換到非安全堆疊 |
| 2 | `cm33_ns`（CM33 非安全應用程式） | 一般應用主控，呼叫 `Cy_SysEnableCM55(...)` 啟用 CM55 | `vs_code_02_led/proj_cm33_ns/main.c` 的 `CM55_APP_BOOT_ADDR` |
| 3 | `cm55`（CM55 應用程式） | 高效能核心，承載 AI 推論與 USB 裝置主體 | `vs_code_02_led/proj_cm55/` |

> 順序不能倒過來：CM33_s 先完成安全設定，CM33_ns 才能在非安全域執行並啟動 CM55；若 CM55 的記憶體配置變更，`CM55_APP_BOOT_ADDR` 必須同步更新（見 [REPO-ANALYSIS 第 2.1 節](../docs/REPO-ANALYSIS.md#21-硬體重點來自官方-bsp-與-vs_code_02_led)）。

### 為什麼 USB HID、WiFi 與 BLE 是第四堂的主題

前三堂的路徑是「GPIO（數位）→ ADC／DAC（類比）→ UART（序列）」，第四堂把節點推向**對外通訊**：

- **Kit-17 USB HID 滑鼠 1**：板子列舉為人類介面裝置（HID），電腦端直接以滑鼠驅動辨識，不需另裝驅動程式。
- **Kit-18 USB HID 錄音**：`project_cm33_ns/include/audio.h` 定義雙聲道、24-bit PCM、48 kHz 取樣；以 USB 裝置音訊路徑錄音，對應官方範例 `mtb-example-psoc-edge-usb-device-audio-recorder`，是 Edge AI「感測（麥克風）→ 模型 → 推論」的前置。
- **Kit-19 WiFi scan／HTTPS Client**：`PSOC_Edge_Wi-Fi_HTTPS_Client` 在 `secure_http_client.h` 改 `WIFI_SSID`／`WIFI_PASSWORD`／`WIFI_SECURITY_TYPE`（`cy_wcm.h` 的 `cy_wcm_security_t`），連到 `powenko.com/app/48_app/` 取得 HTML；安全版改用自簽憑證的 HTTPS Client／Server。
- **HTTP TEST 與 `server.py`**：以 `httpbin.org` 驗證連通，再用 Python + Flask 寫本機伺服器（client 訊息記錄至 SQLite／CSV，網頁可查看全部紀錄），是板子連回電腦端的最小閉環。
- **Kit-20 BLE Find me**：藍牙裝置名 `Find Me Target`（可改名），用 Infineon AIROC Connect（Android／iOS）APP 搜尋定位。

延伸閱讀：[README 第 5 節硬體與工具](../README.md#5-硬體與工具)、[REPO-ANALYSIS 第 6.4／6.5 節](../docs/REPO-ANALYSIS.md#64-usb-hid-滑鼠與錄音class04)、[工具鏈流程圖](../docs/img/toolchain-flow.svg)。
