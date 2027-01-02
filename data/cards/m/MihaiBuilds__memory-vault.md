# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**为 AI 应用提供自托管持久记忆库：混合检索+知识图谱**

基于 PostgreSQL 16 + pgvector 的自托管记忆数据库，将决策、对话、笔记等记忆以向量嵌入+全文索引方式存于单一数据库，提供语义+关键词混合检索、自动实体抽取的知识图谱、记忆空间命名空间。对外暴露四条接入路径：MCP 七个工具供 Claude 读写记忆、带来源引用的本地 LLM 聊天（LM Studio）、REST API（bearer 认证+限流）与 Web 仪表盘。嵌入与实体抽取默认 CPU 运行，无需 GPU；purge 类操作设计为不直接物理删除以降低 agent 误删风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 暴露 7 个工具（recall/remember/forget 等）供 Claude 会话中读写记忆
- 语义+关键词混合检索（vector + full-text + RRF），单 Postgres 库内完成
- 自动抽取实体与关系的知识图谱，仪表盘可视化
- CPU-only 默认路径：onnxruntime 嵌入 + spaCy 实体抽取，无 GPU 需求

## 适用场景

- 让 Claude 在会话中记住并回忆项目决策与上下文
- 通过本地 LLM 私有检索自己的笔记与对话记录
- 为自建 AI 应用接入持久记忆 REST API
- 多项目/多领域隔离的记忆空间管理

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L114: - **REST API** — integrate AI memory into any application
> L127: - **Frontend-agnostic.** The dashboard is one consumer of the API, not the API itself. MCP, REST, CLI, and your ow

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-03 68 → 2027-01-02 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `7b446b0ec71e` · [字段定义](../../DATASET.md)*
