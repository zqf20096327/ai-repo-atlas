# DevadathanBijunath/sarathi

⭐ 3 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/DevadathanBijunath/sarathi) · 个人维护

**Mac/Windows 桌面语音助手：本地运行，用日常语句执行操作**

驻留在屏幕底部的桌面助手，Mac/Windows/Android 可互联协作。用户用自然语言触发待办、提醒、定时器、打开应用与网页、系统设置、截图、屏幕读取与摘要等操作，支持语音唤醒「Hey Sarathi」与离线语音识别，可学习用户自定义指令。设备间通过 Tailscale 或家庭 Wi-Fi 点对点加密通信，无服务器。Pilot 模式可代用户点击应用按钮，敏感操作（发送/支付/删除）需用户确认。核心在本地运行，复杂任务可自选接入在线模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音唤醒、语音识别与回复均在本地计算机运行
- Pilot 模式自动识别并点击应用内按钮，危险操作前询问
- 多设备点对点互联，无服务器、无密码
- 可学习用户自定义短语并复现对应操作

## 适用场景

- 用一句话添加待办、设提醒、开计时器
- 语音控制打开应用、搜索网页、调整系统设置
- 让助手代为点击应用按钮完成多步操作
- Mac、Windows 与 Android 之间互相远程执行指令

## 场景标签

`语音 Agent` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A tiny genie that lives at the bottom of your screen.** Tell it what you need in plain words, and it does it. For 
> L17: Press **Control-Option-C** on a Mac, or **Ctrl+Alt+C** on Windows, and type:
> L44: |`what's on my screen`, `summarize my clipboard`|reads the words and explains them, on your computer|
> L69: Get the voice in the **Setup** tab on a Mac (123 MB) or the **AI** tab on Windows (232 MB). It all runs on your com

## 星数曲线

```mermaid
xychart-beta
    title "DevadathanBijunath/sarathi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9a89a95c2ac1` · [字段定义](../../DATASET.md)*
