# gwenlake/gwenflow

⭐ 19 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/gwenlake/gwenflow) · [官网](https://gwenlake.com) · 组织维护

**面向开发者的自主 AI Agent 与 LLM 应用编排框架**

Gwenflow 由 Gwenlake 开发，是用于构建基于 Agent 与 LLM 的生产级应用的 Python 框架。机制上：统一的多供应商适配层（OpenAI/Anthropic/Azure/Mistral/Google/Ollama/DeepSeek 共享同一 Agent API）、带工具调用与记忆的 agentic loop、YAML/代码定义的 DAG 多 Agent 流水线、RAG 管线、OpenTelemetry 内建遥测。扩展机制包括 MCP 服务器接入（三种传输、OAuth、elicitation）、Skills 按需加载、以 YAML 文件定义 Agent 的 Harness。通过 pip 安装，提供 telemetry 与 temporal 可选扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 LLM 供应商统一 API，单次 import 切换
- DAG 多 Agent 流水线（代码或 YAML 定义）
- MCP 服务器接入：StreamableHttp/SSE/stdio 三种传输，支持 OAuth 与 elicitation
- Skills 按需加载与 Harness 文件化 Agent 定义

## 适用场景

- 构建带工具调用与记忆的自主 Agent 应用
- 编排多 Agent 协作的 DAG 流水线
- 接入 MCP 服务器扩展 Agent 工具集
- 搭建文档问答的 RAG 管线

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A framework for orchestrating applications powered by autonomous AI agents and LLMs.**
> L10: Gwenflow, a framework designed by Gwenlake, streamlines the creation of customized, production-ready applications b
> L13: - **Multiple LLM providers** — OpenAI, Anthropic, Azure, Mistral, Google, Ollama, DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "gwenlake/gwenflow 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b9c57a1c52f7` · [字段定义](../../DATASET.md)*
