# schmitech/orbit

⭐ 378 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有数据 RAG、自然语言查询与 agent 接入**

ORBIT（Open Retrieval-Based Inference Toolkit）是自托管的 AI 网关，将数据库、文档和 API 接入通过 YAML 配置的 adapter，对外暴露一个 OpenAI 兼容端点；支持 RAG 检索（含混合检索与重排序）、MCP 工具调用、A2A agent 协调、多模态文档/图像问答与结构化决策输出。内置管理面板提供 API key、用户、SSO、审计日志、配额与成本估算；数据可存 SQLite/PostgreSQL/MongoDB。Docker 镜像捆绑 Ollama 本地推理，也可切换 OpenAI/Gemini/OpenRouter/Cohere 云端模型。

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

- 一个 OpenAI 兼容端点统一本地与托管模型，支持 provider fallback 与自动模型选择
- YAML adapter 接入文件、SQL、NoSQL、向量库与 API，含混合检索与重排序
- 内置 MCP 工具调用、OAuth 登录支持与 A2A agent 协调
- 管理面板集成 SSO、RBAC、PII 检测、审计日志，无付费层级

## 适用场景

- 在自己的基础设施（含离线环境）上自托管私有数据问答
- 用自然语言查询 SQL/NoSQL 数据库和文档
- 为多个 agent 接入统一的 MCP 工具与模型网关
- 构建带流式输出和文件上传的自定义聊天应用

## 场景标签

`模型网关` `RAG` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L9:  **Ask questions across your databases, documents, and APIs through one OpenAI-compatible endpoint.**
> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L245: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19"]
    y-axis "stars" 364 --> 379
    line [365, 366, 367, 366, 368, 369, 371, 374, 375, 378]
```

2026-11-20 365 → 2026-12-19 378（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `be3e9928f759` · [字段定义](../../DATASET.md)*
