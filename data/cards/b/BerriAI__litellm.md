# BerriAI/litellm

⭐ 66,515 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/BerriAI/litellm) · [官网](https://docs.litellm.ai/docs/) · 组织维护

**为团队统一调用 100+ LLM API 的开源 AI 网关**

LiteLLM 提供两种使用形态：Python SDK 直接集成，或以代理服务器形式部署为团队/组织的集中式 AI 网关。统一接口以 OpenAI 格式调用 100+ 提供商，覆盖 chat/completions、embeddings、images、audio、rerank 等端点；网关提供虚拟密钥、费用追踪、guardrails、负载均衡和管理后台。核心含 Rust 原生扩展，提供 litellm 与 litellm-core 两个独立分发。另有企业版分层。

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

- 统一 API 以 OpenAI 格式调用 100+ LLM 提供商
- AI 网关内置虚拟密钥、费用追踪、guardrails、负载均衡与管理后台
- 支持 MCP Gateway、A2A Agent 网关与 Auto Router 自动路由
- Rust 核心运行时 + Python SDK 双分发（litellm / litellm-core）

## 适用场景

- 为团队搭建统一的 LLM 调用网关，管理密钥与费用
- 在不改代码的情况下在多个模型提供商之间切换
- 通过网关让本地开发工具（如 Cursor）接入 MCP 服务器
- 对多个 agent harness 与模型组合运行评测对比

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
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 64220 --> 66685
    line [64425, 64504, 64545, 64617, 64695, 64876, 64946, 64983, 65012, 65060, 65058, 65118, 65226, 65285, 65326, 65390, 65465, 65531, 65608, 65758, 66012, 66187, 66228, 66370, 66428, 66480, 66480]
```

2026-12-04 64,425 → 2027-01-02 66,480（+2,055）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `00f03172c516` · [字段定义](../../DATASET.md)*
