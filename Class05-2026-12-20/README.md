# Class 05｜2026-12-20 第五堂課（累積筆記延續中）

本資料夾是**第五堂課快照（上課當日）**。沿用 Class03／04 的累積筆記模式：`Class05-2026-12-20.docx` 是 Class04 筆記的完整超集（段落 559 → 572 段，經 DOCX XML 逐段比對，**只有新增、沒有刪除**），末段以 `@2026-12-20-Class05` 標記當日章節——除直播與講義連結外，已開始記錄 **DEEPCRAFT™ Studio（Kit-25）**；完整主題將隨課堂進度補入筆記與 `day5.md`。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/IHSoea5vZGY?feature=share |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo?usp=sharing |
| 短網址 | http://www.powenko.com/?c=VFDLGi |
| 播放清單 | [車載系統系統晶片Infineon AI 通訊程式（PLQQS_pMMWPng）](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) |
| Kit-25 DEEPCRAFT™ Studio（202612/20） | [HackMD B1XLy3EZXe](https://hackmd.io/@PowenKo/B1XLy3EZXe) · [DEEPCRAFT Studio 下載](https://softwaretools.infineon.com/assets/com.ifx.tb.tool.deepcraftstudio) |

## 上課影片

| 影片 | 原始標題 | 作者 | 說明 |
| --- | --- | --- | --- |
| [▶ IHSoea5vZGY](https://www.youtube.com/watch?v=IHSoea5vZGY) | `202611220-infineon-day5` | Powen Ko（柯博文老師） | 本堂直播（日後以同一連結回看錄影存檔），對應累積筆記的 `@2026-12-20-Class05` 段落 |

> 完整索引與查證方式見 [`docs/VIDEO-INDEX.md`](../docs/VIDEO-INDEX.md)；每集在本 repo 的對應說明見 [`docs/YT-DESCRIPTIONS.md`](../docs/YT-DESCRIPTIONS.md)。

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `Class05-2026-12-20.docx` | 累積筆記（8.07 MB，SHA256 前 16 碼 `53EB569A0BD453E2`，12-20 09:32 存檔）：前段完整沿用 Class01～04（含 Class04 下午新增的 Kit-19 WiFi scan、Kit-20 BLE Find me、HTTPS Client／Server 與 Python Flask server.py 段落）；`@2026-12-20-Class05` 起記錄本堂直播 `IHSoea5vZGY`、講義 Drive、短網址，並已開始記錄今日主題 DEEPCRAFT Studio（Infineon deepcraft tools、TensorFlow Lite for Microcontroller、Kit-25 HackMD 與官方下載連結），課堂進行中 |
| `README.md` | 本頁 |
| `~$ass05-2026-12-20.docx` | Word 鎖定檔（編輯中），依 `.gitignore` 的 `~$*` 排除，未上傳 |

> 本資料夾的 README 先前誤植為 Class04 內容（自 Class04 資料夾複製時的殘留），已於本次整理更正。本堂**沒有**新增 ModusToolbox 安裝檔或 `21-Backup/` 快照，環境沿用 1.8.0；今日主題內容將於課後補入本筆記（屆時再新增 `day5.md` 並同步更新本頁與 [docs/COURSE-MAP.md](../docs/COURSE-MAP.md)）。

## 本堂目前重點

```mermaid
flowchart TB
    A["累積筆記超集<br/>Class01～04 全部內容<br/>559 段"] --> B["@2026-12-20-Class05<br/>本堂章節（新增 13 段）"]
    B --> C["直播 IHSoea5vZGY<br/>202611220-infineon-day5<br/>Powen Ko"]
    B --> D["講義 Drive / 短網址<br/>（與前四堂同一資料夾）"]
    B --> E["今日主題：DEEPCRAFT Studio<br/>Kit-25 · TFLM<br/>課堂進行中，持續補入"]
    E -.課後補齊.-> F["day5.md + 本 README 更新"]
    C --> F
```

[![課程時間軸](../docs/img/course-timeline.svg)](../docs/img/course-timeline.svg)

> 承接 Class04 下午的 WiFi／BLE／HTTPS 脈絡（Kit-19 wifi scan、Kit-20 BLE Find me、Wi-Fi HTTPS Client／Server、`server.py` 本地伺服器），第五堂已開始回到 **Edge AI 工具面：DEEPCRAFT Studio（Kit-25）與 TensorFlow Lite for Microcontroller**（對照 Class02 的 DEEPCRAFT／TFLM 觀念章）；本頁依累積筆記最新存檔如實記錄進度，今日完整內容以課後筆記與 `day5.md` 為準。

延伸閱讀：[README 第 3 節教材索引](../README.md#3-教材索引)、[REPO-ANALYSIS 第 6.5 節 WiFi／BLE／HTTPS](../docs/REPO-ANALYSIS.md#65-wifi--ble--httpsclass04-後半)、[Class04 導覽](../Class04-2026-12-13/README.md)。
