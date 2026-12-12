# Haohao-end/openagent

⭐ 758 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Haohao-end/openagent) · [官网](https://openllm.cloud) · 个人维护 · 中文 README

**面向团队构建、编排与发布 AI 应用的全栈 agent 平台**

OpenAgent 提供从构建到交付的完整栈：Flask + Celery 后端、Vue 3 前端、可视化工作流编辑器、数据集与文档管理、应用发布与 OpenAPI（REST/SSE）交付。支持 Deep Research 多步推理模式、A2A 将请求路由到已发布 agent、RAG 检索（Weaviate/FAISS）、沙箱脚本执行与产物导出。安装依赖 Docker Compose 全栈部署，或本地开发模式下单独启动数据库等支撑服务；运行需至少一个模型服务商的 API key。界面支持 7 种语言，默认简体中文。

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

- 可视化工作流节点：LLM、工具调用、数据集检索、代码执行、HTTP、参数抽取等
- Deep Research 模式将复杂任务分解为多步并协调已绑定能力
- A2A 路由：首页助手将请求分发给已发布的公共 agent
- 发布应用经 POST /api/openapi/chat 提供 REST 与流式调用

## 适用场景

- 为团队搭建可发布、可版本管理的 AI 应用
- 用可视化工作流编排 LLM、检索与工具节点
- 上传文档建数据集，为 agent 与工作流接入知识检索
- 将 agent 应用通过 OpenAPI 交付给外部系统调用

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L29: OpenAgent is a full-stack platform for teams building AI applications rather than a single chat demo. The repositor
> L57: - AI framework and orchestration: LangChain, LangGraph, workflow orchestration, tool calling, A2A delegation, skill
> L61: - Infrastructure and delivery: Docker Compose, Nginx, OpenAPI, SSE

## 星数曲线

```mermaid
xychart-beta
    title "Haohao-end/openagent 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 753 --> 759
    line [754, 755, 756, 755, 756, 757, 755, 756, 755, 756, 757, 756, 757, 756, 757, 758]
```

2026-11-13 754 → 2026-12-12 758（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `57064e31a6d4` · [字段定义](../../DATASET.md)*
