# agnt-gg/agnt

⭐ 606 · JavaScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/agnt-gg/agnt) · [官网](https://agnt.gg/) · 组织维护

**本地优先的 AI Agent 操作系统：构建、运行与评估智能体工作流**

AGNT 是一个 Electron 桌面应用加可自托管的 Express 后端，将 agent、可视化工作流、长期目标、子 agent 委派、记忆、插件、评测与调用追踪整合在一个本地工作区。运行于 Node.js 与 SQLite，本地 API 暴露在 3333 端口。提供 Windows/macOS/Linux 安装包，也可源码或 Docker 部署，支持无头模式跑在 VPS 与树莓派上。README 说明它不含托管多租户云服务，数据留存于本地文件系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种执行模式：对话 agent、60+ 节点可视化 DAG 工作流、长期目标（规划/执行/评估/重规划）
- SkillForge 从执行轨迹生成可复用技能，支持插件市场分发 .agnt 包
- 接入 15+ AI 提供商并支持 MCP、本地 CLI 认证与自定义端点
- 本地优先存储（SQLite+文件系统），提供端口 3333 的本地 API

## 适用场景

- 在本地或自托管服务器上编排多 agent 与并行工作流
- 用事件触发器（Telegram/Slack/webhook/定时）驱动长期自动化目标
- 需要可检查的调用轨迹、成本核算与人工审批门控的 agent 运维

## 场景标签

`多智能体` `工作流自动化` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L36: AGNT is a **local-first agent operating system**: a desktop app and self-hostable backend for building, running, ev
> L81: - 🛠️ **Local API** — port `3333` for agents, workflows, goals, tools, files, plugins, MCP, skills, insights, and ex
> L84: - 🧠 **Provider freedom** — OpenAI, Anthropic, Gemini, Grok, Groq, Cerebras, DeepSeek, OpenRouter, Together, Kimi, M

## 星数曲线

```mermaid
xychart-beta
    title "agnt-gg/agnt 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 576 --> 608
    line [578, 580, 583, 585, 587, 589, 591, 592, 595, 596, 598, 599, 600, 601, 604, 606, 606]
```

2026-11-18 578 → 2026-12-17 606（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9fa6bad4ad58` · [字段定义](../../DATASET.md)*
