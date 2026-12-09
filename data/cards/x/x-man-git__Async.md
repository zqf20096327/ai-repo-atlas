# x-man-git/Async

⭐ 474 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/x-man-git/Async) · 个人维护 · 中文 README

**面向开发者的开源桌面 AI agent 编码工作区**

基于 Electron + React 从零构建的 AI 原生 agent 工作区（非 VS Code fork），以 Think → Plan → Execute → Observe 循环为核心，提供四模式 Composer（Agent/Plan/Ask/Debug）、多 agent 协作 Team 模式、Git 集成、内置浏览器自动化、LSP 与 MCP 支持。BYOK 接入 Anthropic/OpenAI/Gemini 及 OpenAI 兼容端点，数据本地存储，可通过 Telegram/Slack/Discord/飞书桥接同一 agent 运行时。需 Node.js ≥18 从源码运行，无编辑器（IDE）模式。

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

- Agent-first 循环：流式工具执行、审批门、子 agent 与后台执行
- 多模型多提供方：内置 Anthropic/OpenAI/Gemini 适配器与 OpenAI 兼容端点（Ollama/vLLM）
- Team 多 agent 协作：Lead 规划、专家执行、reviewer 校验
- IM 桥接：Telegram/Slack/Discord/飞书共享同一 Agent/Team 工具链

## 适用场景

- 在桌面端以 agent 驱动方式完成代码修改、审查与提交
- 通过聊天软件远程调度编码 agent 执行任务
- 接入本地模型（Ollama/vLLM）保持数据不出本机

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L19: Async is an **AI-native agent workspace** built from scratch on Electron + React. It is not a VS Code fork — the sh
> L30: - **Multi-model, multi-provider** — Anthropic, OpenAI, Gemini, plus any OpenAI-compatible endpoint (Ollama, vLLM, s

## 星数曲线

```mermaid
xychart-beta
    title "x-man-git/Async 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-12-04", "2026-12-07", "2026-12-09"]
    y-axis "stars" 473 --> 477
    line [476, 475, 474, 474]
```

2026-11-10 476 → 2026-12-09 474（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `936f1316bbd1` · [字段定义](../../DATASET.md)*
