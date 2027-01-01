# CraftOS-dev/CraftBot

⭐ 443 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/CraftOS-dev/CraftBot) · [官网](https://craftbot.live/) · 组织维护

**个人用户的通用 AI agent：构建并运营自有工具层来自动化日常工作**

一个通用 agent harness：除聊天与工具调用外，可构建、演进并运营自己的 SaaS 工具（Agent App），并以该工具层与用户协作。内置 40+ Agent Profiles、120 个 playbook、150+ MCP 与 170+ Skills，记忆系统采用 RAG+知识图谱+Agent File System 的混合方案，支持主动规划任务（需用户批准）。提供 npm、桌面应用、安装器、源码与 Docker 五种安装方式，BYOK 模式接入 LLM 提供商，首个安装下载约 1 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 构建/导入/演进 Agent App，agent 可感知其 UI 状态并直接读写操作
- 混合记忆系统：RAG + 知识图谱 + Agent File System
- 40+ Agent Profiles 与 120 个 playbook 一键使用
- 自托管 BYOK，支持 OpenAI/Gemini/Claude/OpenRouter 或本地 Ollama

## 适用场景

- 用自然语言生成看板、CRM 等定制工具替代订阅式 SaaS
- 让 agent 记住偏好与目标，主动规划并执行任务
- 通过 Google Workspace、Slack、Notion 等集成连接现有工作流
- 导入已有 Go/Node/Python/Rust 项目包装为可操作的 Agent App

## 场景标签

`AI 助手` `工作流自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Most agent harnesses stop at chat and tool calls. CraftBot goes further than that. It builds, evolves, and operates 
> L46: Aside from being an AI agent that can create and operate its own SaaS tools, CraftBot includes all the core feature
> L52: - **Self-hosted and BYOK.** Flexible LLM provider system supporting OpenAI, Google Gemini, Anthropic Claude, OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "CraftOS-dev/CraftBot 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 430 --> 444
    line [431, 432, 433, 434, 435, 436, 437, 440, 441, 442, 443, 443]
```

2026-12-03 431 → 2027-01-01 443（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ac6ebe3521fa` · [字段定义](../../DATASET.md)*
