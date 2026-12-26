# BerriAI/litellm

⭐ 66,012 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/BerriAI/litellm) · [官网](https://docs.litellm.ai/docs/) · 组织维护

**自托管 AI 网关：统一 OpenAI 格式调用 100+ 家 LLM 提供商**

LiteLLM 提供两种使用形态：Python SDK（litellm 包，直接在代码中调用 100+ 提供商）与可自托管的 AI Gateway 代理服务器（统一入口、虚拟密钥、花费追踪、guardrails、负载均衡与管理面板）。支持 /chat/completions、/responses、/embeddings、/images、/audio、/rerank 等端点；含 Auto Router 自动选型、A2A 协议代理、MCP 网关（可将 MCP 服务器接入任意 LLM）、Agent Harness（跑 Claude Code/Codex 等）与 agent 评测函数。README 另列出企业版与托管代理服务。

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

- Python SDK 与代理服务器两种形态，统一 OpenAI 格式调用 100+ 提供商
- 代理服务器提供虚拟密钥、花费追踪、guardrails、负载均衡与管理面板
- MCP Gateway：MCP 服务器可接入任意 LLM，兼容 Cursor IDE 配置
- Auto Router 按提示自动选择模型；A2A 协议接入 LangGraph/Vertex AI Agent Engine 等

## 适用场景

- 为团队搭建统一的 LLM 调用入口，集中管理密钥与预算
- 不重写代码即可在多个模型提供商之间切换
- 通过网关把 MCP 工具与多家模型连接起来
- 给 Claude Code、Codex 等 agent CLI 换接任意后端模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L43: LiteLLM is an open source AI Gateway that gives you a single, unified interface to call 100+ LLM providers — OpenAI
> L56: - **Production-ready gateway** — virtual keys, spend tracking, guardrails, load balancing, and an admin dashboard o
> L108: ### AI Gateway (Proxy Server)

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 63768 --> 66216
    line [63972, 64039, 64081, 64126, 64213, 64324, 64425, 64504, 64545, 64617, 64695, 64876, 64946, 64983, 65012, 65060, 65058, 65118, 65226, 65285, 65326, 65390, 65465, 65531, 65608, 65758, 66012]
```

2026-11-27 63,972 → 2026-12-26 66,012（+2,040）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1816dd881404` · [字段定义](../../DATASET.md)*
