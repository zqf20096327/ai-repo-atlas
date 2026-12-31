# BerriAI/litellm

⭐ 66,428 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/BerriAI/litellm) · [官网](https://docs.litellm.ai/docs/) · 组织维护

**给团队统一调用 100+ LLM 的开源 AI 网关与 Python SDK**

LiteLLM 是开源 AI Gateway：通过 OpenAI 格式的统一接口调用 100+ LLM 提供商，可用作 Python SDK 直接集成，或部署为 Proxy Server 供团队集中使用。提供虚拟密钥、费用追踪、护栏、负载均衡与管理界面，并支持 /chat/completions、/embeddings、/images、/audio、/rerank 等端点，含自动路由、A2A Agent 调用与 MCP 网关功能。核心以 Rust 实现，Python SDK 有独立分发 litellm-core；从源码构建需 Git、uv 与 Rust 工具链。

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

- 统一 OpenAI 格式接口调用 100+ LLM 提供商
- 虚拟密钥、费用追踪、护栏、负载均衡与管理界面
- 支持 A2A Agent 协议与 MCP 工具接入
- 自动路由按提示选择模型

## 适用场景

- 为团队部署统一的 LLM 网关并管理密钥与花费
- 在多家模型提供商之间切换而不改代码
- 将 MCP 服务器与 Agent 接入统一调用入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L46: LiteLLM is an open source AI Gateway that gives you a single, unified interface to call 100+ LLM providers — OpenAI
> L48: Use it as a **Python SDK** for direct library integration, or deploy the **AI Gateway (Proxy Server)** as a central
> L59: - **Production-ready gateway** — virtual keys, spend tracking, guardrails, load balancing, and an admin dashboard o

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/litellm 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 63992 --> 66649
    line [64213, 64324, 64425, 64504, 64545, 64617, 64695, 64876, 64946, 64983, 65012, 65060, 65058, 65118, 65226, 65285, 65326, 65390, 65465, 65531, 65608, 65758, 66012, 66187, 66228, 66370, 66428]
```

2026-12-02 64,213 → 2026-12-31 66,428（+2,215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6b180cb596f7` · [字段定义](../../DATASET.md)*
