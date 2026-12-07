# schmitech/orbit

⭐ 374 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://github.com/schmitech/orbit) · 组织维护

**自托管 AI 网关：让开发者私有 RAG、数据访问与 agent**

ORBIT（Open Retrieval-Based Inference Toolkit）是自托管 AI 网关，集检索引擎与 agent 宿主于一体。通过 YAML 配置的 adapter 连接文件、SQL（9 种方言）、NoSQL、向量库、REST/GraphQL 与 MCP 工具，对外暴露 OpenAI 兼容 API；支持本地或托管模型、模型自动选择与 provider 回退，并内置 SSO、RBAC、PII 检测、审计日志、配额与成本估算等管理功能。提供 Docker 五种 flavor 镜像与本地 tarball 安装方式，默认配置使用 Ollama 本地推理，Apache 2.0 单一许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 OpenAI 兼容 API 接入文件、SQL/NoSQL、向量库与 MCP 工具
- Docker 提供 Ollama/OpenAI/Gemini/OpenRouter/Cohere 五种 flavor 镜像
- 内置管理面板：API key、用户、审计日志、资源监控与 MCP 工具配置
- 支持 A2A 协调、技能路由与结构化实时决策输出

## 适用场景

- 在自有基础设施上对 PDF、数据库和向量库做私有 RAG 问答
- 统一网关接入多家模型并配置 provider 回退
- 把 MCP 工具接入 agent 并做集中配置
- 需要审计日志、配额与 PII 检测的合规部署

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  **The self-hosted AI gateway for RAG, agents, and natural-language data access.**
> L42: |**Your choice of models**|Use local or hosted models through one OpenAI-compatible API, with automatic model selec
> L46: |**Your infrastructure**|Self-host on-premises or in a private cloud, including air-gapped deployments with local m

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 354 --> 375
    line [355, 361, 362, 363, 364, 365, 366, 367, 366, 368, 369, 371, 374, 374]
```

2026-11-07 355 → 2026-12-07 374（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2af60603ae53` · [字段定义](../../DATASET.md)*
