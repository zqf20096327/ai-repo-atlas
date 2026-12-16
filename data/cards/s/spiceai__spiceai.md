# spiceai/spiceai

⭐ 3,145 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/spiceai/spiceai) · [官网](https://docs.spiceai.org) · 组织维护

**面向 AI 应用的数据湖house运行时：SQL 查询、加速与推理**

以单一 Rust 二进制（spiced）与 CLI（spice）提供的运行时，基于 Apache DataFusion、Arrow、Iceberg 等构建。通过统一 SQL 端点联合查询数据库、数仓、数据湖与 API，并用 Spice Cayenne 做物化加速；同时提供 OpenAI 兼容的推理 API、向量/全文检索、AI SQL 函数、MCP 工具与评测观测。可本地、sidecar 或集群部署，另有云版与企业版发行版。Windows 需经 WSL 或 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 SQL 端点跨源联邦查询与自动刷新的物化加速
- OpenAI 兼容 API 路由本地与托管模型，含 ai_if/ai_classify 等 AI SQL 函数
- vector_search/text_search 与重排序，为 agent 提供数据接地
- 提供 Python/Go/Rust/Java/JavaScript/.NET SDK 与 MCP server/gateway

## 适用场景

- 给 agent 提供联邦 SQL 数据服务并本地加速热数据
- 不做 ETL 直接跨数据库、数仓与 API 跑联合查询
- 通过 CDC 副本对运营数据做近实时分析
- 按租户定义同一份 Spicepod 多实例部署

## 场景标签

 · 领域:数据基础设施/AI 数据服务

## 证据(README 行号)

> L20: **Spice** gives each app and agent fast, sandboxed access to only the data it needs, through a single SQL endpoint 
> L22: This repository contains Spice.ai Open Source: the Apache-2.0 runtime (`spiced`) and CLI (`spice`), a single Rust b
> L84: - **AI router and SQL functions.** An OpenAI-compatible API that routes to local and hosted models, with AI SQL fun

## 星数曲线

```mermaid
xychart-beta
    title "spiceai/spiceai 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16"]
    y-axis "stars" 3127 --> 3164
    line [3155, 3156, 3160, 3161, 3150, 3132, 3130, 3133, 3135, 3138, 3140, 3142, 3147, 3150, 3152, 3155, 3144, 3146, 3147, 3145]
```

2026-11-17 3,155 → 2026-12-16 3,145（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e120c1a0dd10` · [字段定义](../../DATASET.md)*
