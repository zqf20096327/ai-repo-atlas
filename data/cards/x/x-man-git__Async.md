# x-man-git/Async

⭐ 463 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/x-man-git/Async) · 个人维护 · 中文 README

**给开发者的 agent-only 桌面 AI 编码工作区**

基于 Electron + React 从零构建的 AI 原生代理工作区，非 VS Code 分叉：Agent/Plan 回合通过 Codex App Server 运行，围绕 Think→Plan→Execute→Observe 循环组织，提供流式工具卡片、敏感操作审批门、diff 应用与回合回滚。内置 Git 操作、xterm.js 终端、浏览器自动化、LSP、MCP 支持，并可将 Telegram/Slack/Discord/飞书接入同一 agent 运行时。本地优先存储线程与配置，模型采用 BYOK；编码回合依赖 Codex 凭据，无独立编辑模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent-first 循环经 Codex App Server 运行，含审批门与回合回滚
- 多模型适配：Anthropic/OpenAI/Gemini 内置适配器，支持 Ollama/vLLM 等 OpenAI 兼容端点
- IM bot 桥接：Telegram/Slack/Discord/飞书接入同一 agent 运行时
- Git 原生集成与用户/agent 共享的一体化终端

## 适用场景

- 在一个桌面工作区内让 agent 执行编码任务并逐步审批
- 通过 Telegram/飞书等聊天工具远程驱动本地编码 agent
- 本地优先管理对话线程、计划文档与 API 配置

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: Async is an **AI-native agent workspace** built from scratch on Electron + React. It is not a VS Code fork — the sh
> L21: The central idea is simple: **the agent is the center of gravity**, not a chat panel bolted onto the side of an edi

## 星数曲线

```mermaid
xychart-beta
    title "x-man-git/Async 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-07", "2026-12-16", "2026-12-21"]
    y-axis "stars" 462 --> 477
    line [476, 475, 474, 463, 463]
```

2026-11-22 476 → 2026-12-21 463（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `947718211680` · [字段定义](../../DATASET.md)*
