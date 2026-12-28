# schmitech/orbit

⭐ 381 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一端点做私有 RAG、数据问答与 agent**

以 OpenAI 兼容端点形式对外提供的服务，用户通过同一接口查询数据库、文档与 API。管理面板内置监控、API key、用户、审计日志与 MCP 工具管理。通过 YAML 适配器接入 SQL/NoSQL/文件/向量库/API，带混合检索与重排序；支持本地或云端模型、provider 回退、MCP 工具调用、A2A 协调，以及带概率输出的结构化决策。数据存储可选 SQLite/PostgreSQL/MongoDB，支持气隙部署。Docker 镜像分五种 flavor，本地运行需 Python 3.12+ 与 Ollama。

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

- 一个 OpenAI 兼容端点接入文件、SQL、NoSQL、向量库与 API 适配器
- 五种 Docker flavor：Ollama 内置本地推理，另支持 OpenAI/Gemini/OpenRouter/Cohere
- 管理面板含 SSO、角色访问、PII 检测、配额、审计日志与成本估算
- MCP 工具调用与 A2A/异步消息的 agent 协调

## 适用场景

- 用自然语言查询自有 SQL/NoSQL 数据库与文档
- 在内网或气隙环境自托管私有 LLM 网关
- 为多个数据源构建统一 RAG 问答服务
- 集中配置 MCP 工具并路由到专项 agent 技能

## 场景标签

`RAG` `模型网关` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L245: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L250: |**Your choice of models**|Use local or hosted models through one OpenAI-compatible API, with provider fallbacks. 

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-28"]
    y-axis "stars" 365 --> 382
    line [366, 368, 369, 371, 374, 375, 378, 380, 381, 381]
```

2026-11-29 366 → 2026-12-28 381（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `676b0ee41490` · [字段定义](../../DATASET.md)*
