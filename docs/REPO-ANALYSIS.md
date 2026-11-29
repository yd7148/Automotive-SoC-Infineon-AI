# 專案說明與技術解析（REPOSITORY ANALYSIS）

本檔是對 `yd7148/Automotive-SoC-Infineon-AI` 的**內容解析**：說明這個 repo 是什麼、教材如何串成一條完整的 Edge AI 學習路徑、背後的硬體／工具鏈架構，以及文件中記錄的一次真實故障排除案例。體例參考 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0)。

[![倉庫結構](img/repo-structure.svg)](img/repo-structure.svg)

---

## 1. 一句話定位

> 這是一個**車用 SoC 邊緣 AI 課程的教材快照庫**：以 Infineon PSoC™ Edge E84 AI Kit 為載體，從 Win11 環境前置、ModusToolbox™ 安裝與故障修復，走到 DEEPCRAFT／TFLM 模型部署與 GPIO 實作，並把原始筆記、手冊、截圖與安裝檔按上課日期歸檔。

| 維度 | 本 repo | 參考 repo（INDUSTRY-4.0） |
| --- | --- | --- |
| 領域 | 車用 SoC／Edge AI／MCU | 工業 4.0／PLC／機電整合／物聯網 |
| 時間跨度 | 2026-11-21 ～ 11-29（3 個教材群組） | 2026-08-25 ～ 11-26（30 堂） |
| 載體 | KIT_PSE84_AI（PSE846GPS2DBZC4A） | FX5U／DVP-PLC、Node-RED、YOLO、MySQL |
| 工具鏈 | ModusToolbox、Eclipse `mtw`、VS Code、DEEPCRAFT、TFLM | GX Works3、ISPSoft、Node-RED、Mosquitto、MySQL |
| 檔案型態 | DOCX 筆記、PDF 手冊、PNG 截圖、EXE 安裝檔 | GX3、PDF、DOC、JSON 流程、Python |
| 組織方式 | 依日期分群 + `21-Backup` 設定快照 | `Class-01` ～ `Class-30` + `docs/` + `netcheck/` |
| 共通設計 | **每群組可獨立取用**、重複快照不去重、根 README 只做導覽、Mermaid＋SVG 圖表、`.gitignore` 排除本機快取 | 相同 |

---

## 2. 三層架構：硬體 → 工具鏈 → AI

```mermaid
flowchart TB
    subgraph L3["L3 應用與 AI 層"]
        A1["DEEPCRAFT Studio<br/>模型訓練"]
        A2["DEEPCRAFT AI Hub<br/>資料集與模型庫"]
        A3["TensorFlow Lite Micro<br/>MCU 端推論"]
        A4["Blinky / GPIO 範例<br/>Cy_GPIO_Inv"]
    end
    subgraph L2["L2 開發工具層"]
        B1["ModusToolbox 1.7.1 / 1.8.0"]
        B2["Eclipse mtw<br/>BSP / Code Example"]
        B3["VS Code<br/>Cortex-Debug + clangd"]
        B4["KitProg3<br/>燒錄與除錯"]
        B5["MobaXterm<br/>序列終端"]
    end
    subgraph L1["L1 硬體層｜KIT_PSE84_AI"]
        C1["PSoC Edge E84<br/>PSE846GPS2DBZC4A"]
        C2["512-Mbit QSPI Flash<br/>128-Mbit Octal RAM"]
        C3["Wi-Fi / BT 模組<br/>LBEE5HY2FY"]
        C4["IMU / 磁力計 / 氣壓 / 濕度 / 雷達<br/>類比與數位麥克風"]
        C5["LED1~3 / SW1 (P7[0])<br/>MIPI-DSI / USB-C / IO"]
    end
    A1 --> A2 --> A3 --> A4
    B1 --> B2 --> B4
    B1 --> B3 --> B4
    B5 -.序列監控.-> C1
    A4 --> B2
    A3 --> C1
    B4 --> C1
    C1 --- C2 --- C3 --- C4 --- C5
```

[![板卡功能區塊](img/board-block.svg)](img/board-block.svg)

### 2.1 硬體重點（來自官方 BSP 文件）

- **運算**：PSoC™ Edge E84 MCU，搭配 CM33（安全／非安全）與 CM55 核心；BSP 的 linker script 明確劃分 `m55_code`、`m33_code`、`m33s_code` 等區段，說明它是**多核心異質架構**，AI 推論主要落在 CM55。
- **記憶體**：內建 RRAM／SRAM，外加 512-Mbit QSPI Flash 與 128-Mbit Octal RAM；SMIF 的 CBUS（唯讀、快）與 SBUS（可讀寫、慢）在不同 secure/non-secure 下有不同位址別名（如 `0x08000000` / `0x60000000` / `0x18000000` / `0x70000000`）。
- **周邊**：KitProg3 板載燒錄器、Wi-Fi/BT、6 軸 IMU、雷達、麥克風、環境感測器、MIPI-DSI 螢幕接口，構成典型的**車用邊緣感知節點**。
- **使用者介面**：3 顆 LED 與 1 顆按鈕 SW1；筆記記錄 SW1 接在 `P7[0]`，未按時由 1KΩ 電阻接地——這是 GPIO 入門最直接的可觀察輸出／輸入。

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

    U->>W: 關閉 Win11 智慧型應用程式管理（0~4.png）
    U->>M: 執行 1.7.1 / 1.8.0 安裝檔
    M->>L: 自我更新 2.7.8 → 3.0.8
    L-->>M: 登錄標記已安裝，但服務exe消失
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

repo 保留 **1.7.1**（健行 Day1）與 **1.8.0**（Class01／02，兩份位元相同）安裝檔。這不是疏忽，而是與 INDUSTRY-4.0 相同的「單堂可獨立取用」設計：任一堂課的資料夾都能單獨重現當時環境，不必跨資料夾拼湊。

| 安裝檔 | SHA256（前 16 碼） | 出現位置 |
| --- | --- | --- |
| 1.7.1.1738 | `C4D86BAB30E741D4` | `2026-健行-infineon-edgeAI/00-軟體/` |
| 1.8.0.1783 | `D9D9E752EC82A563` | `Class01-2026-11-22/`、`Class02-2026-11-29/` |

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

**筆記中的關鍵規則**：AI 訓練要收集足夠多的數據，**每個分類至少 200 筆**；若要商品化，資料量需在 2～3 倍以上。這句話把「課堂範例」與「產品化」的落差講得很清楚，也是這個 repo 不只是安裝教學的證明。

---

## 5. 故障案例解析：error 991533

Class01 與 Class02 的筆記都花大量篇幅記錄同一次真實故障，這是最有價值的「除錯知識」段落。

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

## 6. 風險與建議

| 項目 | 現況 | 建議 |
| --- | --- | --- |
| 個資外洩 | 原始 Eclipse `.metadata` 含 Cookies／Login Data | 已由 `.gitignore` 排除；日後新增工作區請勿取消排除 |
| 重複安裝檔 | 1.8.0 有兩份相同檔案 | 刻意保留（單堂可獨立取用）；若 repo 變大可改用 Git LFS／Releases |
| 筆記一致性 | Class01/02 筆記內容高度重疊 | 視為累積快照，不要去重；若要整理另開 `docs/` 摘要 |
| 外部連結效期 | HackMD、Google Drive、短網址可能失效 | 重要內容已截圖／內嵌於 DOCX；建議定期存檔 |
| 智慧財產 | `.exe` 為 Infineon 官方安裝檔 | 僅供教學參考，散播前確認授權條款 |

---

## 7. 小結

這個 repo 的價值不在「檔案很多」，而在它**完整保留了一條 Edge AI 入門鏈的每一個接縫**：從 Win11 設定、安裝失敗、登錄修復、BSP 與 Blinky，到模型訓練資料量守則與 GPIO 腳位。它與 INDUSTRY-4.0 形成互補——後者談 PLC／Node-RED 的工廠側，前者談 MCU／TFLM 的車用邊緣側。

---

*解析文件建立：2026-11-29。資料來源：repo 內 DOCX／PDF 筆記、Infineon KIT_PSE84_AI BSP 官方文件，以及 [INDUSTRY-4.0](https://github.com/yd7148/INDUSTRY-4.0) 的組織體例。*
