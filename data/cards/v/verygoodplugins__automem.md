# verygoodplugins/automem

⭐ 840 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/verygoodplugins/automem) · [官网](https://automem.ai/) · 组织维护

**为 AI 助手提供跨会话长期记忆的图+向量存储服务**

AutoMem 以 FalkorDB 图数据库与 Qdrant 向量库双层存储为后端，通过单一 API（REST 与 MCP）为 Claude、Cursor、Codex、ChatGPT 等助手保存与召回决策、偏好和上下文。召回采用十信号加权混合排序，含图关系遍历与多跳桥接发现，并实现遗忘/衰减等巩固周期。可 Docker 本地部署、自建基础设施或 Railway 服务组运行。README 声明其处于 pre-1.0 阶段，标签过滤、时序更新等召回问题仍在改进中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- FalkorDB 图（11 种可编写关系类型）+ Qdrant 向量的混合召回，十信号加权排序
- 多跳桥接发现：沿图遍历返回决策背后的理由而非相似片段
- 受神经科学启发的巩固周期：衰减、创意、聚类、遗忘
- 同时暴露 MCP 服务器与 REST API，支持本地与 Remote MCP 两类接入

## 适用场景

- 让 Claude/Cursor 等工具记住历史决策，避免重复说明背景
- 自托管部署、掌握自己的记忆数据
- 跨多个 AI 客户端共享同一份长期记忆
- 为智能体项目接入带图结构的记忆后端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Long-term memory for AI assistants — fast, private, and yours.
> L28: **Own the data and the setup.** Run AutoMem locally with Docker, on your own infrastructure, or as a small Railway 
> L55: - **FalkorDB** stores memories as nodes with **11 typed relationships** between them. The graph is the canonical re

## 星数曲线

```mermaid
xychart-beta
    title "verygoodplugins/automem 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 830 --> 841
    line [831, 832, 834, 835, 836, 838, 839, 840, 840]
```

2026-12-04 831 → 2027-01-02 840（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2fba18aba7b0` · [字段定义](../../DATASET.md)*
