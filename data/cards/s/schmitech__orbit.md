# schmitech/orbit

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一端点访问 RAG、NL2SQL 与 agent**

ORBIT（Open Retrieval-Based Inference Toolkit）以 Docker 镜像或源码方式自托管，提供 OpenAI 兼容端点，将文件、SQL/NoSQL、向量库与 API 通过 YAML 适配器接入，支持混合检索与重排序、MCP 工具调用、A2A 协调、多模态处理及结构化决策输出。内置 SSO、角色访问、PII 检测、配额、审计日志等管理功能，元数据可存于 SQLite/PostgreSQL/MongoDB。支持本地模型离线部署，Apache 2.0 无付费层级。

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

- 一个 OpenAI 兼容端点统一访问本地/托管模型，支持 provider fallback 与自动模型选择
- YAML 适配器接入文件、SQL、NoSQL、向量库与 API，含混合检索与重排序
- MCP 工具（含 OAuth 登录）接入与 A2A/异步消息的 agent 协调
- 内置 SSO、RBAC、PII 检测、审计日志、配额与成本估算

## 适用场景

- 在自己服务器上用自然语言查询数据库和文档
- 为私有数据搭建带权限与审计的 RAG 问答服务
- 通过 MCP 工具让 agent 执行实际操作
- 离线/内网环境用本地模型部署 AI 服务

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models. Apach
> L209: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-17"]
    y-axis "stars" 364 --> 376
    line [365, 366, 367, 366, 368, 369, 371, 374, 375, 375]
```

2026-11-18 365 → 2026-12-17 375（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `53d47ecb14e0` · [字段定义](../../DATASET.md)*
