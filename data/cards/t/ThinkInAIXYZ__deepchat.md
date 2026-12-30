# ThinkInAIXYZ/deepchat

⭐ 6,469 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的开源 AI Agent 桌面客户端，聚合模型、工具与消息远程控制**

基于 Electron 的跨平台桌面应用（Windows/macOS/Linux），定位为本地优先的 AI Agent 客户端：在单应用内管理云 API 与本地 Ollama 模型，支持 MCP 服务、可安装的 Skills、ACP agent 集成，以及从 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话。会话遵循 Tape.systems 理念，保留可恢复、可追溯的工作历史与 token 预算查看。通过 GitHub Releases、官网或 Homebrew 分发，采用 Apache License 2.0。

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

- MCP 全支持：Resources/Prompts/Tools、多传输方式与 inMemory 服务
- Skills 可从文件夹/ZIP/URL 安装，与 Claude Code、Codex、Cursor 等工具互导
- ACP agent 作为一等条目出现在模型选择器中
- 消息应用远程控制：绑定会话、切换模型、停止生成、应答权限提示

## 适用场景

- 在一个桌面应用里同时使用云端模型 API 和本地 Ollama 模型
- 通过 Telegram/飞书/QQ 等消息应用远程操控桌面上的 AI 会话
- 为编程、文档、PPT/PDF 处理等任务安装和启用领域 Skills
- 需要保留、恢复和检查长时 agent 会话历史的工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L89: - 🤖 **Local-First Agent Desktop Client**

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 6408 --> 6474
    line [6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442, 6440, 6442, 6445, 6446, 6450, 6454, 6457, 6458, 6462, 6464, 6466, 6469]
```

2026-12-01 6,413 → 2026-12-30 6,469（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e42a4cffd930` · [字段定义](../../DATASET.md)*
