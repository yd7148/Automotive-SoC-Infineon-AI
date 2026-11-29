# Class 02｜2026-11-22／29 Edge AI 與 GPIO 進階

本資料夾是**第二堂課快照**：延續 Class01 的累積筆記，新增 `@2026-11-29` 段落，內容轉向 Edge AI 流程、VS Code 除錯與 GPIO／按鈕實作。

| 項目 | 內容 |
| --- | --- |
| 直播 | https://youtube.com/live/VLFchBEuYNE?feature=share |
| 講義 | https://drive.google.com/drive/folders/1dpoaYooB9U0INwLrCgST9q8FyuHTuEeo |
| Jetson nano 講義 | https://drive.google.com/drive/folders/1-4GG-kUfrkhAgmqCxYnku2FehVBoBCUW |
| 按鈕教學（HackMD） | https://hackmd.io/@PowenKo/B1vkG5Pxze |

## 檔案導覽

| 路徑 | 說明 |
| --- | --- |
| `Class02-2026-11-22-Automotive-SoC-Infineon A-Notes.docx` | 累積筆記（5.65 MB）：延續 Class01，新增 TFLM、Arduino 37 合一、`Cy_GPIO_Inv` 範例、`GPIO_PRT16`、SW1／LED 腳位說明 |
| `21-Backup/` | 與 Class01 相同的 Launcher 設定快照（4 檔） |
| `ModusToolboxSetupInstaller_1.8.0.1783_windows_x64_signed.exe` | 與 Class01 位元相同的 1.8.0 安裝檔（刻意保留，便於單堂獨立取用） |

## 本堂重點

```mermaid
flowchart LR
    A["Edge AI 觀念<br/>AI MCU / 邊緣運算"] --> B["DEEPCRAFT + TFLM"]
    B --> C["VS Code<br/>Cortex-Debug / clangd"]
    C --> D["GPIO 實作"]
    D --> E["Cy_GPIO_Inv(CYBSP_USER_LED1_PORT, PIN)<br/>Cy_SysLib_Delay(100U)"]
    D --> F["GPIO_PRT16 / 0U<br/>SW1 = P7[0]，1KΩ 下拉"]
    E --> G["LED1~3 閃爍驗證"]
    F --> G
```

> 筆記中的 `aaa`、`OPENCODE DEBUG` 等字樣是授課過程的臨時標記，按原始快照保留，未做清理。

延伸閱讀：[README 第 5 節硬體與工具](../README.md#5-硬體與工具)、[REPO-ANALYSIS 第 4 節 AI 流程](../docs/REPO-ANALYSIS.md#4-邊緣-ai-模型生命週期)。
