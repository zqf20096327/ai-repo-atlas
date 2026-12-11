# Haohao-end/openagent

⭐ 757 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Haohao-end/openagent) · [官网](https://openllm.cloud) · 个人维护 · 中文 README

**团队构建与运营 AI 应用的全栈 agent 平台**

OpenAgent 是面向团队构建 AI 应用的全栈平台，由 Flask 后端、Celery worker、Vue 3 前端组成。支持可视化工作流编排（LLM/工具/数据集检索/HTTP/分支等节点）、数据集与文档管理、Deep Research 多步推理执行、通过 A2A 路由到已发布 agent 的首页助手，以及以 REST/SSE OpenAPI 形式发布应用。检索侧使用 Weaviate 与 FAISS，支持多语言界面。安装依赖 Docker Compose 全栈部署，需配置至少一个模型服务商 API key。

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

- 可视化工作流编辑器，节点覆盖 LLM、工具、检索、代码、HTTP、参数抽取等
- Deep Research 模式将复杂任务分解为多步执行并协调绑定能力
- 数据集管理加 RAG 混合检索（Weaviate/FAISS）
- 发布应用后经 POST /api/openapi/chat 提供 REST/SSE 交付

## 适用场景

- 为团队搭建带草稿、发布、版本对比流程的 AI 应用
- 用可视化工作流编排 LLM 与数据集检索节点
- 将配置好的 agent 以 OpenAPI 形式交付给外部系统调用
- 通过自然语言让首页助手路由到已发布的公共 agent

## 场景标签

`Agent 框架` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An end-to-end AI agent platform for building, orchestrating, publishing, and operating AI applications.
> L29: OpenAgent is a full-stack platform for teams building AI applications rather than a single chat demo. The repositor
> L57: - AI framework and orchestration: LangChain, LangGraph, workflow orchestration, tool calling, A2A delegation, skill

## 星数曲线

```mermaid
xychart-beta
    title "Haohao-end/openagent 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 753 --> 758
    line [755, 754, 755, 756, 755, 756, 757, 755, 756, 755, 756, 757, 756, 757, 756, 757, 757]
```

2026-11-12 755 → 2026-12-11 757（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a7a383aad996` · [字段定义](../../DATASET.md)*
