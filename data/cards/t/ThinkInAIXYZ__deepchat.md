# ThinkInAIXYZ/deepchat

⭐ 6,440 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/ThinkInAIXYZ/deepchat) · [官网](https://deepchat.thinkinai.xyz/) · 组织维护 · 中文 README

**本地优先的 AI Agent 桌面客户端，连接云端与本地模型**

基于 Electron 的开源桌面客户端，将模型、工具、Skills、agent 运行时与会话整合在一个本地应用中。会话遵循 Tape.systems 理念保留可恢复、可追溯的历史；支持 MCP（多传输与一键安装）、兼容 Agent Skills 规范的技能导入导出、ACP 协议集成外部 agent，以及通过 Telegram/飞书/QQBot 等消息应用远程控制会话。提供 Windows/macOS/Linux 安装包，模型支持数十家云 API 与本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tape 会话记录：请求序列、元数据与 token 预算可追溯
- MCP 全支持：Resources/Prompts/Tools 与多种传输方式
- ACP 协议集成，外部 agent 作为模型选择器中的一级条目
- 消息应用远程控制：绑定会话、切换模型、恢复运行

## 适用场景

- 在一个桌面应用中统一使用云端 API 与本地 Ollama 模型
- 通过 Telegram/飞书等远程控制桌面上的长时间 agent 会话
- 安装可移植 Skills 执行代码审查、文档、Office/PDF 任务
- 调试与恢复复杂的多步骤 agent 工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  DeepChat - Open-Source Local-First AI Agent Desktop Client
> L5:  DeepChat is an open-source, local-first AI agent desktop client with rich agent capabilities, designed around the T
> L105: - 🌐 **Multiple Cloud LLM Provider Support**: DeepSeek, OpenAI, Moonshot/Kimi, Grok, Gemini, Anthropic, and more

## 星数曲线

```mermaid
xychart-beta
    title "ThinkInAIXYZ/deepchat 星数(近 23 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14"]
    y-axis "stars" 6393 --> 6447
    line [6397, 6398, 6403, 6407, 6406, 6407, 6409, 6410, 6407, 6409, 6412, 6414, 6413, 6417, 6422, 6426, 6428, 6429, 6431, 6435, 6440, 6443, 6442]
```

2026-11-15 6,397 → 2026-12-14 6,442（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `ce45423b5d6d` · [字段定义](../../DATASET.md)*
