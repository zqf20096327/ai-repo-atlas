# tuxevil/tuxevil-rotator

⭐ 89 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**多提供商多账号 AI 代理轮换网关：聚合免费额度统一本地端点**

OpenAI 兼容的本地网关，将多个免费额度 LLM 提供商聚合为单一端点，供 agent 调用。核心机制包括多账号负载均衡、按模型配额路由（sticky-quota/sequential-quota 等策略）、账号健康评分、Virtual Keys 访问控制与成本审计。最初为 Google Antigravity 的多账号轮换工具，现已泛化为可插拔提供商的轮换层。README 警告该非官方代理可能触发提供商 ToS 风控导致账号受限或封禁，建议使用低风险账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容单一本地端点，支持多账号负载均衡与按模型配额路由
- 接入 Google Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen 等提供商
- 账号健康评分、Virtual Keys 访问控制与成本审计
- 非开发者可通过 AI agent 按 docs/agent-install-prompt.md 自动安装

## 适用场景

- 为 Claude Code/Codex 等 agent CLI 聚合多个免费账号额度
- 单账号下统一管理多提供商配额并路由请求
- 通过仪表盘审计 token 用量与成本节省

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Production-ready OpenAI-compatible gateway for multiple free-tier LLM providers.**
> L27: Multi-account load balancing, per-model quota routing, account health scoring, access control with Virtual Keys, an
> L29: Originally built as a multi-account rotator for Google Antigravity. It now generalizes that rotation layer across p

## 星数曲线

```mermaid
xychart-beta
    title "tuxevil/tuxevil-rotator 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18"]
    y-axis "stars" 81 --> 90
    line [82, 84, 85, 86, 87, 88, 89, 89]
```

2026-11-19 82 → 2026-12-18 89（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `71af25842081` · [字段定义](../../DATASET.md)*
