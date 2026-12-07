# 0pen-Sourcer/Hearth

⭐ 38 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/0pen-Sourcer/Hearth) · [官网](https://inglen.app) · 个人维护

**运行在自己 PC 上的个人 AI 助手应用：语音、记忆、桌面操作与多 agent 协作**

面向 Windows 的本地个人助手应用，MIT 许可、无需账号。它读取和写入文件（PDF/Word/Excel 等）、运行 PowerShell、驱动真实浏览器窗口、操作桌面并截图识图，内置 faster-whisper 语音识别与 Kokoro 语音合成。'大脑'可在本地 llama.cpp 服务器、LM Studio、Ollama、vLLM、各家云 API 或 Claude Code/Codex/Cursor 订阅之间切换；大任务交给多个 helper 在 Team room 中并行，另有 markdown 文件形式的记忆、Agent Skills 格式技能、手机消息通道与三级权限审批机制。macOS 与 Linux 需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地与云大脑可对话中途一键切换，兼容 OpenAI 协议接口
- 多 helper 并行团队协作，git 仓库副本隔离改动
- Ask/Auto-edit/Auto 三级审批与文件快照 /undo 撤销
- 本地语音识别与合成，断句打断与回声消除

## 适用场景

- 让助手帮我整理文件、读 PDF、修复测试
- 派出多个 coding agent 同时分工干活并逐步审批
- 在只有扬声器的电脑上用语音与助手对话
- 通过 Telegram/Discord/WhatsApp 远程指挥家里的 PC

## 场景标签

`AI 助手` `多智能体` `GUI 自动化` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Your own assistant, running on your own PC.
> L50: A model on this PC through the built-in llama.cpp server, LM Studio, Ollama, vLLM or anything OpenAI-compatible. A 
> L70: A switch beside the send box decides what runs without asking. **Ask** checks before anything acts on your machine.

## 星数曲线

```mermaid
xychart-beta
    title "0pen-Sourcer/Hearth 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-20", "2026-11-30", "2026-12-07"]
    y-axis "stars" 31 --> 39
    line [32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-07 32 → 2026-12-07 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `09a4f7cddc01` · [字段定义](../../DATASET.md)*
