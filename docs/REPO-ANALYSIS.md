# 專案說明與技術解析（REPOSITORY ANALYSIS）

本檔是對 `yd7148/Automotive-SoC-Infineon-AI` 的**內容解析**：說明這個 repo 是什麼、教材如何串成一條完整的 Edge AI 學習路徑、背後的硬體／工具鏈架構，以及文件中記錄的真實故障排除案例與 GPIO 原始碼。體例參考 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0)。

[![倉庫結構](img/repo-structure.svg)](img/repo-structure.svg)

---

## 1. 一句話定位

> 這是一個**車用 SoC 邊緣 AI 課程的教材快照庫**：以 Infineon PSoC™ Edge E84 AI Kit 為載體，從 Win11 環境前置、ModusToolbox™ 安裝與故障修復，走到 DEEPCRAFT／TFLM 模型部署、GPIO 與按鈕實作，最後把課堂程式以 RAR 與完整 ModusToolbox 專案封存，並按上課日期歸檔。

| 維度 | 本 repo | 參考 repo（INDUSTRY-4.0） |
| --- | --- | --- |
| 領域 | 車用 SoC／Edge AI／MCU | 工業 4.0／PLC／機電整合／物聯網 |
| 時間跨度 | 2026-11-21 ～ 12-20（五堂課＋`code/`） | 2026-08-25 ～ 11-26（30 堂） |
| 載體 | KIT_PSE84_AI（PSE846GPS2DBZC4A） | FX5U／DVP-PLC、Node-RED、YOLO、MySQL |
| 工具鏈 | ModusToolbox、Eclipse `mtw`、VS Code、DEEPCRAFT、TFLM | GX Works3、ISPSoft、Node-RED、Mosquitto、MySQL |
| 檔案型態 | DOCX 筆記、PDF 手冊、Markdown、RAR 專案、C 原始碼、EXE 安裝檔 | GX3、PDF、DOC、JSON 流程、Python |
| 組織方式 | 依日期分群 + `21-Backup` + `code/` + `docs/` | `Class-01` ～ `Class-30` + `docs/` + `netcheck/` |
| 共通設計 | **每群組可獨立取用**、重複快照不去重、根 README 只做導覽、Mermaid＋SVG 圖表、`.gitignore` 排除本機快取 | 相同 |

---

## 2. 三層架構：硬體 → 工具鏈 → AI／應用

```mermaid
flowchart TB
    subgraph L3["L3 應用與 AI 層"]
        A1["DEEPCRAFT Studio<br/>模型訓練"]
        A2["DEEPCRAFT AI Hub<br/>資料集與模型庫"]
        A3["TensorFlow Lite Micro<br/>MCU 端推論"]
        A4["Blinky / GPIO 範例<br/>Cy_GPIO_Inv / Write / Read"]
        A5["Class03 待辦<br/>UART 讀取"]
    end
    subgraph L2["L2 開發工具層"]
        B1["ModusToolbox 1.8.0"]
        B2["Eclipse mtw<br/>BSP / Code Example"]
        B3["VS Code<br/>Cortex-Debug + clangd"]
        B4["KitProg3<br/>燒錄與除錯"]
        B5["MobaXterm<br/>序列終端"]
        B6["RAR 封存<br/>課堂專案快照"]
    end
    subgraph L1["L1 硬體層｜KIT_PSE84_AI"]
        C1["PSoC Edge E84<br/>CM33 ns/s + CM55"]
        C2["512-Mbit QSPI Flash<br/>128-Mbit Octal RAM"]
        C3["Wi-Fi / BT 模組<br/>LBEE5HY2FY"]
        C4["IMU / 磁力計 / 氣壓 / 濕度 / 雷達<br/>類比與數位麥克風"]
        C5["LED1~3 / SW1 (P7[0])<br/>外接 GPIO P16/P17"]
    end
    A1 --> A2 --> A3 --> A4 --> A5
    B1 --> B2 --> B4
    B1 --> B3 --> B4
    B2 --> B6
    B3 --> B6
    B5 -.序列監控.-> C1
    A4 --> B2
    A3 --> C1
    B4 --> C1
    C1 --- C2 --- C3 --- C4 --- C5
```

[![板卡功能區塊](img/board-block.svg)](img/board-block.svg)

### 2.1 硬體重點（來自官方 BSP 與 `vs_code_02_led`）

- **運算**：PSoC™ Edge E84 MCU 搭配 CM33（安全／非安全）與 CM55 核心。BSP 的 linker script 明確劃分 `m55_code`、`m33_code`、`m33s_code` 區段；`vs_code_02_led` 中的 `proj_cm33_ns/`、`proj_cm33_s/`、`proj_cm55/` 正是這種異質多核心架構的具體呈現，AI 推論主要落在 CM55。
- **記憶體**：內建 RRAM／SRAM，外加 512-Mbit QSPI Flash 與 128-Mbit Octal RAM；`config/GeneratedSource/cymem_*.ld/.icf` 與 `qspi_config.cfg` 定義各核心的記憶體映射與 SMIF 設定。
- **啟動流程**：`proj_cm33_ns/main.c` 呼叫 `Cy_SysEnableCM55(MXCM55, CM55_APP_BOOT_ADDR, CM55_BOOT_WAIT_TIME_USEC)` 啟用 CM55；若 CM55 記憶體配置變更，`CM55_APP_BOOT_ADDR` 必須同步更新。
- **周邊**：KitProg3 板載燒錄器、Wi-Fi/BT、6 軸 IMU、雷達、麥克風、環境感測器、MIPI-DSI 螢幕接口，構成典型的**車用邊緣感知節點**。
- **使用者介面**：3 顆板載 LED 與 1 顆按鈕 SW1；筆記記錄 SW1 接在 `P7[0]`，未按時由 1KΩ 電阻接地——這是 GPIO 入門最直接的可觀察輸出／輸入。

---

## 3. 工具鏈與安裝流程

[![工具鏈流程](img/toolchain-flow.svg)](img/toolchain-flow.svg)

```mermaid
sequenceDiagram
    participant U as 學員
    participant W as Win11
    participant M as ModusToolbox Setup
    participant L as Launcher Service
    participant E as Eclipse mtw / VS Code
    participant K as KIT_PSE84_AI

    U->>W: 關閉 Win11 智慧型應用程式管理
    U->>M: 執行 1.8.0 安裝檔
    M->>L: 自我更新 2.7.8 → 3.0.8
    L-->>M: 登標記已安裝，但服務 exe 消失
    M-->>U: error 991533 / launcher service 錯誤
    U->>L: 備份並刪除無效 uninstall 登錄鍵
    U->>M: 重跑官方 3.0.8 installer（實際解包）
    M->>L: 還原 idc/itb-launcher-service.exe
    L->>L: 監聽 127.0.0.1:60000
    U->>E: 啟動 mtw / VS Code（Cortex-Debug、clangd）
    E->>K: KitProg3 燒錄 Blinky（CYBSP_USER_LED1）
    K-->>U: LED 閃爍 / SW1 觸發
```

### 3.1 版本快照的意義

repo 原本保留 1.7.1（健行 Day1）與 1.8.0（Class01／02／03，三份位元相同）安裝檔；本次整理移除 1.7.1，保留三份 1.8.0。這與 INDUSTRY-4.0 的「單堂可獨立取用」設計一致：任一堂課的資料夾都能單獨重現當時環境。

| 安裝檔 | SHA256（前 16 碼） | 出現位置 | 現況 |
| --- | --- | --- | --- |
| 1.7.1.1738 | `C4D86BAB30E741D4` | 原 `2026-健行/00-軟體/` | 已移除 |
| 1.8.0.1783 | `D9D9E752EC82A563` | Class01／Class02／Class03 | 保留三份 |

---

## 4. 邊緣 AI 模型生命週期

```mermaid
flowchart LR
    D["資料收集<br/>每分類 ≥ 200 筆<br/>商品化 ×2~3"] --> T["DEEPCRAFT Studio<br/>標註 / 訓練"]
    T --> H["DEEPCRAFT AI Hub<br/>模型管理"]
    H --> C["轉換 / 量化<br/>TensorFlow Lite Micro"]
    C --> F["燒錄進 MCU Flash<br/>KitProg3"]
    F --> I["推論<br/>CM55 + 感測器輸入"]
    I --> O["輸出<br/>LED / UART / 無線"]
    O -.錯誤分析與補資料.-> D
```

[![邊緣 AI 流程](img/edge-ai-pipeline.svg)](img/edge-ai-pipeline.svg)

**筆記中的關鍵規則**：AI 訓練要收集足夠多的數據，**每個分類至少 200 筆**；若要商品化，資料量需在 2～3 倍以上。這句話把「課堂範例」與「產品化」的落差講得很清楚，也是這個 repo 不只是安裝教學的證明。DEEPCRAFT AI Hub、TFLM 與官方範例連結則出現在三份筆記中，形成「訓練 → 部署 → 推論」的閉環。

---

## 5. 故障案例解析：error 991533

Class01 與 Class03 的筆記都花大量篇幅記錄同一次真實故障，這是最有價值的「除錯知識」段落。

```mermaid
flowchart TB
    S["error 991533<br/>Setup GUI 顯示 launcher service 錯誤"] --> D1["查 launch-tool.log<br/>Fatal: exec ... file does not exist"]
    D1 --> D2["查自我更新 log<br/>顯示 2.7.8 → 3.0.8 成功"]
    D2 --> D3["比對登錄檔與檔案<br/>登錄：已安裝 3.0.8<br/>資料夾：exe 全數消失"]
    D3 --> D4["排除防毒隔離<br/>下載檔 MD5 與官方一致"]
    D4 --> R1["備份 uninstall 登錄鍵 → .reg"]
    R1 --> R2["刪除無效登錄鍵<br/>解除同版本鎖定"]
    R2 --> R3["重新執行官方 3.0.8 installer<br/>（Inno Setup，需實際解包）"]
    R3 --> R4["重啟 ModusToolbox Setup"]
    R4 --> V["驗證：服務監聽 60000<br/>GUI 顯示 Login、無錯誤"]
```

[![修復流程](img/setup-repair-flow.svg)](img/setup-repair-flow.svg)

```mermaid
stateDiagram-v2
    [*] --> 版本2_7_8_正常
    版本2_7_8_正常 --> 更新中 : 自我更新 3.0.8
    更新中 --> 登錄標記已安裝 : 安裝程式回報成功
    登錄標記已安裝 --> 服務檔案遺失 : exe 被移除
    服務檔案遺失 --> 錯誤991533 : CreateProcess failed code 2
    錯誤991533 --> 清理登錄 : 備份 + 刪除無效鍵
    清理登錄 --> 重裝3_0_8 : 執行 Inno Setup 解包
    重裝3_0_8 --> 服務恢復 : 監聽 127.0.0.1:60000
    服務恢復 --> [*]
```

### 5.1 可提煉的通則

1. **「已安裝」是登錄狀態，不一定是檔案狀態**——解除安裝程式不見時，重裝會被同版本鎖定擋下。
2. **下載的 artifact 未必是服務本體**：3.0.8 的安裝檔是 Inno Setup 包，必須「執行讓它解包」，不能直接複製改名。
3. **驗證要比對三件事**：檔案是否存在、處理程序是否監聽、GUI 是否不再報錯。筆記還記錄了唯一殘留：舊錯誤視窗因 shell 未提權無法終止，但不影響功能。

`21-Backup/` 內的 `launcher.conf`、`oauth-login.settings.json`、`update-metadata.json` 正是處置前的設定快照；其中 OAuth 檔只含端點與 clientId，**沒有存 token**，可安全公開。

---

## 6. GPIO 實作解析：從 Blinky 到按鈕

`day2.md` 保存了完整的課堂程式碼演進，搭配 `code/` 內的六份 RAR 專案，可以還原「為什麼這樣改」的思考過程。

```mermaid
flowchart TB
    A["Step 1：Blinky<br/>Cy_GPIO_Inv(CYBSP_USER_LED1_PORT,<br/>CYBSP_USER_LED1_PIN)"] --> B["Step 2：外加 LED 不亮<br/>GPIO_PRT16 預設為相機 D0 高阻"]
    B --> C["Step 3：改驅動模式<br/>Cy_GPIO_SetDrivemode(P16.0,<br/>CY_GPIO_DM_STRONG_IN_OFF)"]
    C --> D["Step 4：三顆外接 LED<br/>P16.6 / P17.4 / P17.3"]
    D --> E["Step 5：BSP 預設占用<br/>Cy_GPIO_SetHSIOM(P17.4, HSIOM_SEL_GPIO)<br/>從 TCPWM 改回 GPIO"]
    E --> F["Step 6：按鈕輸入<br/>SW1 = P7[0]；外部按鈕 = P17.4"]
    F --> G["Step 7：等待 CM55 初始化<br/>Cy_SysLib_DelayUs(10000U)<br/>避免覆寫 GPIO 設定"]
```

[![GPIO 腳位對應](img/gpio-pin-map.svg)](img/gpio-pin-map.svg)

### 6.1 關鍵 API 對照

| API | 用途 | 筆記中的情境 |
| --- | --- | --- |
| `Cy_GPIO_Inv(port, pin)` | 輸出反轉 | LED1 以 1 Hz 閃爍；P16.0 外接 LED |
| `Cy_GPIO_Write(port, pin, value)` | 設定高低電位 | 三顆 LED 輪流點亮、按鈕觸發點燈 |
| `Cy_GPIO_Read(port, pin)` | 讀取輸入 | SW1（P7[0]）與外部按鈕（P17.4），按下為 0 |
| `Cy_GPIO_SetDrivemode(...)` | 改驅動模式 | `CY_GPIO_DM_STRONG_IN_OFF`（輸出）、`CY_GPIO_DM_HIGHZ`（輸入） |
| `Cy_GPIO_SetHSIOM(...)` | 改腳位功能 | 把 TCPWM／相機功能改回 `HSIOM_SEL_GPIO` |
| `Cy_GPIO_Pin_FastInit(...)` | 一次設定方向／初始值和 HSIOM | 等待 CM55 完成後再初始化 P17.3／P17.4 |
| `Cy_SysLib_Delay(ms)` / `DelayUs(us)` | 延遲 | 500 ms 閃爍、100～500 µs 按鈕輪詢 |

### 6.2 一個具體的除錯推理

`day2.md` 中「P16.0 外接到實際的 LED 不會亮」不是單純接線錯誤，而是 BSP 將該腳位配置為相機 D0 的高阻抗輸入。解法是先用 `Cy_GPIO_SetDrivemode(GPIO_PRT16, 0, CY_GPIO_DM_STRONG_IN_OFF)` 改成強驅動輸出；同理，P17.4 預設給 TCPWM 使用，必須以 `Cy_GPIO_SetHSIOM` 改回 GPIO。這類「BSP 預設 vs. 課堂需求」的衝突，正是初學者最常卡住的地方，也是 `code/` 內六份 RAR 存在的價值——每一份都是一個可對照的 working snapshot。

### 6.3 ADC／DAC／UART 延伸

最新版 `Class03-2026-12-06.docx`（7.80 MB）在 `@Class03-2026-12-06` 之後補進了一整段類比輸入與通訊教學：從 ADC 基本原理到 Autonomous Analog 驅動，再到 UART 收發。這讓本 repo 的學習路徑從「數位 GPIO」延伸到「感知類比訊號 → MCU 處理 → 序列埠輸出」，也補上了先前筆記中標記「UART 讀取還沒做」的缺口。

[![ADC／DAC／UART 流程](img/adc-dac-uart-flow.svg)](img/adc-dac-uart-flow.svg)

```mermaid
flowchart LR
    S["感測器<br/>光敏 / LM35 / VR / 麥克風"] --> A["SAR ADC<br/>Vref 3.3V · 12-bit 0~4095"]
    A --> F["軟體濾波<br/>簡單平均 / 移動平均 FILTER_SIZE=8"]
    F --> U["Autonomous Analog<br/>Cy_AutAnalog_Init + Enable"]
    U --> R["Cy_AutAnalog_SAR_IsBusy(0)<br/>SAR_ReadResult(...)"]
    R --> P["UART printf<br/>ADC Counts = ..."]
    P --> X["USB CH340 外接 UART"]
    D["DAC：數位 → 類比輸出"] --> C["CM33_S 安全啟動<br/>__TZ_set_MSP_NS → NonSecure_ResetHandler"]
```

**關鍵公式與參數**（摘自筆記）：

| 主題 | 內容 |
| --- | --- |
| 電壓 → ADC | `ADC_Value = Vin / Vref × (2^N - 1)`；Vref=3.3V、N=12 時 1.65V ≈ 2048 |
| ADC → 電壓 | `Vin = ADC_Value / 4095 × 3.3V`；3000 ≈ 2.42V |
| 安全限制 | ADC 腳位範圍 0～3.3V，不可直接接 5V／12V／24V／AC 110V |
| 取樣率 | SPS（Samples Per Second）；溫度 1～10 Hz、光線／VR 10～100 Hz、音訊 8k/16k/44.1k Hz |
| 濾波 | 16 點簡單平均；`FILTER_SIZE=8` 移動平均（`sum -= buffer[index]`） |
| Autonomous Analog | `Cy_AutAnalog_Init(&autonomous_analog_init)` → `Cy_AutAnalog_Enable()` → `while (Cy_AutAnalog_SAR_IsBusy(0))` → `Cy_AutAnalog_SAR_ReadResult(...)` |
| UART | `setvbuf(stdin/stdout, NULL, _IONBF, 0)`、`getchar()`、`printf("RX: %c\\r\\n", ch)`、`clearerr(stdin)` |

> 筆記中 `SAR_INPUT_TYPE` 若編譯失敗，需搜尋 `cy_en_autanalog_sar_input_t` 並改用 `cy_autanalog_sar.h` 實際定義的 enum 名稱——這是另一個「官方標頭版本與講義不一致」的除錯提示，與 5.1 節的 991533 案例互相呼應。

### 6.4 USB HID 滑鼠與錄音（Class04）

Class04 筆記（`@2026-12-13-Class04`，直播 `kY3t5c0mj9I`）把通訊介面從 UART（Class03）推進到 **USB Device**：板子不再只是被動序列埠，而是以標準 USB 裝置形態向電腦列舉。這是「週邊通訊」章節的自然終點，也是 Edge AI 音訊感測落地前的前置步驟。

[![USB HID 與多核心啟動流程](img/class04-usb-hid-flow.svg)](img/class04-usb-hid-flow.svg)

```mermaid
sequenceDiagram
    participant S as proj_cm33_s<br/>CM33 安全
    participant N as proj_cm33_ns<br/>CM33 非安全
    participant M as proj_cm55<br/>CM55
    participant USB as USB Device<br/>HID / Audio
    participant HOST as 電腦 Host
    S->>S: 安全啟動 · 信任域/分區設定
    S->>N: 切換非安全域 __TZ_set_MSP_NS
    N->>N: cybsp_init · 周邊初始化
    N->>M: Cy_SysEnableCM55(CM55_APP_BOOT_ADDR)
    M->>USB: 載入 USB Device 應用
    USB->>HOST: 列舉（HID 滑鼠 / 音訊錄音）
    HOST-->>USB: 辨識為滑鼠 / 麥克風輸入裝置
```

| 項目 | 內容 | 來源 |
| --- | --- | --- |
| Kit-17 USB HID 滑鼠 1 | 板子列舉為 HID，電腦端以標準滑鼠驅動使用 | HackMD `r1KFPFzgmx`、Class04 筆記 |
| Kit-18 USB HID 錄音 | 麥克風音訊以 USB 裝置路徑送出 | HackMD `H1VDuFzgmg` |
| 官方範例 | `mtb-example-psoc-edge-usb-device-audio-recorder` | github.com/Infineon |
| Code 執行順序 | **cm33_s → cm33_ns → cm55**（筆記明記，順序不可倒） | Class04 筆記 `@2026-12-13-Class04` |

**啟動順序為什麼重要**：2.1 節已指出 `proj_cm33_ns/main.c` 以 `Cy_SysEnableCM55(MXCM55, CM55_APP_BOOT_ADDR, ...)` 啟動 CM55，且 `CM55_APP_BOOT_ADDR` 必須與 CM55 記憶體配置同步。Class04 把這條鏈完整寫出——cm33_s 先立安全邊界，cm33_ns 在非安全域主控並負責啟動，cm55 最後承載 AI 推論與 USB 裝置主體。USB HID 範例若在 cm55 測試失敗，應先回頭確認這三段順序與 boot address，而不是先懷疑 USB 描述符。

> 與 INDUSTRY-4.0 的對照：INDUSTRY-4.0 用 Node-RED／Modbus 把 PLC 資料推上網頁儀錶板，本 repo 在 MCU 端用 USB HID／UART 把感測結果送回電腦——兩者都是「感測 → 處理 → 輸出」的閉環，只是節點位置不同（工廠閘道 vs. 車用邊緣節點）。

### 6.5 WiFi／BLE／HTTPS（Class04 後半）

Class04 下午（12-13 15:58 存檔的 DOCX 與 12-20 補入的 `day4.md`）把通訊從 USB 推向 IP 網際網路與藍牙：

[![WiFi／BLE／HTTPS 流程](img/class04-wifi-ble-flow.svg)](img/class04-wifi-ble-flow.svg)

```mermaid
flowchart LR
    subgraph W["Kit-19 WiFi"]
        W1["WiFi Scan<br/>SJ9RVKox7g"] --> W2["HTTPS Client<br/>H1eO-coeQg<br/>secure_http_client.h"]
        W2 --> W3["連 powenko.com/app/48_app<br/>取得 HTML"]
        W4["HTTPS Server<br/>secure_http_server.h"] --> W5["板端直接供 HTTPS<br/>mysecurehttpserver.local"]
        W2 -.共用憑證流程.-> C1["modus-shell / Cygwin.bat<br/>./generate_ssl_certs.sh"]
        W4 -.-> C1
        C1 --> C2["secure_keys.h<br/>SERVER_CERT / PRIVATE_KEY / ROOTCA"]
        C2 -.貼上憑證.-> W4
    end
    subgraph H["HTTP TEST 閉環"]
        H1["httpbin.org<br/>驗證外網連通"] --> H2["Flask server.py<br/>pip install -r requirements.txt"]
        H2 --> H3["SQLite / CSV 記錄<br/>網頁查看紀錄"]
    end
    subgraph B["Kit-20 BLE"]
        B1["BLE Find Me<br/>HyH3Hpsx7l<br/>裝置名 Find Me Target"] --> B2["AIROC Connect APP<br/>Android / iOS 搜尋定位"]
    end
```

**關鍵設定點**（摘自 `day4.md`）：

| 主題 | 檔案／指令 | 重點 |
| --- | --- | --- |
| WiFi 連線 | `secure_http_client.h`／`secure_http_server.h` | 改 `WIFI_SSID`／`WIFI_PASSWORD`／`WIFI_SECURITY_TYPE`；安全類型定義見 `cy_wcm.h` 的 `cy_wcm_security_t` |
| HTTPS 憑證 | modus-shell 的 `Cygwin.bat` → `PSOC_Edge_Wi-Fi_HTTPS_Server/script` → `./generate_ssl_certs.sh` | 自簽 SSL；產生後把 `mysecurehttpserver.local.crt`／`.key` 與 `root_ca.crt` 貼入 `secure_keys.h` 三個巨集 |
| 本機伺服器 | `server.py`（Python + Flask） | client 訊息記錄至 SQLite 或 CSV，網頁可查看；DOCX 另記 `LOG_API_KEY="0000"` 佔位與 `python server.py` 啟動 |
| BLE Find Me | Kit-20 設定 | 裝置名預設 `Find Me Target`（可改名），Local Bluetooth Address 可改；以 AIROC Connect APP 搜尋 |
| 音訊設定（承接 6.4） | `proj_cm33_ns/include/audio.h` | `AUDIO_IN_NUM_CHANNELS=2U`、24-bit PCM、`AUDIO_IN_SAMPLE_FREQ=AUDIO_SAMPLING_RATE_48KHZ` |

> 安全註記：`day4.md` 入庫版已遮蔽教室 WiFi 憑證並移除範例 EC 私鑰（請自行以 `generate_ssl_certs.sh` 重新產生），DOCX 內嵌截圖則仍為原始畫面——公開散佈教材時，WiFi 密碼與私鑰務必只留板端標頭、不進公開筆記。此原則與 INDUSTRY-4.0 排除清單中「不入庫本機憑證／快取」的政策一致。

---

## 7. 原始碼專案剖析

[![程式專案地圖](img/code-archive-map.svg)](img/code-archive-map.svg)

```mermaid
flowchart LR
    subgraph A["課堂封存（RAR）"]
        A1["01 IDE HelloWorld"]
        A2["02 VS Code HelloWorld"]
        A3["03 P16.0 LED"]
        A4["04 三顆 LED"]
        A5["05 SW1 → 三顆 LED"]
        A6["06 外部按鈕 → LED"]
    end
    subgraph B["vs_code_02_led（完整解包）"]
        B1["bsps/TARGET_APP_KIT_PSE84_AI<br/>BSP / GeneratedSource / Doxygen"]
        B2["proj_cm33_ns / proj_cm33_s<br/>CM33 安全與非安全應用"]
        B3["proj_cm55<br/>AI 推論核心"]
        B4[".vscode + Makefile + libs<br/>除錯與建置設定"]
    end
    A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> B
    B1 --- B2 --- B3 --- B4
```

`vs_code_02_led/` 的價值在於它是**未經過度清理的真實工作區**：保留 `.clangd`、`.cyignore`、`.modustoolbox/`、`vs_code_02_led.code-workspace`、`openocd.tcl`，以及 BSP 自動生成的 `cycfg_*.c/.h`、`cymem_*.ld/.icf`。`.vscode/launch.json`、`tasks.json`、`settings.json` 則直接展示 Cortex-Debug 與 clangd 的接入方式。

> 版控上刻意排除 `build/`：其中 1,704 個 `.o/.d/.rsp/.elf/.hex/.map` 約 51 MB，全數可由 `Makefile` 重建；留下原始碼與設定即可重現環境。

---

## 8. 教材重組與快照策略

[![教材重組對照](img/reorg-map.svg)](img/reorg-map.svg)

```mermaid
flowchart TB
    OLD["2026-健行-infineon-edgeAI<br/>舊單一資料夾"] -->|"day1.docx + 兩份 PDF"| N1["Class01/day1/"]
    OLD -->|"1.7.1 安裝檔 + Win11 截圖"| X["移除"]
    OLD -->|"README"| N2["Class01/02/03 + code/ README"]
    NEW1["Class01 原有檔案"] --> N3["Class01-2026-11-22/"]
    NEW2["Class02 原有檔案"] --> N4["Class02-2026-11-29/"]
    NEW3["Class03 新增"] --> N5["Class03-2026-12-06/"]
    NEW4["六份 RAR + MTB 專案"] --> N6["code/"]
    N1 --> N3
    N2 --> N3
    N2 --> N4
    N2 --> N5
    N2 --> N6
```

這個重組反映一個明確取捨：把「健行 Day1」的通用教材就地併入第一堂，讓 Class01 自成完整單元；第三堂與程式專案則獨立成群。與 INDUSTRY-4.0 相同，**不做跨資料夾去重**——例如三份完全相同的 1.8.0 安裝檔、Class02 內兩組不同檔名的相同 PDF，都刻意保留。

---

## 9. 影片資料來源與可取得性

[![影片與資料夾對應](img/video-map.svg)](img/video-map.svg)

本 repo 的「直播」與「當日存檔」有兩類來源，兩者互補：

- **授課直播（Powen Ko／柯博文老師）**：`VLFchBEuYNE`（day1）、`7Y949APfjII`（day2）、`kXXhhUJFgtk`（day3），ID 來自三份筆記，標題經 YouTube oEmbed 驗證。
- **課堂存檔（留五針頻道）**：`L5U1AweIKVA`（Class03-...班1）與 `zKocrNGLTTI`（Class03-...班）。前者是播放清單 `PLQQS_pMMWPng` 中唯一對外可播放的影片。

```mermaid
flowchart TB
    V["影片來源"] --> L["直播：day1 / day2 / day3<br/>Powen Ko"]
    V --> A["存檔：Class03 班 / 班1<br/>留五針"]
    L --> C1["Class01 README"]
    L --> C2["Class02 README"]
    L --> C3["Class03 README"]
    A --> C3
    C2 --> CD["code/README.md<br/>GPIO 範例對照"]
    C3 --> CD
    C1 --> IX["docs/VIDEO-INDEX.md"]
    C2 --> IX
    C3 --> IX
```

> 2026-12-06 以瀏覽器實際查證：播放清單標示「3 部影片」，但其中 2 部顯示「無法播放」而被隱藏。因此本 repo 以筆記中的直播 ID 為主，同時保留可播放的存檔影片，並在 [VIDEO-INDEX.md](VIDEO-INDEX.md) 如實記載狀態。

---

## 10. 風險與建議

| 項目 | 現況 | 建議 |
| --- | --- | --- |
| 個資外洩 | 原始 Eclipse `.metadata` 含 Cookies／Login Data | 已由 `.gitignore` 排除；日後新增工作區請勿取消排除 |
| 建置產物 | `build/` 內 1,704 檔約 51 MB | 已排除；需要韌體時由 `Makefile` 重建，或改用 Releases |
| 重複教材 | 1.8.0 有三份、Class02 有兩組相同 PDF | 刻意保留（單堂可獨立取用）；若 repo 變大可改 Git LFS／Releases |
| 筆記一致性 | Class01／02／03 筆記高度重疊 | 視為累積快照，不要去重；若要整理另開 `docs/` 摘要 |
| 筆記格式 | `day1.md`／`day2.md` 含大量 base64 內嵌圖片（合計約 3.5 MB） | 保留原始轉換結果；GitHub 可直接預覽，但文字搜尋會被 base64 干擾 |
| 外部連結效期 | HackMD、Google Drive、短網址可能失效 | 重要內容已內嵌於 DOCX／Markdown；建議定期存檔 |
| 智慧財產 | `.exe`／`.rar` 為 Infineon 官方或課堂教材 | 僅供教學參考，散播前確認授權條款 |
| 影片可取得性 | 播放清單 3 部中有 2 部目前無法播放 | 保留影片 ID 與標題於 [VIDEO-INDEX.md](VIDEO-INDEX.md)；若恢復只需更新狀態欄 |

---

## 11. 小結

這個 repo 的價值不在「檔案很多」，而在它**完整保留了一條 Edge AI 入門鏈的每一個接縫**：從 Win11 設定、安裝失敗、登錄修復、BSP 與 Blinky，到模型訓練資料量守則、GPIO 腳位衝突、ADC／DAC／UART，再到 USB HID 裝置列舉、cm33_s → cm33_ns → cm55 多核心啟動順序、WiFi／HTTPS 與 BLE Find Me，以及把課堂程式封存成可重現的 RAR／MTB 專案。它與 INDUSTRY-4.0 形成互補——後者談 PLC／Node-RED 的工廠側，前者談 MCU／TFLM 的車用邊緣側。

---

*解析文件更新：2026-12-20（新增第 6.5 節 WiFi／BLE／HTTPS，資料來源為 Class04 下午增補段落與 `day4.md`；Class05 已開始記錄 DEEPCRAFT Studio Kit-25，俟課後筆記補齊再擴充）。資料來源：repo 內 DOCX／PDF／Markdown 筆記、`code/` 原始碼、Infineon KIT_PSE84_AI BSP 官方文件，以及 [INDUSTRY-4.0](https://github.com/yd7148/INDUSTRY-4.0) 的組織體例。*
