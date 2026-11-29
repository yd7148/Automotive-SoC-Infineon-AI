# 教材地圖（COURSE MAP）

本檔是 [README.md](../README.md) 的逐檔索引：列出上傳的 25 個檔案、用途、建議閱讀順序與技能矩陣。

---

## 1. 檔案總表

### 1.1 `2026-健行-infineon-edgeAI/`（10 檔／56.7 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `day1/day1.docx` | 1.93 MB | 筆記 | 直播／講義／HackMD 連結、MTB 下載位置、VS Code 與 MobaXterm 安裝、Launcher 異常處理 |
| `day1/KIT_PSE84_AI quick start guide.pdf` | 4.61 MB | 手冊 | 板卡快速上手、接線與第一次燒錄 |
| `day1/KIT_PSE84_AI user guide.pdf` | 9.08 MB | 手冊 | 完整硬體架構、KitProg3、感測器與介面說明 |
| `00-軟體/ModusToolboxSetupInstaller_1.7.1.1738_windows_x64_signed.exe` | 40.29 MB | 安裝檔 | ModusToolbox 1.7.1 安裝程式 |
| `關閉Win11智慧型應用程式管理/0.png` ～ `4.png` | 0.07～0.28 MB | 截圖 | Win11 隱私／智慧型應用程式設定操作步驟 |
| `FFD51C87BB76C6F8D30F6E1D67AAF1431F8D8444.jpg` | 0.16 MB | 圖片 | 課程議程／板卡照片 |

### 1.2 `Class01-2026-11-22/`（8 檔／44.5 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `Class01-2026-11-21-Automotive-SoC-Infineon A-Notes.docx` | 3.60 MB | 筆記 | 累積授課筆記：PTE 產品頁、DEEPCRAFT、TFLM、error 991533 修復紀實、Blinky macro、板卡文件連結 |
| `Day1-2026-11-21.docx` | 0.06 MB | 筆記 | 當日基礎連結：直播、問卷、講義雲端、短網址 |
| `Agenda-FFD51C87....jpg` | 0.16 MB | 圖片 | 課程議程圖 |
| `21-Backup/launcher.conf` | <0.01 MB | 設定備份 | Launcher Service 設定（通訊埠 60000、線上檢查網址） |
| `21-Backup/oauth-login.settings.json` | <0.01 MB | 設定備份 | Infineon SSO OAuth 端點設定（**不含 token**） |
| `21-Backup/update-metadata.json` | <0.01 MB | 設定備份 | 更新的中繼資料 |
| `21-Backup/新文字文件.txt` | <0.01 MB | 筆記 | 本機資源路徑備註 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB | 安裝檔 | ModusToolbox 1.8.0 安裝程式（SHA256 前 16 碼 `D9D9E752EC82A563`） |

### 1.3 `Class02-2026-11-29/`（6 檔／46.3 MB）

| 檔案 | 大小 | 類型 | 用途 |
| --- | --- | --- | --- |
| `Class02-2026-11-22-Automotive-SoC-Infineon A-Notes.docx` | 5.65 MB | 筆記 | 延續 Class01，新增 `@2026-11-29` 段落：講義位置、Jetson nano 講義、`Cy_GPIO_Inv` 範例、GPIO_PRT16、SW1／LED 腳位 |
| `21-Backup/*`（4 檔） | <0.01 MB | 設定備份 | 同 Class01 的 Launcher 設定快照 |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 40.64 MB | 安裝檔 | 與 Class01 那份位元完全相同（重複快照，刻意保留） |

### 1.4 根目錄

| 檔案 | 大小 | 用途 |
| --- | --- | --- |
| `image.png` | 0.48 MB | 課程／板卡圖片 |
| `README.md`、`docs/*`、`各資料夾/README.md` | — | 本 repo 的說明、地圖、解析與推送紀錄 |
| `.gitignore` | — | 排除工作區快取與暫存檔 |

---

## 2. 技能矩陣

| 技能 | 健行 Day1 | Class 01 | Class 02 | 對應教材 |
| --- | :---: | :---: | :---: | --- |
| 車用 MCU／Edge AI 概論 | ● | ● | ● | 兩份筆記、product page 連結 |
| 板卡硬體認識 | ● | | | `KIT_PSE84_AI user guide.pdf` |
| Win11 環境前置 | ● | | | `關閉Win11智慧型應用程式管理/` |
| ModusToolbox 安裝 | ● | ● | | 1.7.1／1.8.0 安裝檔 |
| Launcher 故障修復 | ● | ● | | `day1.docx`、Class01 筆記、`21-Backup/` |
| Eclipse `mtw`／BSP | | ● | | Class01 筆記（`BLINKY_LED_DELAY_MSEC`） |
| VS Code／Cortex-Debug／clangd | ● | | ● | `day1.docx`、Class02 筆記 |
| DEEPCRAFT／AI Hub | | ● | ● | 兩份筆記 |
| TensorFlow Lite Micro | | ● | ● | 兩份筆記 |
| GPIO／按鈕／LED 實作 | | | ● | Class02 筆記（`Cy_GPIO_Inv`） |
| 資料收集規範（每類 ≥200 筆） | | ● | | Class01 筆記 |

---

## 3. 建議閱讀順序

```mermaid
flowchart TB
    A["1. README.md<br/>掌握全貌與版控政策"] --> B["2. 2026-健行/day1<br/>day1.docx + 兩份 PDF"]
    B --> C["3. 關閉Win11.../0~4.png<br/>完成環境前置"]
    C --> D["4. Class01 筆記<br/>MTB 1.8.0 + 991533 修復"]
    D --> E["5. docs/REPO-ANALYSIS.md<br/>技術解析與架構"]
    E --> F["6. Class02 筆記<br/>Edge AI + GPIO"]
    F --> G["7. docs/PUSH-RECORD.md<br/>版控與驗證紀錄"]
```

---

## 4. 排除清單（不在 repo 內）

| 項目 | 數量 | 大小 | 原因 |
| --- | --- | --- | --- |
| `**/.metadata/`（Eclipse + EBWebView） | 約 800 檔 | 約 148 MB | 瀏覽器 Cookies、Login Data、GPU/Shader 快取、DRM DLL；含個資且非教材 |
| `~$*.docx`、`~WRL*.tmp`、`*.tmp` | 2 檔 | 約 5.2 MB | Word 鎖定／損毀暫存檔 |
| `desktop.ini` | 1 檔 | <1 KB | Windows 資料夾中繼資料檔 |

> 完整排除規則見 [../.gitignore](../.gitignore)，政策說明見 [README 第 7 節](../README.md#7-版控与档案政策)。
