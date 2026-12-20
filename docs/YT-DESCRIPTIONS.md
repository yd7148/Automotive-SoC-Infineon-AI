# 每集 YouTube 說明欄對照（YT DESCRIPTIONS）

本檔記錄 **2026-12-20** 把本 repo（[`yd7148/Automotive-SoC-Infineon-AI`](https://github.com/yd7148/Automotive-SoC-Infineon-AI)）每一集的教材連結，回填到每支上課影片 **說明欄** 的作業：自有頻道（留五針）影片直接改說明欄；非自有頻道（Powen Ko 直播）無法改說明欄，改以**留言**方式回覆同一組連結（「說明不夠就用回復」）。每支影片的貼上文字以本檔程式碼區塊為準，執行狀態逐筆回填於第 3 節。

播放清單：[車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng&si=zGzQWEjZ5oE9PWCn)（留五針建立；2026-12-20 RSS 實測公開可播：Class03 班1、Class04 班）。

```mermaid
flowchart TB
    V["8 支可查證影片"] --> OWN["留五針（自有）3 支<br/>改說明欄 description"]
    V --> EXT["Powen Ko 直播 5 支<br/>說明欄無權限 → 留言回覆"]
    OWN --> D1["L5U1AweIKVA Class03 班1"]
    OWN --> D2["zKocrNGLTTI Class03 班"]
    OWN --> D3["-NZW7gCwP8Y Class04 班"]
    EXT --> C1["VLFchBEuYNE day1"]
    EXT --> C2["7Y949APfjII day2"]
    EXT --> C3["kXXhhUJFgtk day3"]
    EXT --> C4["kY3t5c0mj9I day4"]
    EXT --> C5["IHSoea5vZGY day5"]
    D1 --> R["回填狀態至本檔第 3 節<br/>並以 RSS / 頁面複驗"]
    D2 --> R
    D3 --> R
    C1 --> R
    C2 --> R
    C3 --> R
    C4 --> R
    C5 --> R
```

---

## 1. 貼上規則

| 對象 | 方式 | 說明 |
| --- | --- | --- |
| 留五針影片（3 支） | YouTube Studio 改說明欄 | 保留原標題行，後接本集區塊；總長控制在 5,000 字內 |
| Powen Ko 直播（5 支） | 影片留言（回覆） | 首行註明「本集教材整理於 GitHub」，附同一組連結；留意平台可能將含連結留言暫時保留待審 |
| 執行前置 | repo 先推送上線 | 本檔隨 repo 入庫，故 GitHub 連結必然可達，再回填 YT |

## 2. 每集貼上文字

### 2.1 Class 01｜day1 `VLFchBEuYNE`（Powen Ko，留言回覆）

```text
本集（Class01）課程教材已整理於 GitHub：
📁 本集資料夾：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class01-2026-11-22
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：ModusToolbox 1.8.0 安裝、Launcher error 991533 修復、Eclipse mtw / BSP / Blinky
```

### 2.2 Class 02｜day2 `7Y949APfjII`（Powen Ko，留言回覆）

```text
本集（Class02）課程教材已整理於 GitHub：
📁 本集資料夾：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class02-2026-11-29
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：DEEPCRAFT / TFLM 邊緣 AI、VS Code + Cortex-Debug、GPIO LED / SW1 按鈕
```

### 2.3 Class 03｜day3 `kXXhhUJFgtk`（Powen Ko，留言回覆）

```text
本集（Class03）課程教材已整理於 GitHub：
📁 本集資料夾：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class03-2026-12-06
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：ADC / DAC / UART、Autonomous Analog SAR ADC、CH340 外接序列埠
```

### 2.4 Class 03 存檔班1 `L5U1AweIKVA`（留五針，說明欄）

```text
Class03-20261206-車載系統系統晶片Infineon AI 通訊程式班1

📁 本集教材（GitHub）：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class03-2026-12-06
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：ADC / DAC / UART、Autonomous Analog SAR ADC、code/ 六份 RAR 專案與 vs_code_02_led
```

### 2.5 Class 03 存檔班 `zKocrNGLTTI`（留五針，說明欄）

```text
Class03-20261206-車載系統系統晶片Infineon AI 通訊程式班

📁 本集教材（GitHub）：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class03-2026-12-06
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：ADC / DAC / UART、UART 收發程式、與班1 互為同日雙存檔
```

### 2.6 Class 04｜day4 `kY3t5c0mj9I`（Powen Ko，留言回覆）

```text
本集（Class04）課程教材已整理於 GitHub：
📁 本集資料夾：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class04-2026-12-13
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：USB HID 滑鼠 / 錄音、cm33_s→cm33_ns→cm55、WiFi HTTPS、BLE Find Me、server.py
```

### 2.7 Class 04 存檔班 `-NZW7gCwP8Y`（留五針，說明欄）

```text
Class04-20261213-車載系統系統晶片Infineon AI 通訊程式班

📁 本集教材（GitHub）：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class04-2026-12-13
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：USB HID 滑鼠 / 錄音、WiFi Scan / HTTPS Client・Server、BLE Find Me、day4.md 完整筆記
```

### 2.8 Class 05｜day5 `IHSoea5vZGY`（Powen Ko，留言回覆）

```text
本集（Class05）課程教材已整理於 GitHub：
📁 本集資料夾：https://github.com/yd7148/Automotive-SoC-Infineon-AI/tree/main/Class05-2026-12-20
📚 倉庫總覽：https://github.com/yd7148/Automotive-SoC-Infineon-AI
🎬 播放清單：https://www.youtube.com/playlist?list=PLQQS_pMMWPng
🗂️ 講義（Google Drive）：https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo
本集重點：DEEPCRAFT Studio（Kit-25）、TensorFlow Lite for Microcontroller、累積筆記 @2026-12-20-Class05 段落（持續補入中，詳見資料夾 README）
```

---

## 3. 執行狀態（逐筆回填）

| # | 影片 ID | 堂次／頻道 | 方式 | 狀態 | 驗證方式 |
| --- | --- | --- | --- | --- | --- |
| 1 | `VLFchBEuYNE` | Class01 day1／Powen Ko | 留言回覆 | ✅ 已送出（2026-12-20；送出時頁面即時渲染含連結，重新載入後公開頁暫未顯示，疑待頻道主審核） | 送出當下編輯器清空＋頁面含本集連結；重載複驗 0 則留言（見 3.1） |
| 2 | `7Y949APfjII` | Class02 day2／Powen Ko | 留言回覆 | ✅ 已送出（同上） | 同上 |
| 3 | `kXXhhUJFgtk` | Class03 day3／Powen Ko | 留言回覆 | ✅ 已送出（同第 1 列） | 同第 1 列 |
| 4 | `L5U1AweIKVA` | Class03 班1／留五針 | 說明欄 | ✅ 已儲存並公開驗證 | Studio「已儲存」＋watch 頁 `shortDescription` 含 GitHub 區塊 |
| 5 | `zKocrNGLTTI` | Class03 班／留五針 | 說明欄 | ✅ 已儲存並公開驗證 | 同上 |
| 6 | `kY3t5c0mj9I` | Class04 day4／Powen Ko | 留言回覆 | ✅ 已送出（同第 1 列，公開頁暫未顯示） | 同第 1 列 |
| 7 | `-NZW7gCwP8Y` | Class04 班／留五針 | 說明欄 | ✅ 已儲存並公開驗證 | 同第 4 列 |
| 8 | `IHSoea5vZGY` | Class05 day5／Powen Ko | 留言回覆 | ⏳ 待直播結束（頁面為「正在等待開始直播」，尚無留言框） | 直播轉存檔後依 2.8 文案補留言 |

> 前置條件：以留五針頻道所屬 Google 帳號登入 YouTube Studio。非自有頻道（Powen Ko 直播）說明欄無編輯權限，一律以留言回覆執行；留言含連結有可能被平台保留待頻道主審核，此屬平台機制，狀態欄如實記載。

### 3.1 驗證紀錄（2026-12-20 實測）

- **自有 3 支說明欄**：Studio 編輯器填入後按下「儲存」，介面回報「已儲存」且儲存鈕恢復 disabled；隨後以公開 watch 頁解析 `shortDescription` 複驗，3 支皆已含 GitHub 本集資料夾、總覽、播放清單與 Drive 連結（`L5U1AweIKVA`、`zKocrNGLTTI`、`-NZW7gCwP8Y`）。
- **Powen Ko 4 支留言**：送出時編輯器清空、頁面即時渲染出含完整連結的留言（作者：留五針）；惟重新載入後公開頁留言區顯示「0 則留言」、無留言串——與 YouTube 對含連結留言的保留審核機制一致。**不重複送出**（避免重複留言）；待頻道主（Powen Ko）核准後公開頁即可見，或請老師於 Studio 留言管理核准。
- **Class05 `IHSoea5vZGY`**：頁面狀態為 upcoming（「正在等待 Powen Ko 開始直播」），無留言框，無法留言；待直播結束轉回放後，依 2.8 文案在本頁補上留言。
- 每集文案長度 386–433 字，遠低於說明欄 5,000 字與留言上限，無截斷問題。

---

*建立：2026-12-20。資料來源：播放清單 RSS（`PLQQS_pMMWPng`，2 部公開可播）、YouTube oEmbed 與 watch 頁面解析、課程 DOCX／Markdown 筆記。*
