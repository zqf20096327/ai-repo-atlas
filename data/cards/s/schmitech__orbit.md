# schmitech/orbit

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://github.com/schmitech/orbit) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言数据访问与工具调用 Agent**

ORBIT（Open Retrieval-Based Inference Toolkit）以 Apache 2.0 单一许可发布，将 AI 网关、检索引擎与 Agent 托管合并为一个项目。通过 YAML 配置的适配器连接文件、SQL（9 种方言）、NoSQL、向量库、REST/GraphQL 与 MCP 工具，对外提供统一的 OpenAI 兼容 API；支持自动模型选择与提供商回退、混合检索与重排、A2A Agent 协调，并内置 SSO、RBAC、PII 检测、审核、配额、审计日志与管理界面。可自托管于本地或私有云，包括使用本地模型的气隙部署。安装提供 Docker 多 flavor 镜像或源码 tarball（Python 3.12+，本地运行需 Ollama）。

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

- 一个 OpenAI 兼容 API 接入本地或托管模型，带自动模型选择与提供商回退
- YAML 配置适配器连接 SQL/NoSQL/向量库/文件/REST/GraphQL，含混合检索与重排
- MCP 工具调用、技能路由与 A2A Agent 协调
- 内置 SSO、RBAC、PII 检测、审核、配额、审计日志与管理界面

## 适用场景

- 在自有基础设施上对私有文档与数据库做问答与分析
- 气隙环境用本地模型部署 RAG 服务
- 通过统一网关管理多模型接入、密钥、配额与审计
- 构建调用 MCP 工具的 Agent 应用

## 场景标签

`AI 助手` `RAG` `数据分析` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  **The self-hosted AI gateway for RAG, agents, and natural-language data access.**
> L37: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L43: |**Agents that take action**|Connect MCP tools, route requests to specialized skills, and coordinate agents through

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 361 --> 376
    line [362, 363, 364, 365, 366, 367, 366, 368, 369, 371, 374, 375, 375]
```

2026-11-11 362 → 2026-12-10 375（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f773fbd39c92` · [字段定义](../../DATASET.md)*
