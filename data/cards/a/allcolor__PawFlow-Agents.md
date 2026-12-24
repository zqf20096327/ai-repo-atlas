# allcolor/PawFlow-Agents

⭐ 27 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/allcolor/PawFlow-Agents) · [官网](https://pawflow.allcolor.org/) · 个人维护

**自托管 agent 运行时：在自己的机器与工具上持久运行 AI 工作流**

PawFlow 是位于聊天 agent、本地工具与生产工作流之间的运行时层：服务器持久化会话、上下文、记忆、文件、流程与 provider 会话；Relay 在实际执行机器旁提供文件系统、shell、浏览器、桌面与媒体工具。支持多 provider 混合（OpenAI/Anthropic/兼容 API 及原生 Codex、Claude Code、Gemini CLI 会话）、MCP/A2A/AG-UI 端点发布、确定性 DAG 流程、技能学习循环与可选静态加密。MIT 许可，Python 3.10+，Beta 阶段，Docker 安装器或源码部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Relay 执行文件、shell、浏览器、桌面与媒体工具，状态跨重启持久化
- 多 provider agent：混合 OpenAI/Anthropic/兼容 API 与原生 Codex、Claude Code、Gemini CLI 会话
- 确定性 DAG 工作流与可检查、可恢复的 Workflow Agent
- 发布会话为 MCP、A2A、AG-UI 端点供外部客户端接入

## 适用场景

- 在自己的工作区里跑带持久上下文的 agentic 编码会话
- 把无干净 API 的浏览器/桌面操作纳入自动化流程
- 用可视化 Flow 审批并恢复人在回路的长时自动化
- 将已有 agent 会话发布为 MCP/A2A 端点给外部工具调用

## 场景标签

`工作流自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Self-hosted agent runtime for real infrastructure.
> L29: PawFlow is the runtime layer between chat agents, local tools, and production workflows. The server keeps conversat
> L49: - **Multi-provider agents**: mix direct OpenAI Chat Completions or Responses,

## 星数曲线

```mermaid
xychart-beta
    title "allcolor/PawFlow-Agents 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-25 26 → 2026-12-24 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f1d4ef6f3e0b` · [字段定义](../../DATASET.md)*
