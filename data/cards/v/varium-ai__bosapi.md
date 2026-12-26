# varium-ai/bosapi

⭐ 65 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/varium-ai/bosapi) · [官网](https://bosapi.net/) · 组织维护 · 中文 README

**给工程团队的自托管 AI 安全网关：托管密钥、配额与审计**

用 Go + React 构建的自托管 AI 网关控制面：在自有服务器上保管上游 API key 与官方订阅 OAuth 会话，向团队发放带 QPS 限制与滚动预算的受限网关 key，在内存中对凭据类模式脱敏，并按 Request ID 记录审计证据。通过 OpenAI Chat Completions、Responses、Anthropic Messages、Gemini 多协议接口接入 Claude Code、Codex、Cursor、Cline、Gemini CLI 及标准 SDK。社区版限 2 个组织与 10 个网关 key，含 MFA/RBAC 管理台与 5 语言本地化。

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

- 上游密钥与官方订阅 OAuth 会话自托管保管，0% token 加价
- 受限团队 key：按 key 限制模型、QPS 限额与日/月滚动配额熔断
- 内存中凭据脱敏（0 外部 API 调用）与 Request ID 审计证据（7 天过期）
- 多协议路由：Chat Completions / Responses / Anthropic Messages / Gemini 接口

## 适用场景

- 为团队发放受控网关 key，替代在 .env 与笔记本里散落上游主密钥
- 让 Claude Code / Codex / Cursor 等编码代理统一走自有网关
- 跟踪各工具的真实 token 用量并设置预算熔断
- 在提示词转发上游前自动脱敏误粘贴的凭据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The open-source, self-hosted AI gateway for engineering teams and coding agents.
> L35: **BOS API** puts a lightweight Go + React control plane on your own infrastructure:
> L38: - **Built for AI coding agents & multi-protocol routing** — Connect **Claude Code, Codex, Cursor, Cline, Gemini CLI

## 星数曲线

```mermaid
xychart-beta
    title "varium-ai/bosapi 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 0 --> 120
    line [3, 4, 5, 32, 87, 96, 55, 105, 107, 109, 110, 65, 65]
```

2026-11-25 3 → 2026-12-26 65（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5996f366dcea` · [字段定义](../../DATASET.md)*
