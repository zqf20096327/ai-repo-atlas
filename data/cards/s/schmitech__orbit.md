# schmitech/orbit

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言查数与 agent 托管**

ORBIT（Open Retrieval-Based Inference Toolkit）将 AI 网关、检索引擎与 agent 宿主集成在单个 Apache 2.0 项目中：通过 YAML 配置适配器接入文件、SQL（9 种方言）、NoSQL、向量库、REST/GraphQL 与 MCP 工具，经统一的 OpenAI 兼容 API 暴露，支持本地或托管模型、自动模型选择与 provider 回退。内置混合检索与重排、SSO、RBAC、PII 检测、配额、审计日志与管理界面，支持本地/私有云/气隙部署。面向需要在自有基础设施上对接私有数据与多模型的组织。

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

- 一个 OpenAI 兼容 API 统一访问本地与托管模型，带自动模型选择与 provider 回退
- YAML 配置的适配器接入 SQL/NoSQL/向量库/文件/MCP 工具，含混合检索与重排
- 内置 SSO、角色权限、PII 检测、审核、配额、审计日志与成本估算及管理界面
- 支持气隙环境部署，Docker 提供 5 种模型 flavor 镜像

## 适用场景

- 在私有基础设施上对 PDF、数据库做自然语言问答
- 为团队搭建统一的 LLM 网关并管理 API key、配额与审计
- 通过 MCP 工具与 A2A 编排工具调用型 agent
- 用结构化概率输出做请求路由、工单分诊与内容审核

## 场景标签

`RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  **The self-hosted AI gateway for RAG, agents, and natural-language data access.**
> L10:  Point it at your PDFs, SQL/NoSQL databases, vector stores, or MCP tools, and talk to all of them through one OpenA
> L37: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-14"]
    y-axis "stars" 363 --> 376
    line [364, 365, 366, 367, 366, 368, 369, 371, 374, 375, 375]
```

2026-11-15 364 → 2026-12-14 375（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `cfe04cdc6794` · [字段定义](../../DATASET.md)*
