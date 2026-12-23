# BerriAI/litellm

⭐ 65,531 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/BerriAI/litellm) · [官网](https://docs.litellm.ai/docs/) · 组织维护

**为团队提供统一接口调用 100+ LLM 的开源 AI 网关**

LiteLLM 是一个开源 AI 网关，以统一接口调用 100+ LLM 提供商，支持 OpenAI 格式或原生格式请求。提供两种使用方式：Python SDK 直接集成，或部署 AI Gateway（Proxy Server）作为团队集中服务。内置虚拟密钥、费用追踪、guardrails、负载均衡与管理后台；支持 /chat/completions、/responses、/embeddings、/images、/audio、/batches、/rerank、/a2a、/messages 等端点，并可作为 MCP 网关连接 MCP 服务器。核心为 Rust 实现，附 Python SDK。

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

- 统一 API 调用 100+ LLM 提供商，OpenAI 格式兼容可切换提供商无需重写代码
- AI Gateway 提供 virtual keys、费用追踪、guardrails、负载均衡与管理后台
- 支持 MCP 网关、A2A Agent 调用与 Auto Routing 自动选模型
- 另提供独立 litellm-core 分发包（无可选 extras/CLI/仪表盘）

## 适用场景

- 团队统一管理多 LLM 提供商的接入与费用
- 用 OpenAI SDK 代码在不改写的情况下切换模型提供商
- 通过网关给 Cursor IDE 等工具接入 MCP 工具
- 在任意模型上运行 Claude Code、Codex 等 agent CLI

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
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 63531 --> 65712
    line [63712, 63779, 63910, 63972, 64039, 64081, 64126, 64213, 64324, 64425, 64504, 64545, 64617, 64695, 64876, 64946, 64983, 65012, 65060, 65058, 65118, 65226, 65285, 65326, 65390, 65465, 65531]
```

2026-11-24 63,712 → 2026-12-23 65,531（+1,819）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `aa3a5e83445a` · [字段定义](../../DATASET.md)*
