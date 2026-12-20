# 上課影片索引（VIDEO INDEX）

本檔把 [`PLQQS_pMMWPng｜車載系統系統晶片Infineon AI 通訊程式`](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) 播放清單，以及筆記中記錄的每日直播，逐一對應到本 repo 的資料夾。體例延續 [`yd7148/INDUSTRY-4.0`](https://github.com/yd7148/INDUSTRY-4.0) 的「每堂課附影片連結」。

[![影片與資料夾對應](img/video-map.svg)](img/video-map.svg)

> **可用狀態（2026-12-20 RSS 實測）**：播放清單公開 RSS（`feeds/videos.xml?playlist_id=PLQQS_pMMWPng`）目前回傳 2 部公開可播存檔——`L5U1AweIKVA`（Class03 班1）與 `-NZW7gCwP8Y`（Class04 班，2026-12-13 發布）。12-06 頁面曾顯示「3 部影片・已隱藏 2 部無法播放」；`zKocrNGLTTI`（Class03 班）影片本身仍公開可達，但已不在目前 RSS 清單中。其餘直播標題由 oEmbed／watch 頁與授課筆記交叉查證（含 Class05 `IHSoea5vZGY`，`202611220-infineon-day5`，Powen Ko）。

---

## 1. 影片總表

| # | 影片 ID | 標題（原始存檔標題） | 日期 | 作者／頻道 | 對應資料夾 | 狀態 |
|:--:| --- | --- | --- | --- | --- | --- |
| 1 | [`VLFchBEuYNE`](https://www.youtube.com/watch?v=VLFchBEuYNE) | `20261122-infineon-day1` | 2026-11-22 | Powen Ko（柯博文老師） | [`Class01-2026-11-22/`](../Class01-2026-11-22/README.md) | 直播（筆記記錄） |
| 2 | [`7Y949APfjII`](https://www.youtube.com/watch?v=7Y949APfjII) | `20261129-infineon-day2` | 2026-11-29 | Powen Ko（柯博文老師） | [`Class02-2026-11-29/`](../Class02-2026-11-29/README.md) | 直播（筆記記錄） |
| 3 | [`kXXhhUJFgtk`](https://www.youtube.com/watch?v=kXXhhUJFgtk) | `202611206-infineon-day3`（標題原文如此） | 2026-12-06 | Powen Ko（柯博文老師） | [`Class03-2026-12-06/`](../Class03-2026-12-06/README.md) | 直播（筆記記錄） |
| 4 | [`L5U1AweIKVA`](https://www.youtube.com/watch?v=L5U1AweIKVA) | `Class03-20261206-車載系統系統晶片Infineon AI 通訊程式班1` | 2026-12-06 | 留五針 | [`Class03-2026-12-06/`](../Class03-2026-12-06/README.md) | ✅ 播放清單中唯一可播放 |
| 5 | [`zKocrNGLTTI`](https://www.youtube.com/watch?v=zKocrNGLTTI) | `Class03-20261206-車載系統系統晶片Infineon AI 通訊程式班` | 2026-12-06 | 留五針 | [`Class03-2026-12-06/`](../Class03-2026-12-06/README.md) | 同日存檔（公開可達；12-20 RSS 未列） |
| 6 | [`kY3t5c0mj9I`](https://www.youtube.com/watch?v=kY3t5c0mj9I) | `202611213-infineon-day4`（oEmbed 原文） | 2026-12-13 | Powen Ko（柯博文老師） | [`Class04-2026-12-13/`](../Class04-2026-12-13/README.md) | 直播（筆記＋oEmbed 驗證） |
| 7 | [`-NZW7gCwP8Y`](https://www.youtube.com/watch?v=-NZW7gCwP8Y) | `Class04-20261213-車載系統系統晶片Infineon AI 通訊程式班` | 2026-12-13 | 留五針 | [`Class04-2026-12-13/`](../Class04-2026-12-13/README.md) | ✅ 播放清單 RSS 可播（12-20 新增） |
| 8 | [`IHSoea5vZGY`](https://www.youtube.com/watch?v=IHSoea5vZGY) | `202611220-infineon-day5` | 2026-12-20 | Powen Ko（柯博文老師） | [`Class05-2026-12-20/`](../Class05-2026-12-20/README.md) | 直播（筆記＋oEmbed／watch 頁驗證） |

| 播放清單 | 建立者 | 影片數 | 可播放 | 影片 | 說明 |
| --- | --- | :---: | :---: | --- | --- |
| [`PLQQS_pMMWPng`](https://www.youtube.com/playlist?list=PLQQS_pMMWPng) | 留五針 | RSS 實測 2（2026-12-20）；頁面歷史顯示含無法播放隱藏項 | 2 | [`L5U1AweIKVA`](https://www.youtube.com/watch?v=L5U1AweIKVA)、[`-NZW7gCwP8Y`](https://www.youtube.com/watch?v=-NZW7gCwP8Y) | RSS 僅列公開可播項目；無法播放項目頁面已隱藏，ID 以筆記保留 |

---

## 2. 依堂次對應

```mermaid
flowchart LR
    PL["播放清單 PLQQS_pMMWPng<br/>3 部・1 部可播放"] --> C1["Class01-2026-11-22<br/>VLFchBEuYNE<br/>20261122-infineon-day1"]
    PL --> C2["Class02-2026-11-29<br/>7Y949APfjII<br/>20261129-infineon-day2"]
    PL --> C3["Class03-2026-12-06<br/>kXXhhUJFgtk / L5U1AweIKVA / zKocrNGLTTI"]
    LIVE["每日直播（筆記記錄）"] --> C4["Class04-2026-12-13<br/>kY3t5c0mj9I<br/>202611213-infineon-day4"]
    LIVE --> C5["Class05-2026-12-20<br/>IHSoea5vZGY<br/>202611220-infineon-day5"]
    PL --> C4A["Class04 存檔 -NZW7gCwP8Y<br/>留五針（RSS 可播）"]
    C2 --> CODE["code/<br/>GPIO 與 Hello World 程式"]
    C3 --> CODE
    C1 --> DOC["docs/<br/>REPO-ANALYSIS / COURSE-MAP"]
    C2 --> DOC
    C3 --> DOC
    C4 --> DOC
    C5 --> DOC
    C4A --> DOC
```

### 2.1 Class 01｜2026-11-21／22

| 影片 | 標題 | 本堂對應教材 |
| --- | --- | --- |
| [VLFchBEuYNE](https://www.youtube.com/watch?v=VLFchBEuYNE) | `20261122-infineon-day1` | `day1.md`、`day1/day1.docx`、MTB 1.8.0 安裝、991533 修復 |

### 2.2 Class 02｜2026-11-22／29

| 影片 | 標題 | 本堂對應教材 |
| --- | --- | --- |
| [7Y949APfjII](https://www.youtube.com/watch?v=7Y949APfjII) | `20261129-infineon-day2` | `day2.md`、`day2/day2.docx`、DEEPCRAFT／TFLM、GPIO／SW1 |

### 2.3 Class 03｜2026-12-06

| 影片 | 標題 | 本堂對應教材 |
| --- | --- | --- |
| [kXXhhUJFgtk](https://www.youtube.com/watch?v=kXXhhUJFgtk) | `202611206-infineon-day3` | `Class03-2026-12-06.docx` 的 `@Class03-2026-12-06` 段落 |
| [L5U1AweIKVA](https://www.youtube.com/watch?v=L5U1AweIKVA) | `Class03-20261206-...班1`（留五針，清單可播放） | 同日課堂錄影，UART 待辦與程式封存 |
| [zKocrNGLTTI](https://www.youtube.com/watch?v=zKocrNGLTTI) | `Class03-20261206-...班`（留五針） | 同日另一段存檔 |

### 2.3bis Class 04｜2026-12-13

| 影片 | 標題 | 本堂對應教材 |
| --- | --- | --- |
| [kY3t5c0mj9I](https://www.youtube.com/watch?v=kY3t5c0mj9I) | `202611213-infineon-day4` | `Class04-2026-12-13.docx` 的 `@2026-12-13-Class04` 段落：Kit-17 USB HID 滑鼠 1、Kit-18 USB HID 錄音、cm33_s → cm33_ns → cm55 執行順序 |
| [-NZW7gCwP8Y](https://www.youtube.com/watch?v=-NZW7gCwP8Y) | `Class04-20261213-...班`（留五針，RSS 可播） | 同日課堂存檔；下午 WiFi／HTTPS、BLE Find Me 與 `day4.md` 對照 |

### 2.3ter Class 05｜2026-12-20

| 影片 | 標題 | 本堂對應教材 |
| --- | --- | --- |
| [IHSoea5vZGY](https://www.youtube.com/watch?v=IHSoea5vZGY) | `202611220-infineon-day5` | `Class05-2026-12-20.docx` 的 `@2026-12-20-Class05` 章首（主題待課後筆記補齊） |

### 2.4 `code/`

`code/` 內六份 RAR 與 `vs_code_02_led/` 直接對應 Class 02／03 的 GPIO 實作，影片 [7Y949APfjII](https://www.youtube.com/watch?v=7Y949APfjII) 與 [L5U1AweIKVA](https://www.youtube.com/watch?v=L5U1AweIKVA) 可作為程式碼講解的對照。

---

## 3. 查證方式

| 項目 | 方法 | 結果 |
| --- | --- | --- |
| 播放清單影片數 | 瀏覽器頁面（2026-12-06）＋ RSS（2026-12-20 複驗） | 頁面曾顯示 3 部含無法播放隱藏項；RSS 現回傳 2 部公開可播 |
| 播放清單可播放影片 | `https://www.youtube.com/feeds/videos.xml?playlist_id=PLQQS_pMMWPng` | `L5U1AweIKVA`（Class03 班1）、`-NZW7gCwP8Y`（Class04 班，2026-12-13 發布） |
| 影片標題與作者 | `https://www.youtube.com/oembed?url=...&format=json`、watch 頁 `ownerChannelName` | 8 支影片標題、作者皆驗證成功（`IHSoea5vZGY` oEmbed 僅回 embed 標題字串，作者以 watch 頁補驗為 Powen Ko，2026-12-20 實測） |
| 每日直播 ID | `Class01/day1.md`、`Class02/day2.md`、`Class03-2026-12-06.docx`、`Class04-2026-12-13.docx`、`Class05-2026-12-20.docx` | `VLFchBEuYNE`、`7Y949APfjII`、`kXXhhUJFgtk`、`kY3t5c0mj9I`、`IHSoea5vZGY` |
| YT 說明欄回填 | [YT-DESCRIPTIONS.md](YT-DESCRIPTIONS.md) | 自有 3 支改說明欄、Powen Ko 5 支以留言回覆，狀態逐筆回填該檔第 3 節 |

> 若日後無法播放的影片恢復，只要更新本表與各資料夾 README 的狀態欄即可，影片 ID 不需變動。

---

## 4. 文件索引

| 文件 | 說明 |
| --- | --- |
| [README.md](../README.md) | 總覽與播放清單連結 |
| [COURSE-MAP.md](COURSE-MAP.md) | 教材逐檔清單 |
| [REPO-ANALYSIS.md](REPO-ANALYSIS.md) | 技術解析 |
| [PUSH-RECORD.md](PUSH-RECORD.md) | 推送與驗證紀錄 |
| [VIDEO-INDEX.md](VIDEO-INDEX.md) | 本頁：影片與資料夾對應 |
| [YT-DESCRIPTIONS.md](YT-DESCRIPTIONS.md) | 每集 YT 說明欄／留言文案與回填狀態 |
| [img/video-map.svg](img/video-map.svg) | 影片對應圖 |

---

*建立：2026-12-06；2026-12-13 新增 Class04 列；2026-12-20 新增 Class04 存檔與 Class05 列，並以 RSS 複驗播放清單狀態。資料來源：播放清單 `PLQQS_pMMWPng`（RSS／頁面）、YouTube oEmbed 與 watch 頁、課程 DOCX／Markdown 筆記。*
