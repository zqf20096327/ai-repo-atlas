# BerriAI/litellm

⭐ 65,758 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/BerriAI/litellm) · [官网](https://docs.litellm.ai/docs/) · 组织维护

**统一调用 100+ LLM API 的 AI 网关与 Python SDK**

提供 Python SDK 与可自托管的 Proxy Server（AI Gateway）两种形态，用 OpenAI 格式统一调用 100+ 供应商的 API，覆盖 chat/completions、embeddings、images、audio、rerank 等端点；网关侧提供虚拟密钥、花费追踪、guardrails、负载均衡与管理后台，另支持 Auto Router 自动选型、A2A Agent 接入与 MCP 工具桥接。面向需要集中管理团队内多供应商 LLM 调用的开发者与组织。核心依赖各供应商的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,373 位贡献者
- 涨星:近 1 天 **+70**(自 20261016 起算)
- 安装:pypi 包 `dist` 月下载 929
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 以 OpenAI 兼容格式统一调用 100+ LLM 供应商，另支持原生格式
- AI Gateway 提供虚拟密钥、花费追踪、guardrails、负载均衡与管理后台
- 支持 MCP Gateway 将 MCP 服务器接入 /chat/completions 调用
- 支持 A2A 协议接入外部 Agent（LangGraph、Vertex AI Agent Engine 等）

## 适用场景

- 为团队搭建统一的 LLM 网关，集中管理密钥与花费
- 在多家模型供应商之间切换而无需改写调用代码
- 通过负载均衡和虚拟密钥管理生产环境的 LLM 调用
- 将 MCP 工具服务器接入 LLM 调用流程

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: LiteLLM is an open source AI Gateway that gives you a single, unified interface to call 100+ LLM providers — OpenAI
> L45: Use it as a **Python SDK** for direct library integration, or deploy the **AI Gateway (Proxy Server)** as a central
> L56: - **Production-ready gateway** — virtual keys, spend tracking, guardrails, load balancing, and an admin dashboard o

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 63597 --> 65790
    line [63779, 63910, 63972, 64039, 64081, 64126, 64213, 64324, 64425, 64504, 64545, 64617, 64695, 64876, 64946, 64983, 65012, 65060, 65058, 65118, 65226, 65285, 65326, 65390, 65465, 65531, 65608]
```

2026-11-25 63,779 → 2026-12-24 65,608（+1,829）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ff537a1ae972` · [字段定义](../../DATASET.md)*
