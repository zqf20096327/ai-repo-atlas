# atopos31/llmio

⭐ 326 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/atopos31/llmio) · 个人维护 · 中文 README

**面向 LLM 客户端的统一网关：负载均衡、日志与费用追踪**

Go 编写的 LLM 负载均衡网关，为 openclaw、Claude Code、Codex、Gemini CLI、Cherry Studio、Open WebUI 等客户端提供统一 REST API。支持 OpenAI/Anthropic/Gemini 多协议接入与自动协议桥接（OpenAI ⇄ Anthropic 含流式事件），按权重/优先级调度并按工具调用、结构化输出、多模态能力路由。内置 React 管理台覆盖仪表盘、用量分析、请求日志、会话对比、配额、访问密钥等；每条请求记录 TraceID、延迟分解、token 用量并按可配置单价（CNY/USD）计算费用。数据持久化为纯 Go SQLite，提供 Docker 与发布包部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 兼容 OpenAI Chat Completions/Responses、Gemini Native、Anthropic Messages，支持流式透传
- 协议桥接层在 OpenAI 与 Anthropic 间自动翻译请求体与流式事件，无法承载的字段被拒绝或逐字段记录
- 加权/优先级两种调度策略，可按工具调用、结构化输出、多模态能力路由
- 可观测性：TraceID、延迟分解、TPS、token 用量与按百万 token 单价计算的单请求费用

## 适用场景

- 把多个模型服务聚合为一个统一入口供多个 LLM 客户端使用
- 按权重在多个上游间分流并做故障隔离与熔断
- 追踪团队各密钥、各模型的调用日志与费用
- 对比同一会话在不同请求下的响应日志

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: LLMIO is a Go-based LLM load‑balancing gateway that provides a unified REST API, weighted scheduling, observability,
> L29: - **Unified API**: Compatible with OpenAI Chat Completions, OpenAI Responses, Gemini Native, and Anthropic Messages
> L44: - **Observability**: Every request is recorded with TraceID, latency breakdown (proxy / first-chunk / completion ti

## 星数曲线

```mermaid
xychart-beta
    title "atopos31/llmio 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 321 --> 328
    line [323, 324, 322, 323, 324, 325, 326, 327, 326, 326]
```

2026-11-30 323 → 2026-12-29 326（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c4ce764e9e7d` · [字段定义](../../DATASET.md)*
