# schmitech/orbit

⭐ 383 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：统一入口提供 RAG、自然语言查数与 agent**

ORBIT（Open Retrieval-Based Inference Toolkit）以 Docker 镜像或源码包形式部署，对外暴露 OpenAI 兼容端点，将文件、SQL/NoSQL、向量库与 API 通过 YAML 适配器接入检索（含混合检索与重排），并支持 MCP 工具调用与多模型并行对比。内置管理面板提供 API key、用户、SSO、审计日志、预算与用量监控；数据存储支持 SQLite/PostgreSQL/MongoDB 三种后端。可本地推理（捆绑 Ollama 或 llama.cpp）或接入托管模型 API。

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

- OpenAI 兼容单一端点，支持本地与托管模型及 provider 回退
- YAML 适配器连接文件、SQL、NoSQL、向量库与 API，含混合检索与重排
- 管理面板集成 API key、SSO、审计日志、预算告警与用量监控
- MCP 工具调用与 A2A 多 agent 协调

## 适用场景

- 在企业自有基础设施上用自然语言查询数据库和文档
- 为内部应用提供带密钥管理与审计的统一 LLM 网关
- 离线/隔离环境用本地模型部署 RAG 与 agent 服务
- 同时对比多个模型的回答并对多数据源做交叉分析

## 场景标签

`RAG` `模型网关` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L260: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 367 --> 384
    line [368, 369, 371, 374, 375, 378, 380, 381, 383, 383]
```

2026-12-03 368 → 2027-01-01 383（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fb685c691947` · [字段定义](../../DATASET.md)*
