# ax128/AegisGate

⭐ 77 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ax128/AegisGate) · [官网](https://github.com/ax128/AegisGate) · 个人维护 · 中文 README

**自托管 LLM API 安全网关：注入检测、PII 脱敏、输出过滤**

部署在 AI 应用/Agent 与上游 LLM 提供商之间的自托管代理：请求侧执行提示注入检测（正则多层检测、可选语义复审灰区门控）与 50+ 类 PII/密钥脱敏，响应侧按风险评分对 shell 命令、SQL 注入等危险内容做清洗或阻断，并记录结构化审计日志。提供 OpenAI 兼容与 Anthropic Messages 兼容路由、协议互转、基于 token 的多上游路由、Web 管理控制台；Docker Compose 一键部署，支持 SQLite/Redis/PostgreSQL 后端，基线检测在本地运行，不依赖外部 AI 服务。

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

- 提示注入多层检测：正则模式、Unicode/编码攻击、可选语义复审灰区门控
- 50+ 类 PII 与密钥脱敏模式，结构化路由默认凭证子集
- 响应侧风险评分：清洗、阻断或放行，流式响应可中途终止
- MCP 与 Agent SKILL 集成，支持基于 token 的多上游路由

## 适用场景

- 防止敏感数据和 API 密钥泄露给 LLM 提供商
- 在 AI Agent 集群中实时拦截提示注入攻击
- 集中管理各 AI 应用的安全策略并审计 LLM 交互
- 给 Cursor、Claude Code 等编码代理的流量加安全过滤

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Open-source security gateway for LLM API calls** — sits between your AI agents/apps and upstream LLM providers, en
> L9: AegisGate is a self-hosted, pipeline-based security proxy designed to protect LLM API traffic. Point your applicatio
> L18: - **MCP & Agent SKILL Support** — Integrates with Cursor, Claude Code, Codex, Windsurf and other AI coding agents v

## 星数曲线

```mermaid
xychart-beta
    title "ax128/AegisGate 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-20"]
    y-axis "stars" 72 --> 78
    line [73, 74, 75, 76, 77, 77]
```

2026-11-21 73 → 2026-12-20 77（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `cf1e4f94fa08` · [字段定义](../../DATASET.md)*
