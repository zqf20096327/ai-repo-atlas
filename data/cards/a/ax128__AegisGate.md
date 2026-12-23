# ax128/AegisGate

⭐ 77 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ax128/AegisGate) · [官网](https://github.com/ax128/AegisGate) · 个人维护 · 中文 README

**面向 LLM API 的自托管安全网关：注入检测、PII 脱敏与审计**

AegisGate 是自托管的流水线式安全代理，部署在 AI 应用/代理与上游 LLM 服务商之间，对请求与响应双向过滤：多层级提示注入检测（正则、可选语义审查、Unicode/编码攻击）、50+ 类 PII 与密钥脱敏、危险响应（shell 命令、SQL 注入等）的脱敏或阻断、结构化审计日志与风险评分。提供 OpenAI 兼容路由、Anthropic Messages 路由及协议互转、基于 token 的多上游路由与内置 Web 管理控制台。核心过滤本地运行，语义审查为可选外部服务。推荐 Docker Compose 部署，支持 SQLite/Redis/PostgreSQL 后端与 Caddy TLS。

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

- 请求/响应双向过滤：注入检测、PII 脱敏、危险输出处理
- OpenAI 兼容路由与 Anthropic↔OpenAI 协议互转
- 基于 token 的多上游路由与密钥轮换
- 内置 Web 管理控制台与审计搜索

## 适用场景

- 防止敏感数据（PII、API key、内部 URL）泄露给 LLM 服务商
- 对 AI agent 流量实时检测并阻断提示注入攻击
- 集中管理安全策略而非在每个应用内重复实现
- 对 LLM 交互做结构化审计与风险追踪

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Open-source security gateway for LLM API calls** — sits between your AI agents/apps and upstream LLM providers, en
> L9: AegisGate is a self-hosted, pipeline-based security proxy designed to protect LLM API traffic. Point your applicatio
> L16: - **OpenAI-Compatible + Anthropic Messages API** — Drop-in routes for `/v1/chat/completions`, `/v1/responses`, `/v1

## 星数曲线

```mermaid
xychart-beta
    title "ax128/AegisGate 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-11-24 73 → 2026-12-23 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `366f424ad7de` · [字段定义](../../DATASET.md)*
