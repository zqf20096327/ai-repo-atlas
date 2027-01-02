# Haohao-end/openagent

⭐ 760 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Haohao-end/openagent) · [官网](https://openllm.cloud) · 个人维护 · 中文 README

**面向团队构建和运营 AI 应用的全栈 agent 平台**

全栈 AI agent 平台，含 Flask 后端、Celery worker、Vue 3 前端：提供可视化工作流编排（LLM、工具、数据集检索、代码执行、HTTP、分支等节点）、数据集与文档管理、应用草稿/发布/版本对比、Deep Research 多步推理模式、A2A 委派以及通过 REST/SSE 的 OpenAPI 交付。通过 Docker Compose 一键部署，需要至少一个模型服务商的 API key；支持 7 种界面语言。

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

- 可视化工作流编辑器，节点覆盖 LLM、工具调用、数据集检索、代码执行、HTTP、分支、参数提取
- Deep Research 模式：任务分解与多步执行，带执行轨迹与产物导出
- 数据集管理与 RAG 检索，后端支持 Weaviate 与 FAISS
- 发布应用经 POST /api/openapi/chat 提供 REST/SSE 接口

## 适用场景

- 团队搭建内部 AI 应用并通过 API 发布给业务系统调用
- 用可视化工作流编排包含知识检索和代码执行的流程
- 通过首页助手将请求路由到已发布的公开 agent（A2A）

## 场景标签

`Agent 框架` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An end-to-end AI agent platform for building, orchestrating, publishing, and operating AI applications.
> L27: OpenAgent is a full-stack platform for teams building AI applications rather than a single chat demo. The repositor
> L34: - Design workflows visually with nodes for LLMs, tool calls, dataset retrieval, code execution, HTTP requests, bran

## 星数曲线

```mermaid
xychart-beta
    title "Haohao-end/openagent 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 755 --> 761
    line [756, 757, 756, 757, 756, 757, 758, 759, 758, 759, 758, 760, 760]
```

2026-12-04 756 → 2027-01-02 760（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `cf30a316dbef` · [字段定义](../../DATASET.md)*
