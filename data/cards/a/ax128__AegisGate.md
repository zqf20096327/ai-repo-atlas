# ax128/AegisGate

⭐ 74 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/ax128/AegisGate) · [官网](https://github.com/ax128/AegisGate) · 个人维护 · 中文 README

**自托管 LLM API 安全网关：过滤请求与响应、脱敏与审计**

以代理形式部署在 AI 应用/Agent 与上游 LLM 之间，对请求与响应双向执行策略：多层提示注入检测（正则、可选语义审查、Unicode/编码攻击检测）、50+ 类别的 PII/密钥脱敏、高危响应脱敏与阻断、结构化审计与风险评分。提供 OpenAI 兼容与 Anthropic Messages 路由、Anthropic↔OpenAI 协议转换、基于 token 的多上游路由、内置 Web 管理台。Docker Compose 一键部署，支持 SQLite/Redis/PostgreSQL 存储，核心检测本地运行，语义审查为可选外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求/响应双向过滤：注入检测、PII 脱敏、危险命令阻断、输出脱敏
- OpenAI 兼容路由 + Anthropic↔OpenAI 协议转换，应用改 baseUrl 即接入
- 基于 token 的多上游路由与白名单控制，内置 Web 管理台
- 核心过滤器本地运行，语义审查为可配置的可选阶段

## 适用场景

- 阻止敏感数据（API key、PII、内部 URL）外泄给 LLM 提供商
- 为团队所有 AI Agent 流量集中部署安全策略与审计
- 给 Cursor、Claude Code 等编码代理做透明代理防护
- 对 MCP 工具调用做恶意调用与越权防护

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Open-source security gateway for LLM API calls** — sits between your AI agents/apps and upstream LLM providers, en
> L9: AegisGate is a self-hosted, pipeline-based security proxy designed to protect LLM API traffic. Point your applicatio
> L16: - **OpenAI-Compatible + Anthropic Messages API** — Drop-in routes for `/v1/chat/completions`, `/v1/responses`, `/v1

## 星数曲线

```mermaid
xychart-beta
    title "ax128/AegisGate 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-30", "2026-12-01"]
    y-axis "stars" 69 --> 75
    line [70, 71, 70, 73, 74, 74]
```

2026-10-29 70 → 2026-12-01 74（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5e4458ba47a3` · [字段定义](../../DATASET.md)*
