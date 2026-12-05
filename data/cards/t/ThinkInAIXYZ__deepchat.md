# ThinkInAIXYZ/deepchat

⭐ 6,428 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**面向个人用户的开源本地优先 AI Agent 桌面客户端**

基于 Electron 的跨平台桌面客户端，将云 API 与本地模型、MCP 工具、可安装 Skills、ACP 外部 agent、长会话管理整合在同一应用内。会话遵循 Tape.systems 理念，保留可恢复、可追溯的结构化工作历史并展示 token 预算。支持通过 Telegram、飞书、QQBot、Discord、微信 iLink 远程控制会话。提供 Windows/macOS/Linux 安装包与 Homebrew 安装方式，Apache License 2.0 许可。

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

- MCP 完整支持：Resources/Prompts/Tools、多传输方式、一键安装
- Skills 可从文件夹/ZIP/URL 安装，兼容 Claude Code、Codex 等工具导入导出
- ACP 集成使外部 agent 以一等条目出现在模型选择器中
- 消息应用远程控制：绑定会话、切换模型、应答权限提示

## 适用场景

- 在一个桌面应用内使用多个云模型与本地 Ollama 模型对话
- 通过 MCP 与 Skills 扩展 agent 的文档、代码、搜索能力
- 离开桌面时用 Telegram/飞书等继续操控进行中的会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: DeepChat is a powerful open-source, local-first AI agent desktop client that brings together models, tools, Skills,
> L36: - **Local-First Agent Desktop Client**: Run DeepChat agents, ACP agents, and remote-ready bots in one local app

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 6366 --> 6433
    line [6384, 6371, 6385, 6388, 6390, 6391, 6397, 6398, 6403, 6407, 6406, 6407, 6409, 6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426, 6428]
```

2026-11-02 6,384 → 2026-12-05 6,428（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `30d11c2f5efb` · [字段定义](../../DATASET.md)*
