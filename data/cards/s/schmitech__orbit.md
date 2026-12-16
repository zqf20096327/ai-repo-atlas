# schmitech/orbit

⭐ 375 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一 API 接入私有 RAG、数据访问与工具调用代理**

ORBIT（Open Retrieval-Based Inference Toolkit）将 AI 网关、检索引擎与 Agent 宿主整合为一个 Apache 2.0 项目：通过 YAML 配置的适配器连接文件、SQL（9 种方言）、NoSQL、向量库、REST/GraphQL 与 MCP 工具，经一个 OpenAI 兼容 API 提供服务，支持本地或托管模型、自动模型选择与供应商回退。内置 SSO、RBAC、PII 检测、配额、审计日志与管理界面。提供 Docker 多风味镜像（Ollama/OpenAI/Gemini/OpenRouter/Cohere）与本地 tarball 安装（Python 3.12+），并附 orbit-cli 与 OrbitChat 客户端。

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

- YAML 配置适配器接入文件、SQL/NoSQL、向量库、REST/GraphQL 与 MCP 工具
- 一个 OpenAI 兼容 API 使用本地或托管模型，含自动模型选择与供应商回退
- 支持 A2A 协调、技能路由与多模型同时对话的三角互证
- 内置 SSO、RBAC、PII 检测、配额、审计日志与管理面板

## 适用场景

- 在自己的基础设施上对 PDF 和数据库做私有问答与检索
- 通过统一 API 网关接入多个模型供应商并做回退切换
- 给 Agent 接入 MCP 工具并做权限与审计管理
- 对路由、工单分诊、内容审核做带概率的结构化实时决策

## 场景标签

`AI 助手` `聊天机器人` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9:  **The self-hosted AI gateway for RAG, agents, and natural-language data access.**
> L42: |**Your choice of models**|Use local or hosted models through one OpenAI-compatible API, with automatic model selec
> L260: ORBIT is licensed under the Apache License 2.0.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-16"]
    y-axis "stars" 363 --> 376
    line [364, 365, 366, 367, 366, 368, 369, 371, 374, 375, 375]
```

2026-11-17 364 → 2026-12-16 375（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8c0a56e2724a` · [字段定义](../../DATASET.md)*
