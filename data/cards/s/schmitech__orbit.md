# schmitech/orbit

⭐ 383 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/schmitech/orbit) · [官网](https://schmitech.ai) · 组织维护

**自托管 AI 网关：私有 RAG、自然语言数据访问与 agent 工具调用**

ORBIT（Open Retrieval-Based Inference Toolkit）是一个 Apache 2.0 的自托管 AI 网关，将 RAG、agent 托管与自然语言数据访问整合到一个 OpenAI 兼容端点后。用户通过 YAML 配置适配器连接文件、SQL、NoSQL、向量库和 API，经统一端点用本地或托管模型提问；支持 MCP 工具调用、A2A 多 agent 协作、结构化决策输出。内置监控、API key、用户管理、审计日志与预算控制的 admin UI。提供多种 Docker 镜像（内置 Ollama/llama.cpp 或对接 OpenAI/Gemini 等云 API），支持气隙部署。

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

- 一个 OpenAI 兼容端点统一查询文件、SQL、NoSQL、向量库与 API，支持混合检索与重排序
- 本地（Ollama/llama.cpp）与托管（OpenAI/Gemini/OpenRouter/Cohere）多后端可切换，支持 provider fallback 与自动模型选择
- MCP 工具调用、技能路由、A2A 多 agent 协作
- 内置 SSO、RBAC、PII 检测、审计日志、预算与成本告警，无付费门槛

## 适用场景

- 在自己的基础设施（含气隙环境）上部署私有 RAG 问答
- 用自然语言查询公司数据库、文档和 API
- 为团队统一管理 LLM 接入的 key、配额、预算与审计
- 构建调用 MCP 工具并协同执行的 agent 应用

## 场景标签

`RAG` `模型网关` `数据分析` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Self-hosted AI gateway for RAG, agents, and natural-language data access. Works with local or hosted models.
> L260: An AI gateway, retrieval engine, and agent host in one Apache 2.0 project, with no gated features.
> L296: |**Build agents**|MCP tools · Automatic skill routing · A2A · Adapter creation|

## 星数曲线

```mermaid
xychart-beta
    title "schmitech/orbit 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 365 --> 384
    line [366, 368, 369, 371, 374, 375, 378, 380, 381, 383, 383]
```

2026-12-02 366 → 2026-12-31 383（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5729ba2671f9` · [字段定义](../../DATASET.md)*
