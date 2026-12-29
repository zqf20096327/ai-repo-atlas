# kryvokhyzha/langgraph-agent-toolkit

⭐ 15 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kryvokhyzha/langgraph-agent-toolkit) · [官网](https://kryvokhyzha.github.io/langgraph-agent-toolkit) · 个人维护

**面向开发者的 LangGraph Agent 构建与部署工具包**

以 FastAPI 服务形式承载 LangGraph agent，提供 invoke/SSE/JSON Lines 等 HTTP 路由、同步与异步 Python 客户端、SQLite/PostgreSQL 检查点与按用户隔离的会话历史，支持流式输出、人工审批、MCP 工具与可选 Deep Agents。集成 LiteLLM、Langfuse、LangSmith、Phoenix 等可按 extras 选装；提供 Streamlit 前端与 Docker 部署路径，需 Python 3.11–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过认证 HTTP API 提供 agent 调用、SSE 流式与会话历史接口
- SQLite/PostgreSQL 检查点与按用户、agent、thread 隔离的存储
- 多可观测后端集成（Langfuse/LangSmith/Phoenix）与 MCP 工具支持
- extras 按需安装，fake model 快速上手无需模型密钥

## 适用场景

- 为自己的应用搭建带流式输出与持久会话的对话 agent 服务
- 需要人工审批或固定工作流的 agent 流程编排
- 接入 Langfuse/Phoenix 做 traces 与 prompt 管理
- 用 Docker Compose 部署含前端与观测组件的完整栈

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9: Serve LangGraph agents through an authenticated HTTP API. Add streaming,
> L28: - FastAPI routes for invocation, SSE, JSON Lines, conversation lists, history,
> L35: - Native LangChain agents, custom LangGraph workflows, human approvals, and

## 星数曲线

```mermaid
xychart-beta
    title "kryvokhyzha/langgraph-agent-toolkit 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `28cd2c46ae60` · [字段定义](../../DATASET.md)*
