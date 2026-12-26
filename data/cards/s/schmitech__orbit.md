# schmitech/orbit

⭐ 381 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言查数据、工具调用 Agent**

ORBIT（Open Retrieval-Based Inference Toolkit）是 Apache 2.0 的自托管 AI 网关，将数据库、文档、API 接入统一适配器，通过 OpenAI 兼容端点提供 RAG 问答、多模态文档对话、MCP 工具调用与 A2A Agent 协调。内置管理面板（API key、用户、SSO、审计日志、配额、PII 检测），无付费层。提供五种 Docker 镜像：Ollama 本地推理版免 API key，另支持 OpenAI/Gemini/OpenRouter/Cohere 云端模型，支持气隙部署。存储后端可选 SQLite/PostgreSQL/MongoDB。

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

- OpenAI 兼容端点统一接入本地或托管模型，支持 provider 回退与自动选模
- YAML 适配器接入 SQL/NoSQL/向量库/API，带混合检索与重排
- MCP 工具调用、A2A 协调与技能路由的 Agent 托管
- 管理面板内置 SSO、RBAC、PII 检测、配额与审计日志

## 适用场景

- 在自己的基础设施上对私有数据库和文档做自然语言问答
- 需要 API key 管理、SSO 与审计日志的自托管 LLM 网关
- 通过 MCP 工具和 A2A 构建可执行操作的 Agent
- 气隙环境用本地模型部署 AI 服务

## 场景标签

`RAG` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L245: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L250: |**Your choice of models**|Use local or hosted models through one OpenAI-compatible API, with provider fallbacks. 

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 365 --> 382
    line [367, 366, 368, 369, 371, 374, 375, 378, 380, 381, 381]
```

2026-11-27 367 → 2026-12-26 381（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cbca09f800d0` · [字段定义](../../DATASET.md)*
