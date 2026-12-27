# spiceai/spiceai

⭐ 3,149 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/spiceai/spiceai) · [官网](https://docs.spiceai.org) · 组织维护

**为 AI 应用与 agent 提供统一 SQL 数据接入与加速的运行时**

用 Rust 编写的开源运行时（spiced 与 spice CLI），基于 Apache DataFusion/Arrow/Iceberg 等构建。通过单一 SQL 端点和 OpenAI 兼容 API 对数据库、数仓、数据湖、API 做联邦查询、本地加速、向量/全文检索与 LLM 推理，内置 CDC 分析副本、MCP 工具、evals 与可观测性。以单二进制部署，可在单机、sidecar 或多节点集群运行，另有云与企业发行版。macOS/Linux 提供 curl 脚本与 brew 安装，Windows 依赖 WSL 或 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 SQL 端点跨库联邦查询，数据集物化自动刷新加速
- OpenAI 兼容推理 API，可路由本地与托管模型，内置 ai_if/ai_classify/ai_score 等 SQL 函数
- vector_search/text_search 向量与全文检索加重排序，面向 RAG 与 agent 检索
- 通过 CDC 维护操作数据库的实时分析副本

## 适用场景

- 让每个 agent 通过联邦 SQL 访问其声明的数据源并本地加速
- 不做 ETL 直接跨操作库、数仓与 API 跑联邦查询
- 为仪表盘和 BI 提供操作数据上的近实时分析查询
- 按租户用同一份 Spicepod 标准化部署多套数据接入

## 场景标签

`数据分析` `模型网关` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L20: **Spice** gives each app and agent fast, sandboxed access to only the data it needs, through a single SQL endpoint 
> L22: This repository contains Spice.ai Open Source: the Apache-2.0 runtime (`spiced`) and CLI (`spice`), a single Rust b
> L84: - **AI router and SQL functions.** An OpenAI-compatible API that routes to local and hosted models, with AI SQL fun

## 星数曲线

```mermaid
xychart-beta
    title "spiceai/spiceai 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3128 --> 3157
    line [3130, 3133, 3135, 3138, 3140, 3142, 3147, 3150, 3152, 3155, 3144, 3146, 3147, 3145, 3147, 3149, 3152, 3148, 3149, 3150, 3150]
```

2026-11-28 3,130 → 2026-12-27 3,150（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7474aed4eb4d` · [字段定义](../../DATASET.md)*
