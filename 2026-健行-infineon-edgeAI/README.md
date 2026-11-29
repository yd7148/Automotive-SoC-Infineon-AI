# 2026 健行｜Infineon Edge AI（Day1）

本資料夾是**健行科大場次的第一天教材**：先認識 PSoC™ Edge E84 AI Kit，再處理 Win11 環境前置與 ModusToolbox™ 安裝。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/VLFchBEuYNE?feature=share |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| 板卡介紹（HackMD） | https://hackmd.io/@PowenKo/S143m0JJQxx |
| MTB 安裝（HackMD） | https://hackmd.io/@PowenKo/rySlo0ykml |
| VS Code 安裝（HackMD） | https://hackmd.io/@PowenKo/B1Ohs0yyXe |

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `day1/day1.docx` | 當日筆記：直播／問卷／講義連結、MTB 下載位置、Launcher 異常檔案處理、MobaXterm、VS Code 與 Cortex-Debug／clangd |
| `day1/KIT_PSE84_AI quick start guide.pdf` | 板卡快速上手 |
| `day1/KIT_PSE84_AI user guide.pdf` | 板卡完整使用者指南（硬體區塊、KitProg3、感測器、介面） |
| `00-軟體/ModusToolboxSetupInstaller_1.7.1.1738_windows_x64_signed.exe` | ModusToolbox 1.7.1 安裝檔（40.29 MB） |
| `關閉Win11智慧型應用程式管理/0.png` ～ `4.png` | Win11 隱私／智慧型應用程式設定的操作截圖 |
| `FFD51C87BB76C6F8D30F6E1D67AAF1431F8D8444.jpg` | 議程／板卡照片 |

## 建議順序

```mermaid
flowchart LR
    A["day1.docx<br/>取得所有連結"] --> B["user guide.pdf<br/>認識板卡"]
    B --> C["quick start guide.pdf<br/>第一次上電"]
    C --> D["關閉Win11.../0~4.png<br/>完成系統前置"]
    D --> E["安裝 MTB 1.7.1"]
    E --> F["VS Code + Cortex-Debug + clangd"]
```

> 環境建置後續請接 [Class01](../Class01-2026-11-22/README.md)。
