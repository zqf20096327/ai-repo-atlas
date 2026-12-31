# ThinkInAIXYZ/deepchat

⭐ 6,468 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的开源 AI Agent 桌面客户端，统一接入多模型**

基于 Electron 的跨平台 AI Agent 桌面客户端，将会话、工具、Skills、ACP Agent 与长时运行会话整合在一个桌面应用中。会话遵循 Tape.systems 理念，记录可恢复、可追溯的工作历史与 token 预算。支持 MCP（Resources/Prompts/Tools、多传输方式）、可安装的 Skills（兼容 Agent Skills 规范，可与 Claude Code、Cursor 等工具互导入）、ACP Agent 集成，以及通过 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话。Windows/macOS/Linux 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型统一管理：数十家云 LLM 提供商与本地 Ollama 一应用接入
- MCP 全支持：StreamableHTTP/SSE/Stdio 传输、inMemory 服务、DeepLink 一键安装
- Skills 可从文件夹/ZIP/URL 安装，兼容 Agent Skills 标准并跨工具导入导出
- 消息应用远程控制：绑定会话、切换模型、应答交互、查看状态

## 适用场景

- 在一个桌面应用里管理多个云端模型和本地 Ollama 模型的日常对话
- 通过 Telegram/飞书/QQBot 等在离开电脑时继续控制 AI 会话
- 为对话安装可复用 Skills 完成代码审查、文档、Office/PDF 等任务
- 接入 ACP 兼容的编码与任务 Agent 并在模型选择器中直接调用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 6412 --> 6474
    line [6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446, 6450, 6454, 6457, 6458, 6462, 6464, 6466, 6469, 6468]
```

2026-12-02 6,417 → 2026-12-31 6,468（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `f5c6e609f48d` · [字段定义](../../DATASET.md)*
