# agentailor/fullstack-langgraph-nextjs-agent

⭐ 135 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/agentailor/fullstack-langgraph-nextjs-agent) · 个人维护

**LangGraph.js + Next.js 的 AI agent 全栈模板**

基于 Next.js 与 LangGraph.js 的 TypeScript 模板，用于搭建 AI agent 应用：可从 UI 添加 stdio 或 HTTP 的 MCP 服务器并支持 OAuth，工具执行前有审批环节，会话历史经 LangGraph checkpointer 持久化到 PostgreSQL，响应通过 Server-Sent Events 流式输出，文件上传存入 S3 兼容存储，可选接入 Langfuse 追踪。模板刻意保持小巧，修复与依赖更新持续，新功能进入衍生的 Cameron 项目。无内置认证，默认仅绑定 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 UI 添加 stdio/HTTP MCP 服务器，需要时走 OAuth
- 工具执行前人工审批（允许/拒绝）
- PostgreSQL 持久化完整会话历史（LangGraph checkpointer）
- SSE 流式输出，支持 OpenAI、Google、Anthropic 模型

## 适用场景

- 快速搭建带工具调用与审批的 LLM agent 应用
- 给 agent 接入自己的 MCP 工具服务器
- 需要会话持久化与可观测性的 agent 原型转自托管部署

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # LangGraph.js AI Agent Template
> L3: A Next.js template for building AI agents with LangGraph.js: tools from MCP servers, human approval
> L13: ## What you get

## 星数曲线

```mermaid
xychart-beta
    title "agentailor/fullstack-langgraph-nextjs-agent 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-01", "2027-01-02"]
    y-axis "stars" 134 --> 137
    line [135, 136, 135, 135]
```

2026-12-04 135 → 2027-01-02 135（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7c7c71f26a72` · [字段定义](../../DATASET.md)*
