# schmitech/orbit

⭐ 381 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言数据查询与工具调用代理**

ORBIT（Open Retrieval-Based Inference Toolkit）是一个自托管 AI 网关，将数据库、文档与 API 接入统一检索层，通过 OpenAI 兼容端点对外提供对话、RAG 与代理服务。内置管理面板提供 API 密钥、用户、审计日志、配额、SSO、PII 检测与 MCP 工具管理；数据可存 SQLite/PostgreSQL/MongoDB。Docker 快速启动附打包的本地模型，无需 API key；也支持发布包脚本在本地运行（Python 3.12+、Ollama）。Apache 2.0 许可，无付费功能门槛。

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

- 通过 YAML 适配器接入文件、SQL、NoSQL、向量库与 API，含混合检索与重排序
- 一个 OpenAI 兼容端点访问本地或托管模型，支持 provider 回退与自动模型选择
- 内置管理面板：API 密钥、用户、SSO、审计日志、配额、PII 检测与 MCP 工具
- 支持 MCP 工具调用、A2A 代理协作与离线（air-gapped）部署

## 适用场景

- 在自有基础设施上用自然语言查询 SQL/NoSQL 数据库与文档
- 为内部系统搭建统一 OpenAI 兼容 API 网关并做密钥与审计管理
- 接入 MCP 工具构建可执行操作的代理
- 离线环境中用本地模型部署文档问答

## 场景标签

`RAG` `文档问答` `数据分析` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L245: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L29:  Production-ready from day one: monitoring, API keys, users, audit logs, and MCP tools in one admin UI, with no pai

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 365 --> 382
    line [366, 367, 366, 368, 369, 371, 374, 375, 378, 380, 381]
```

2026-11-25 366 → 2026-12-24 381（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `8986086230dc` · [字段定义](../../DATASET.md)*
