# epam/statgpt-backend

⭐ 26 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/epam/statgpt-backend) · [官网](https://statgpt.dialx.ai) · 组织维护

**StatGPT 应用的后端：基于 LLM 回答 SDMX 统计数据问题**

StatGPT 应用的后端实现，提供 API 与主逻辑。主应用使用 LLM 基于管理员预先准备的数据生成回答，管理员后端支持添加和更新数据，另含管理用 CLI。技术栈为 Python 3.13，基于 AI DIAL SDK、FastAPI、LangChain 与 sdmx1 构建，通过 docker compose 运行本地 DIAL 环境，使用 PostgreSQL（pgvector）数据库，支持 MCP server 对外暴露工具，提供 gettext 本地化与 alembic 数据库迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 AI DIAL SDK 与 LangChain，主应用调用 LLM 生成回答
- 内含 MCP server，向 Claude Code、Cursor 等 MCP 客户端暴露工具
- 提供 Admin 后端与 CLI 用于数据初始化、索引与去重
- 支持 i18n（GNU gettext）与 alembic 数据库迁移

## 适用场景

- 为统计机构部署基于 SDMX 数据的 LLM 问答服务后端
- 通过 Admin 后端与 CLI 管理和索引数据集内容
- 将 StatGPT 工具接入 Claude Code、Cursor 等 MCP 客户端

## 场景标签

`数据分析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L3: This repository contains code for StatGPT backend, which implements APIs and main logic of the StatGPT application.
> L25: * `statgpt/app` — main application that generates response using LLMs and based on data prepared by `statgpt.admin`
> L14: |AI DIAL SDK|SDK for building applications on top of AI DIAL platform|

## 星数曲线

```mermaid
xychart-beta
    title "epam/statgpt-backend 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-20 26 → 2026-12-19 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fc2fdbff3726` · [字段定义](../../DATASET.md)*
