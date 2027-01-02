# priyanshusta/ZEHEN

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/priyanshusta/ZEHEN) · [官网](https://priyanshusta.github.io/ZEHEN/) · 个人维护

**Windows 语音控制桌面 AI agent，声控完成 PC 操作**

面向 Windows 10/11 终端用户的桌面 AI agent：以 "Hey Zehen" 唤醒后，通过本地 Moonshine/Whisper 听写、设备端 OCR 与屏幕截图感知屏幕，经 Windows UI Automation 与 PowerShell 规划多步操作（最多 8 轮），用离线 Kokoro 82M 语音回复。支持接入已有 Claude/Antigravity 桌面应用，或作为 MCP 服务器让 Claude、Codex、Cursor 等 47 个工具操作 PC；另有基于 MediaPipe 的摄像头手势虚拟鼠标。可完全离线（Qwen3 1.7B via llama.cpp）。AGPL-3.0，单文件 zehen.py，提供一键安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线唤醒词 + 本地语音识别（Moonshine 约 0.1s，Hindi 走 Whisper）
- MCP 服务器模式：Claude/Codex/Cursor/VS Code 可用其 47 个 PC 工具
- MediaPipe 双手 21 点手势虚拟鼠标（One Euro 平滑）
- 离线 Kokoro 82M 神经 TTS，支持英语/印地语/Hinglish

## 适用场景

- 动口让 AI 帮我填表格、发邮件、打开应用
- 不用手碰鼠标，用摄像头手势操控光标
- 让 Claude 或 Cursor 直接在我电脑上执行任务

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **The free, open-source J.A.R.V.I.S. for Windows 10 and 11. ZEHEN is not just a voice assistant: it is a J.A.R.V.I.S
> L42: **ZEHEN** is a free, open-source **J.A.R.V.I.S. / Iron Man–inspired AI agent that runs your whole Windows 10 or Win
> L44: Say **"Hey Zehen"** (or a wake name you choose, like "Hey Jarvis") and the voice agent takes over: **seeing the win

## 星数曲线

```mermaid
xychart-beta
    title "priyanshusta/ZEHEN 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-19", "2026-12-20", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 16
    line [8, 10, 11, 13, 14, 15, 15]
```

2026-11-27 8 → 2027-01-02 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a9c54fa0a144` · [字段定义](../../DATASET.md)*
