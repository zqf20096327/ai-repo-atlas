# schmitech/orbit

⭐ 383 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言数据访问与工具调用代理**

ORBIT（Open Retrieval-Based Inference Toolkit）是一个自托管的 AI 网关，将数据库、文档与 API 接入统一的 OpenAI 兼容端点，提供 RAG 检索（混合检索与重排序）、MCP 工具调用代理与自然语言查询 SQL/NoSQL 能力。内置管理面板（API 密钥、用户、审计日志、SSO、配额、预算告警），支持本地（Ollama/llama.cpp）与托管模型，可空气隔离部署。自身数据可存 SQLite/PostgreSQL/MongoDB。Apache 2.0 许可，无付费分层。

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

- 统一 OpenAI 兼容端点，支持本地或托管模型与 provider 回退
- YAML 配置适配器接入文件、SQL、NoSQL、向量库与 API，含混合检索与重排序
- 内置管理面板：API 密钥、用户、审计日志、SSO、PII 检测、预算告警
- MCP 工具调用、A2A 代理协调与自动技能路由

## 适用场景

- 在自己的基础设施（含空气隔离环境）上运行私有 RAG 问答
- 用自然语言查询公司 SQL/NoSQL 数据库和文档
- 为团队部署带 SSO、审计与预算控制的 LLM 网关
- 将 MCP 工具接入代理并按请求路由到专门技能

## 场景标签

`RAG` `模型网关` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L260: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 365 --> 384
    line [366, 368, 369, 371, 374, 375, 378, 380, 381, 383, 383]
```

2026-12-02 366 → 2026-12-31 383（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `74dc9d5a60fd` · [字段定义](../../DATASET.md)*
