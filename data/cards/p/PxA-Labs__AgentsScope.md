# PxA-Labs/AgentsScope

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PxA-Labs/AgentsScope) · 组织维护

**自托管的多智能体流水线可观测性仪表盘**

面向多智能体 AI 流水线的轻量级自托管可观测性工具：通过在代码中加入两行回调（AgentScopeCallback）即可在本地仪表盘查看实时事件流、Agent DAG 调用层级图、token 用量与估算成本、会话历史与对比。架构为 Python SDK + FastAPI 服务器 + Next.js UI，存储默认 SQLite，可切换 PostgreSQL。支持 LangChain/CrewAI/AutoGen/LlamaIndex 集成与 OpenAI/Anthropic/Gemini SDK 自动插桩，提供成本预算熔断、数据保留策略、可选 API key 认证。定位为开发阶段的本地调试工具（FAQ 声明非生产就绪），SDK 尚未发布到 PyPI，需从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两行 Python 回调接入，本地仪表盘实时展示事件与 DAG 图
- token/成本追踪与 budget_limit_usd 超支熔断
- 集成 LangChain/CrewAI/AutoGen/LlamaIndex，并自动插桩 OpenAI/Anthropic/Gemini SDK
- 自托管、无云端依赖，默认 SQLite 零配置，支持 docker compose 一键启动

## 适用场景

- 开发阶段调试多智能体流水线，查看调用层级与错误日志
- 追踪每次调用与整个会话的 token 用量和成本
- 对比两次会话运行结果，浏览历史会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L30: **AgentScope** is a lightweight, open-source, self-hosted observability dashboard designed specifically for multi-a
> L65: - **Integrations** — LangChain, CrewAI, AutoGen and LlamaIndex (docs/INTEGRATIONS.md); OpenAI, Anthropic and Gemini

## 星数曲线

```mermaid
xychart-beta
    title "PxA-Labs/AgentsScope 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-25 20 → 2026-12-24 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `0c2b0078c3d3` · [字段定义](../../DATASET.md)*
