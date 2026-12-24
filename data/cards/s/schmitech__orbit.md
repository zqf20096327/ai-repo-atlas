# schmitech/orbit

⭐ 381 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一端点访问私有 RAG、数据问答与 agent**

ORBIT（Open Retrieval-Based Inference Toolkit）是自托管的 AI 网关，将 RAG、agent 与自然语言数据访问通过一个 OpenAI 兼容端点提供。通过 YAML 配置的 adapter 连接文件、SQL/NoSQL、向量库和 API，带混合检索与重排序；支持 MCP 工具调用、A2A 协调；内置 API key、用户、SSO、审计日志、配额与 PII 检测的管理界面。数据可存于 SQLite/PostgreSQL/MongoDB，可离线部署本地模型。提供 Docker 镜像与源码两种运行方式，附 CLI 与浏览器/Node 客户端。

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

- OpenAI 兼容端点统一接入本地或托管模型，支持 provider fallback 与自动模型选择
- YAML adapter 连接文件、SQL、NoSQL、向量库与 API，含混合检索与重排序
- MCP 工具调用（含 OAuth 登录服务器）、A2A 多 agent 协调
- 内置 SSO、角色权限、PII 检测、审计日志与成本估算的管理 UI

## 适用场景

- 在内网/离线环境用自己的数据搭私有 RAG 问答
- 用自然语言查询 SQL 与 NoSQL 数据库
- 统一管理多个模型 provider 并接入 MCP 工具
- 搭建需 API key、配额与审计的团队内部 AI 服务

## 场景标签

`RAG` `模型网关` `数据分析` `多智能体` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e91fa2fe64a3` · [字段定义](../../DATASET.md)*
