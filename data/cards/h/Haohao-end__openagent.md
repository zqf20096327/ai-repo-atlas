# Haohao-end/openagent

⭐ 757 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Haohao-end/openagent) · [官网](https://openllm.cloud) · 个人维护 · 中文 README

**全栈 AI 应用平台：构建、编排、发布智能体应用**

全栈 AI agent 平台，供团队构建、编排、发布和运营 AI 应用。后端为 Flask + Celery + LangChain/LangGraph，前端为 Vue 3，提供可视化工作流编辑（LLM、工具、检索、代码、HTTP、分支等节点）、数据集与文档管理及 RAG 检索、Deep Research 多步推理执行、A2A 委托路由，发布应用可经 REST/SSE 的 OpenAPI 接口交付。安装以 Docker Compose 全栈启动，也支持本地开发方式分别运行 API、Celery 与前端；默认沙箱运行在百度 CFC。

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

- 可视化工作流编辑器：LLM、工具、数据集检索、代码执行、HTTP、参数提取等节点
- Deep Research 多步任务分解与能力协调（enable_deep_thinking）
- A2A 委托：主页助手将请求路由到已发布的公共 agent
- 数据集管理、混合检索（语义/全文），经 OpenAPI REST/SSE 发布应用

## 适用场景

- 团队一站式构建、调试并发布垂直领域 AI 应用
- 用可视化工作流编排 LLM、工具与知识库检索
- 通过 A2A 将用户请求分发到多个已发布 agent
- 为已发布应用提供 OpenAPI 接口供外部系统集成

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An end-to-end AI agent platform for building, orchestrating, publishing, and operating AI applications.
> L29: OpenAgent is a full-stack platform for teams building AI applications rather than a single chat demo. The repositor
> L57: - AI framework and orchestration: LangChain, LangGraph, workflow orchestration, tool calling, A2A delegation, skill

## 星数曲线

```mermaid
xychart-beta
    title "Haohao-end/openagent 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 746 --> 776
    line [774, 748, 754, 755, 754, 755, 756, 755, 756, 757, 755, 756, 755, 756, 757, 756, 757]
```

2026-11-07 774 → 2026-12-07 757（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c73839f4920c` · [字段定义](../../DATASET.md)*
