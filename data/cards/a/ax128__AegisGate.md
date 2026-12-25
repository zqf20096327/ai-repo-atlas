# ax128/AegisGate

⭐ 77 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ax128/AegisGate) · [官网](https://github.com/ax128/AegisGate) · 个人维护 · 中文 README

**给 AI agent/应用加安全网关：过滤 LLM 请求与响应**

自托管的管道式安全代理，部署在应用与上游 LLM 之间，对请求和响应双向过滤：多层级提示注入检测（正则、可选语义审查、Unicode/编码攻击）、50+ 类别的 PII/密钥脱敏、危险响应净化（shell/SQL 注入载荷）与结构化审计日志。提供 OpenAI 兼容路由、Anthropic Messages API 及双向协议转换，可作 AI 编码 agent 的 drop-in 代理。通过 Docker Compose 一键部署，默认 SQLite，可选 Redis/PostgreSQL，内置 Web 管理控制台；核心过滤本地运行，语义审查为可选外部服务。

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

- 请求/响应双向过滤：注入检测、PII 脱敏、危险输出净化与风险评分
- OpenAI 兼容 + Anthropic Messages API，支持两种协议在线转换
- MCP 与 Agent SKILL 集成，接入 Cursor/Claude Code/Codex 等 agent
- 内置 Web 管理台：token 管理、安全规则 CRUD、审计检索与配置回滚

## 适用场景

- 防止 API 密钥、内部 URL 等敏感数据泄露给 LLM 提供商
- 为团队的 AI agent 统一拦截提示注入攻击
- 集中管理安全策略，替代在每个 AI 应用里重复实现
- 对 LLM 交互做结构化日志审计与风险追踪

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Open-source security gateway for LLM API calls** — sits between your AI agents/apps and upstream LLM providers, en
> L13: AegisGate is a self-hosted, pipeline-based security proxy designed to protect LLM API traffic. Point your applicati
> L22: - **MCP & Agent SKILL Support** — Integrates with Cursor, Claude Code, Codex, Windsurf and other AI coding agents v

## 星数曲线

```mermaid
xychart-beta
    title "ax128/AegisGate 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-25"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-11-26 73 → 2026-12-25 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `445c8146e0ff` · [字段定义](../../DATASET.md)*
