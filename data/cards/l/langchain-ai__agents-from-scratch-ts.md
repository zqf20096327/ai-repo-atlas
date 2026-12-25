# langchain-ai/agents-from-scratch-ts

⭐ 53 · Jupyter Notebook · 推送 2026-12-24 · [GitHub](https://github.com/langchain-ai/agents-from-scratch-ts) · 组织维护

**用 LangGraph.js 从零构建邮件助手的教程 notebooks**

langchain-ai 维护的教学仓库：以邮件助手为例，用 LangGraph.js 在 Jupyter notebook 中逐步演示构建 AI agent 的过程，含 4 个交互式 TypeScript notebook（基础、agent、HITL、memory）与三个递进式源码版本。覆盖邮件分诊路由（respond/notify/ignore 三分类）、interrupt 实现的人工审核（accept/edit/feedback/ignore 四种响应）、基于 InMemoryStore 的持久化偏好记忆，并提供 LangGraph Studio 可视化调试与测试场景。运行需 Node.js 22+、npm 及 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个交互式 TypeScript notebook 逐步组装 agent
- 三版本递进：基础 → Human-in-the-Loop → 持久记忆
- interrupt 机制支持 accept/edit/feedback/ignore 四类人工介入
- 基于用户反馈的偏好记忆（分诊/回复风格/日历三个命名空间）

## 适用场景

- 学习如何用 LangGraph.js 搭建有状态多 actor 的 agent
- 了解 Human-in-the-Loop 审核与记忆机制的实现方式
- 在 LangGraph Studio 中调试和测试 agent 图

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository contains implementations of AI email assistants built using LangGraph.js, a library for building sta
> L44: multiple interactive Typescript Jupyter notebooks to go through the process of creating these agentic features.

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/agents-from-scratch-ts 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-26 52 → 2026-12-25 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `089781d4472b` · [字段定义](../../DATASET.md)*
