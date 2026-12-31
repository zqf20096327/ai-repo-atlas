# Haohao-end/openagent

⭐ 760 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Haohao-end/openagent) · [官网](https://openllm.cloud) · 个人维护 · 中文 README

**面向团队的企业级 AI Agent 应用构建与编排平台**

全栈平台，整合 Flask 后端、Celery worker、Vue 3 前端，用于构建、编排、发布和运营 AI 应用。核心机制包括：可视工作流编辑器（LLM、工具、数据集检索、代码、HTTP 等节点）、数据集与文档管理及 RAG 检索、Deep Research 深度推理模式、通过 A2A 将请求路由到已发布 Agent，以及基于 OpenAPI 的 REST/SSE 交付。部署依赖 Docker Compose 全栈（PostgreSQL、Redis、Weaviate），需至少一个模型服务商 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视工作流编辑器：LLM、工具调用、数据集检索、代码执行、HTTP、分支、参数提取等节点
- Deep Research 模式将复杂任务分解为多步执行并协调已绑定能力
- 数据集管理与混合检索（语义+全文，Weaviate/FAISS）
- 发布后通过 POST /api/openapi/chat 以 REST/SSE 交付

## 适用场景

- 团队构建并发布垂直领域 AI Agent 应用
- 用可视工作流编排 LLM 应用而不写大量代码
- 上传文档构建知识库并接入 Agent/工作流做 RAG 问答
- 将已发布应用以 OpenAPI 形式集成到业务系统

## 场景标签

`工作流自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An end-to-end AI agent platform for building, orchestrating, publishing, and operating AI applications.
> L27: OpenAgent is a full-stack platform for teams building AI applications rather than a single chat demo. The repositor
> L55: - AI framework and orchestration: LangChain, LangGraph, workflow orchestration, tool calling, A2A delegation, skill

## 星数曲线

```mermaid
xychart-beta
    title "Haohao-end/openagent 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 754 --> 761
    line [755, 756, 757, 756, 757, 756, 757, 758, 759, 758, 759, 758, 760, 760]
```

2026-12-02 755 → 2026-12-31 760（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b793595782e2` · [字段定义](../../DATASET.md)*
