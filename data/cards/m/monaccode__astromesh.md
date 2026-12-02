# monaccode/astromesh

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/monaccode/astromesh) · [官网](https://monaccode.github.io/astromesh/) · 个人维护

**面向开发者的多模型 AI agent 运行时，YAML 定义+API 部署**

以 YAML 或 Python 定义 agent 的开源运行时：按角色路由到不同模型，内置 ReAct、Plan & Execute、Pipeline、Supervisor 等 7 种编排模式，以 REST/WebSocket API 部署，集成 RAG、记忆、MCP 工具、护栏与 OpenTelemetry 可观测性。提供 ADK、可视化构建器 Forge、A2A 互操作等生态组件；部分组件（Herald、Nexus 等）源码未公开。支持人工确认写操作、子 agent 成本归并与 eval.yaml 评测门禁。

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

- YAML 声明 agent，7 种多 agent 编排模式
- REST/WebSocket API 部署，支持多模型路由与回退
- 内置 RAG、记忆、MCP 工具与输入输出护栏
- eval.yaml 评测门禁与 OpenTelemetry 追踪

## 适用场景

- 用配置文件定义 agent 并部署为 API 服务
- 为 agent 搭建 RAG 知识接入与记忆管理
- 需要人工审批的写操作自动化流程
- 多 agent 系统的成本追踪与评测门禁

## 场景标签

`Agent 框架` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An open-source runtime for AI agents, and everything around it.
> L5:  Describe an agent in YAML or Python. Astromesh runs it, routes it across models, gives it tools,
> L177: The layers underneath are the API, the runtime engine that loads agents from YAML, the core
> L178: services (model router, memory, tools, prompts, guardrails) and the infrastructure (providers,

## 星数曲线

```mermaid
xychart-beta
    title "monaccode/astromesh 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-26", "2026-11-27", "2026-12-02"]
    y-axis "stars" 36 --> 42
    line [38, 37, 39, 40, 41, 41]
```

2026-10-30 38 → 2026-12-02 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `dccaed81090d` · [字段定义](../../DATASET.md)*
