# radicalbit/radicalbit-ai-gateway

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/radicalbit/radicalbit-ai-gateway) · [官网](https://docs.ai-gateway.radicalbit.ai/) · 组织维护

**面向开发者的 LLM 网关：统一代理模型并提供护栏与路由**

一个 LLM 代理网关，提供护栏、限流、多策略路由、语义缓存、MCP 代理与端到端请求追踪，全部通过 UI 配置，内置可从自然语言描述生成 YAML 的 AI 助手。路由支持关键词、token 数、时间、预算、LLM 分类与语义相似度等策略；护栏在请求到达模型前执行 PII 检测、提示注入检查与 LLM 评审。需 Docker、Docker Compose 与至少一个模型提供商的 API key，网关经 Docker Compose 启动后运行在 localhost:9000。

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

- 多种路由策略：关键词、token 长度、时间、预算、LLM 分类、语义相似度
- 网关侧护栏：Presidio PII 检测/脱敏、模式匹配、LLM 评审
- 语义与精确缓存、限流/token/预算限制、跨提供商模型回退
- MCP 代理：多上游服务器合并到单一端点，支持工具命名空间与凭据隔离

## 适用场景

- 为多个应用统一代理并管控 LLM 调用的成本与用量
- 在网关层拦截含 PII 或提示注入的请求
- 按预算或时段自动在不同模型间切换
- 将多个 MCP 服务器统一暴露为一个端点

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L15: An LLM proxy with guardrails, rate limiting, multi-strategy routing, semantic caching, MCP proxy and end-to-end req
> L193: |**Providers**|Native|OpenAI, Anthropic, Google Gemini, DeepSeek, Mistral, Azure OpenAI|

## 星数曲线

```mermaid
xychart-beta
    title "radicalbit/radicalbit-ai-gateway 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 71 --> 73
    line [72, 72]
```

2026-11-06 72 → 2026-12-06 72（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8dfc25bfee4c` · [字段定义](../../DATASET.md)*
