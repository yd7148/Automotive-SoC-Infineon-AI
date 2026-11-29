# 車用 SoC × Infineon Edge AI｜課程教材庫

[![repo-structure](docs/img/repo-structure.svg)](docs/img/repo-structure.svg)

本倉庫收錄 **2026-11-21 ～ 2026-11-29** 期間「Automotive SoC／Infineon PSoC™ Edge E84 AI Kit」課程的原始講義、筆記、板卡手冊、環境安裝截圖與 ModusToolbox™ 安裝程式。主題橫跨 **車用 MCU 硬體認識 → Edge AI 開發環境建置 → TFLM／DEEPCRAFT 模型部署 → GPIO 實作與常見故障排除**。

文件體例參考 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0)：根目錄 README 做「索引與導覽」，`docs/` 存放教材地圖、推送紀錄與解析報告，`docs/img/` 存放 SVG 圖表，各堂課資料夾各自附 README。

| 項目 | 內容 |
| --- | --- |
| 線上倉庫 | [https://github.com/yd7148/Automotive-SoC-Infineon-AI](https://github.com/yd7148/Automotive-SoC-Infineon-AI) |
| 預設分支 | `main` |
| 課程期間 | 2026-11-21／22（Class 01）、2026-11-29（Class 02）；另有健行科大 Day1 教材 |
| 開發板 | Infineon **PSoC™ Edge E84 AI Kit（KIT_PSE84_AI）**、PSE846GPS2DBZC4A |
| 主要工具 | ModusToolbox™、Eclipse `mtw`、VS Code＋Cortex-Debug＋clangd、KitProg3、DEEPCRAFT™ Studio、TensorFlow Lite for Microcontrollers |
| 上課直播 | [YouTube Live（VLFchBEuYNE）](https://youtube.com/live/VLFchBEuYNE?feature=share) |
| 文件語言 | 繁體中文 |

> 本頁只做「索引與導覽」。完整解析請見 [docs/REPO-ANALYSIS.md](docs/REPO-ANALYSIS.md)；逐檔清單見 [docs/COURSE-MAP.md](docs/COURSE-MAP.md)；版控與推送檢核見 [docs/PUSH-RECORD.md](docs/PUSH-RECORD.md)。

---

## 1. 課程主題地圖

```mermaid
flowchart LR
    subgraph P0["課前準備｜健行 Day1"]
        A0["板卡介绍<br/>KIT_PSE84_AI"]
        A1["Win11 智慧型應用程式<br/>管理關閉"]
        A2["ModusToolbox 1.7.1<br/>安裝與修復"]
    end
    subgraph P1["Class 01｜11-21／22 环境建立"]
        B1[" ModusToolbox 1.8.0<br/>Launcher Service 修复"]
        B2["Eclipse mtw 工作區<br/>BSP 與 Code Example"]
        B3["Blinky<br/>Cy_GPIO_Inv / 延迟"]
    end
    subgraph P2["Class 02｜11-22／29 进阶实作"]
        C1["Edge AI 观念<br/>DEEPCRAFT / TFLM"]
        C2["VS Code<br/>Cortex-Debug / clangd"]
        C3["GPIO 與按鈕<br/>LED1~3 / SW1"]
    end
    A0 --> A1 --> A2 --> B1 --> B2 --> B3 --> C1 --> C2 --> C3
```

```mermaid
flowchart TB
    REPO["Automotive-SoC-Infineon-AI"] --> JX["2026-健行-infineon-edgeAI<br/>Day1 教材與板卡手冊"]
    REPO --> C1["Class01-2026-11-22<br/>環境建置與故障修復"]
    REPO --> C2["Class02-2026-11-29<br/>Edge AI 與 GPIO 進階"]
    REPO --> DOC["README.md / docs/<br/>索引、地圖、解析與推送紀錄"]

    JX --> JX1["day1.docx<br/>課程連結與工具清單"]
    JX --> JX2["KIT_PSE84_AI 两份 PDF<br/>Quick Start / User Guide"]
    JX --> JX3["00-軟體<br/>MTB 1.7.1 安裝包"]
    JX --> JX4["關閉Win11智慧型應用程式管理<br/>5 張操作截圖"]

    C1 --> C11["Class01 笔记 docx<br/>含 error 991533 修复纪实"]
    C1 --> C12["21-Backup<br/>Launcher 设定备份"]
    C1 --> C13["MTB 1.8.0 安裝包"]

    C2 --> C21["Class02 笔记 docx<br/>TFLM / 按钮 / LED"]
    C2 --> C22["21-Backup<br/>Launcher 设定备份"]
    C2 --> C23["MTB 1.8.0 安裝包"]
```

### 課程簡軸（SVG）

[![課程時間軸](docs/img/course-timeline.svg)](docs/img/course-timeline.svg)

---

## 2. 目录结构

```text
Automotive-SoC-Infineon-AI/
├─ 2026-健行-infineon-edgeAI/
│  ├─ README.md                     # 本资料夹导览
│  ├─ day1/                         # day1.docx + KIT_PSE84_AI 两份 PDF
│  ├─ 00-軟體/                      # ModusToolbox 1.7.1 安裝包
│  ├─ 關閉Win11智慧型應用程式管理/    # 0.png ~ 4.png
│  └─ FFD51C87....jpg
├─ Class01-2026-11-22/
│  ├─ README.md
│  ├─ Class01-2026-11-21-Automotive-SoC-Infineon A-Notes.docx
│  ├─ Day1-2026-11-21.docx
│  ├─ Agenda-FFD51C87....jpg
│  ├─ 21-Backup/                    # launcher.conf / oauth-login.settings.json 等
│  └─ ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe
├─ Class02-2026-11-29/
│  ├─ README.md
│  ├─ Class02-2026-11-22-Automotive-SoC-Infineon A-Notes.docx
│  ├─ 21-Backup/
│  └─ ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe
├─ docs/
│  ├─ COURSE-MAP.md                 # 逐檔清單、技能矩陣、建議閱讀順序
│  ├─ REPO-ANALYSIS.md              # 詳細說明與技術解析（含 Mermaid / SVG）
│  ├─ PUSH-RECORD.md                # 推送流程、指令與驗證紀錄
│  └─ img/                          # 6 張 SVG 圖
├─ image.png
├─ README.md
└─ .gitignore
```

> 原始資料夾另有 `01-Eclipse-mtw/.metadata/`（Eclipse/EBWebView 工作區快取，含瀏覽器 Cookies 與 Login Data，約 150 MB）與 Word 暫存檔；依 [版控政策](#7-版控與檔案政策) 排除，未上傳。

---

## 3. 教材索引

| # | 資料夾 | 日期 | 主題 | 代表教材 |
| --- | --- | --- | --- | --- |
| A | `2026-健行-infineon-edgeAI` | 2026（健行科大 Day1） | 板卡介紹、環境前置、Win11 設定 | `day1.docx`、`KIT_PSE84_AI user guide.pdf`、`KIT_PSE84_AI quick start guide.pdf` |
| 01 | `Class01-2026-11-22` | 2026-11-21／22 | ModusToolbox 安裝、Launcher Service 修復、Blinky | `Class01-...-Notes.docx`、`Day1-2026-11-21.docx` |
| 02 | `Class02-2026-11-29` | 2026-11-22／29 | Edge AI 流程、DEEPCRAFT／TFLM、VS Code、GPIO／SW1 | `Class02-...-Notes.docx`、`21-Backup/` |

> Class01 筆記標題寫 11-21、資料夾名為 11-22；Class02 筆記檔名沿用 11-22、資料夾名為 11-29。兩者都是**同一份累積筆記在不同上課日的快照**，刻意保留以便逐堂回溯，類似 INDUSTRY-4.0 的「單堂可獨立取用」設計。

---

## 4. 建議學習路徑

```mermaid
flowchart LR
    S["開始"] --> A["讀 KIT_PSE84_AI<br/>Quick Start / User Guide"]
    A --> B["關閉 Win11 智慧型應用程式管理<br/>依 0.png~4.png 操作"]
    B --> C["安裝 ModusToolbox<br/>1.7.1 或 1.8.0"]
    C --> D{"Launcher 服務正常？"}
    D -->|"否：error 991533"| E["清無效登錄鍵<br/>重裝 3.0.8 → 重啟 Setup"]
    D -->|是| F["Eclipse mtw / VS Code<br/>建立 BSP 與 Blinky"]
    E --> F
    F --> G["Edge AI：<br/>DEEPCRAFT 訓練 → TFLM 部署"]
    G --> H["GPIO 驗證：<br/>Cy_GPIO_Inv 控制 LED / 讀 SW1"]
    H --> I["歸檔筆記與截圖到對應 Class 資料夾"]
```

[![工具鏈流程](docs/img/toolchain-flow.svg)](docs/img/toolchain-flow.svg)

---

## 5. 硬體與工具

### 5.1 KIT_PSE84_AI 板卡（摘自官方 BSP 文件）

| 項目 | 規格 |
| --- | --- |
| MCU | PSoC™ Edge E84（PSE846GPS2DBZC4A） |
| 記憶體 | 512-Mbit QSPI Flash、128-Mbit Octal RAM |
| 無線 | LBEE5HY2FY Wi-Fi／Bluetooth® 模組 |
| 感測器 | 6 軸 IMU、3 軸磁力計、氣壓計、濕度計、雷達、類比／數位麥克風 |
| 介面 | KitProg3 板載燒錄器、R-Pi 相容 MIPI-DSI、USB Type-C、擴充 IO |
| 使用者介面 | LED1／LED2／LED3、按鈕 SW1（MCU 腳位 P7[0]，經 1KΩ 下拉） |
| 電壓 | 1.8 V／3.3 V（MCU 與周邊電源域） |

[![板卡功能區塊](docs/img/board-block.svg)](docs/img/board-block.svg)

### 5.2 工具對照

| 工具 | 用途 | 相關檔案 |
| --- | --- | --- |
| ModusToolbox™ 1.7.1／1.8.0 | BSP、程式碼範例、建置工具鏈 | 兩份 `ModusToolboxSetupInstaller_*.exe` |
| Eclipse `mtw` | 原生 IDE 工作區（`01-Eclipse-mtw/`，快取已排除） | 筆記中的 `BLINKY_LED_DELAY_MSEC` |
| VS Code＋Cortex-Debug＋clangd | 替代編輯器與除錯／靜態分析 | `day1.docx` |
| DEEPCRAFT™ Studio／AI Hub | 邊緣 AI 模型訓練與部署 | 筆記中的 AI Hub 連結 |
| TensorFlow Lite for Microcontrollers | MCU 端推論 | 筆記中的 TFLM 連結 |
| KitProg3 | 板載燒錄與除錯 | `KIT_PSE84_AI user guide.pdf` |
| MobaXterm | 序列埠／終端機 | `day1.docx` |

---

## 6. 外部資源

| 資源 | 連結 |
| --- | --- |
| 上課直播 | https://youtube.com/live/VLFchBEuYNE?feature=share |
| ModusToolbox 安裝教學（YT） | https://youtu.be/tOk3Q9gtFdk |
| 講義 Google Drive | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| 講義短網址 | http://www.powenko.com/?c=VFDLGi |
| Infineon 問卷 | https://forms.gle/jQqdSTQbZwPUDnzz5 |
| HackMD：板卡介紹／MTB 安裝／VS Code／按鈕 | [1](https://hackmd.io/@PowenKo/S143m0JJQxx) · [2](https://hackmd.io/@PowenKo/rySlo0ykml) · [3](https://hackmd.io/@PowenKo/B1Ohs0yyXe) · [9](https://hackmd.io/@PowenKo/B1vkG5Pxze) |
| KIT_PSE84_AI BSP | https://infineon.github.io/TARGET_KIT_PSE84_AI/html/index.html |
| Infineon 程式範例 | https://github.com/Infineon/Code-Examples-for-ModusToolbox-Software |
| DEEPCRAFT AI Hub | https://www.infineon.com/psocdeveloper/ai-hub |
| TensorFlow Lite Micro | https://www.tensorflow.org/lite/microcontrollers?hl=zh-tw |
| AN235935 | Getting started with PSOC™ Edge on ModusToolbox™ |

---

## 7. 版控與檔案政策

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
```

- **分支策略**：單一 `main` 分支，線性提交。
- **排除項目**：Eclipse 工作區 `.metadata/`（含瀏覽器 Cookies／Login Data，約 149.7 MB／815 檔）、Word 鎖定與暫存檔、`desktop.ini`。上傳 **25 檔／約 147.9 MB**。
- **大型檔案**：保留 3 份安裝程式（1.7.1 約 40.29 MB；1.8.0 兩份 SHA256 相同，各 40.64 MB）。單檔皆低於 GitHub 100 MB 硬上限，故未使用 Git LFS。
- **授權**：本機無 Git／gh，改用 MinGit 可攜版＋GitHub Device Flow；詳見 [docs/PUSH-RECORD.md](docs/PUSH-RECORD.md)。
- **免責**：`.exe` 為課堂用官方安裝檔，僅供教學參考；安裝前請自行確認來源與授權。

---

## 8. 文件索引

| 文件 | 說明 |
| --- | --- |
| [README.md](README.md) | 本頁：總覽、教材索引、硬體工具、版控政策 |
| [docs/COURSE-MAP.md](docs/COURSE-MAP.md) | 逐檔清單、技能矩陣與建議閱讀順序 |
| [docs/REPO-ANALYSIS.md](docs/REPO-ANALYSIS.md) | 專案說明與技術解析（架構、工具鏈、AI 流程、故障案例） |
| [docs/PUSH-RECORD.md](docs/PUSH-RECORD.md) | 推送流程、指令、檢核清單與驗證紀錄 |
| [docs/img/repo-structure.svg](docs/img/repo-structure.svg) | 倉庫結構總覽圖 |
| [docs/img/course-timeline.svg](docs/img/course-timeline.svg) | 課程時間軸 |
| [docs/img/toolchain-flow.svg](docs/img/toolchain-flow.svg) | 開發工具鏈流程圖 |
| [docs/img/edge-ai-pipeline.svg](docs/img/edge-ai-pipeline.svg) | 邊緣 AI 訓練／部署流程圖 |
| [docs/img/board-block.svg](docs/img/board-block.svg) | KIT_PSE84_AI 功能區塊圖 |
| [docs/img/setup-repair-flow.svg](docs/img/setup-repair-flow.svg) | error 991533 修復流程圖 |
| [2026-健行-infineon-edgeAI/README.md](2026-健行-infineon-edgeAI/README.md) | Day1 教材導覽 |
| [Class01-2026-11-22/README.md](Class01-2026-11-22/README.md) | Class 01 導覽 |
| [Class02-2026-11-29/README.md](Class02-2026-11-29/README.md) | Class 02 導覽 |

---

*文件最後更新：2026-11-29（首次建立；25 檔／147.9 MB 入庫，排除 815 檔工作區快取）*
