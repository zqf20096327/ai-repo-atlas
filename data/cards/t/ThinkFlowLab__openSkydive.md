# ThinkFlowLab/openSkydive

⭐ 512 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面 agent：语音/文本/MCP 操控电脑，任意模型**

面向 macOS、Windows 和 Linux 的免费桌面 agent：用户说出或输入任务，agent 通过点击和键入操作本机应用完成。模型可自由选择，包括通过 Ollama 或 LM Studio 运行的本地模型；Claude Code、Codex、Cursor 等 MCP 客户端也可驱动它。提供各平台安装包与 SHA256 校验，macOS 需授予辅助功能与屏幕录制权限，Linux 要求 X11 会话。定位为 OpenAI Skydive 的开源替代。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持云模型、本地模型（Ollama/LM Studio）与无模型的 Demo 模式
- MCP server 使 Claude Code、Codex、Cursor 等客户端可驱动桌面操作
- 内置 --doctor 命令做安装与权限自检
- 语音控制（Gemini/GPT Realtime）与本地语音模型可选

## 适用场景

- 用自然语言或语音让 agent 代为操作桌面应用完成任务
- 本地运行模型，避免屏幕内容发送到云端
- 让 MCP 客户端把桌面操作作为工具调用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L8: and types through your apps to do it. Use any model, including one that runs on your own computer with Ollama
> L9: or LM Studio. Claude Code, Codex, Cursor and other MCP clients can drive it too.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 13 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 562
    line [12, 91, 126, 142, 166, 214, 244, 277, 326, 370, 412, 437, 512]
```

2026-12-17 12 → 2026-12-30 512（+500）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5291f2550c59` · [字段定义](../../DATASET.md)*
