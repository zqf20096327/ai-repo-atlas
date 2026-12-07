# spiceai/spiceai

⭐ 3,152 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/spiceai/spiceai) · [官网](https://docs.spiceai.org) · 组织维护

**为应用和 agent 提供加速 SQL 查询、搜索与 LLM 推理的运行时**

Rust 编写的开源运行时（spiced）与 CLI（spice），基于 Apache DataFusion/Arrow/Ballista/Iceberg 构建，以单个二进制分发。通过单一 SQL 端点与 OpenAI 兼容 API，对数据库、数仓、数据湖、流和 API 做联合查询、本地加速（Spice Cayenne）、向量/全文混合搜索、嵌入与 AI 推理，并内置 MCP 工具、memory、evals 与可观测性。可按 sidecar、单节点或集群部署，Windows 需 WSL 或 Docker。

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

- 单一 SQL 端点联合查询数据库/数仓/数据湖/API 并本地加速
- OpenAI 兼容 API 路由本地与托管模型，含 ai_if/ai_classify/ai_score 等 AI SQL 函数
- vector_search 与 text_search 混合搜索加重排序，为 agent 提供数据依据
- 支持 sidecar、单节点与多节点集群部署，提供多语言 SDK

## 适用场景

- 为每个 agent 提供按需授权的联合 SQL 数据服务与亚秒级查询
- 不做 ETL 跨多个数据源运行联邦查询并加速热点路径
- 通过 CDC 分析副本对运营数据做近实时分析
- 按租户用同一 Spicepod 标准化部署数据湖仓

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L22: This repository contains Spice.ai Open Source: the Apache-2.0 runtime (`spiced`) and CLI (`spice`), a single Rust b
> L24:  Spice.ai Open Source runtime architecture: a SQL Query API and an OpenAI-compatible API over query federation, acc
> L84: - **AI router and SQL functions.** An OpenAI-compatible API that routes to local and hosted models, with AI SQL fun

## 星数曲线

```mermaid
xychart-beta
    title "spiceai/spiceai 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3100 --> 3166
    line [3105, 3130, 3143, 3148, 3149, 3150, 3151, 3153, 3155, 3156, 3160, 3161, 3150, 3132, 3130, 3133, 3135, 3138, 3140, 3142, 3147, 3150, 3152]
```

2026-11-07 3,105 → 2026-12-07 3,152（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e11da93339f4` · [字段定义](../../DATASET.md)*
