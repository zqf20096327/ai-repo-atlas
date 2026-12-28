# CaviraOSS/LongMemory

⭐ 4,659 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/CaviraOSS/LongMemory) · [官网](https://cavira.app/projects/longmemory) · 组织维护

**给 LLM 应用与 AI 代理提供本地持久化、可治理的长期记忆引擎**

面向 LLM 应用与自主代理的认知记忆引擎，以 SQLite 做本地优先存储，区分记录时间与有效时间以处理时序真值与事实取代，召回走严格/历史/联想/接地等多种模式并按权限与 token 预算约束证据输出。同一 TypeScript 引擎通过 npm 库、CLI、HTTP API、MCP、仪表盘与 VS Code 扩展多形态提供，并提供面向 Claude Code、Codex、Cursor、Copilot、n8n、Dify 等代理宿主与工作流工具的接入目录。无服务部署时可内存运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 本地持久化，含时序真值、事实取代与出处链
- 多种召回模式：strict/historical/associative/grounded/multilingual
- MCP 协议接入 Claude Code、Codex、Cursor、Windsurf、Cline 等宿主
- npm/CLI/HTTP/MCP/VS Code 多形态交付，支持 Docker 自托管

## 适用场景

- 让编码代理跨会话记住项目决策、架构与事故历史
- 给自动化工作流（n8n/Dify/Flowise）挂接可审计的记忆
- 团队共享同一份带权限治理的项目记忆空间

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: LongMemory is a cognitive memory engine for LLM applications and autonomous agents.
> L38: - One TypeScript engine across npm, CLI, HTTP, MCP, dashboard, and VS Code
> L190: LongMemory connects to your entire AI stack through **Model Context Protocol (MCP)**, the open standard for agent-

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/LongMemory 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4591 --> 4665
    line [4597, 4601, 4603, 4606, 4610, 4613, 4612, 4614, 4616, 4622, 4625, 4626, 4629, 4630, 4631, 4634, 4640, 4645, 4647, 4652, 4654, 4656, 4655, 4656, 4659]
```

2026-11-29 4,597 → 2026-12-28 4,659（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d8e6e237641b` · [字段定义](../../DATASET.md)*
