# einfachllm/einfachllm

⭐ 4 · Rust · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/einfachllm/einfachllm) · [官网](https://einfachllm.github.io/einfachllm/) · 组织维护

**给企业团队提供 AI 流量统一入口的自托管网关**

用 Rust 编写的单二进制自托管 AI 网关：应用的请求经它路由到各家模型服务商或本地运行时，而非直连。提供 OpenAI/Anthropic/Gemini 兼容端点、跨服务商 fallback 与重试、MCP 与 A2A 代理网关、按成员/团队的预算与限流、提示词与响应的 guardrails、防篡改审计日志及区域出口管控。SQLite 单机，Postgres 支持多副本，AGPL-3.0 许可，另提供商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制包含 /v1 API、admin SPA、MCP 与 A2A 网关
- 兼容 OpenAI、Anthropic 原生 /v1/messages 与 Gemini generateContent 端点
- 版本化预算与限流策略、紧急停用、hash 链审计日志
- 按区域的路由管控与 OIDC/SCIM/RBAC 企业访问功能

## 适用场景

- 集中管理公司内散落的各家服务商 API key
- 控制并追踪各团队的 AI 花费
- 向客户证明提示词与数据留在 EU 区域
- 让成员使用 Claude Code 等工具而不分发服务商密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: **einfachllm is one front door for all of your company's AI traffic.** You run
> L47: OpenAI) or a local runtime such as Ollama. einfachllm routes to models; it does
> L55: - **OpenAI-compatible, plus the native shapes.** `/v1/chat/completions`,

## 星数曲线

```mermaid
xychart-beta
    title "einfachllm/einfachllm 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5cd10d5383c2` · [字段定义](../../DATASET.md)*
