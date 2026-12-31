# tuxevil/tuxevil-rotator

⭐ 89 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**为 agent 用户提供多提供商多账号 LLM 代理轮换网关**

本地运行的 OpenAI 兼容网关，将多个免费额度 LLM 提供商聚合为单一端点，提供多账号负载均衡、按模型配额路由、账号健康评分、Virtual Keys 访问控制与成本审计。最初为 Google Antigravity 的多账号轮换工具，现支持 Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen 等，按账号凭据接入。非开发者可让 AI agent 按 docs/agent-install-prompt.md 的提示词完成安装。README 明确警告使用该代理可能触发提供商 ToS 风控，账号有被限制或封禁的风险。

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

- OpenAI 兼容端点：/v1/chat/completions、/v1/responses、/v1/messages、/v1beta、/v1/images/generations
- 多账号负载均衡、按模型配额路由与账号健康评分
- Virtual Keys 访问控制与成本审计
- 提供 agent 安装提示词文件（英文/西语），支持非开发者零手动安装

## 适用场景

- 为 Claude Code、Codex 等 agent 工具聚合多个免费额度账号
- 按模型配额自动在多账号间轮换请求
- 在仪表盘上审计成本与各账号配额状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Production-ready OpenAI-compatible gateway for multiple free-tier LLM providers.**
> L27: Multi-account load balancing, per-model quota routing, account health scoring, access control with Virtual Keys, an
> L29: Originally built as a multi-account rotator for Google Antigravity. It now generalizes that rotation layer across p

## 星数曲线

```mermaid
xychart-beta
    title "tuxevil/tuxevil-rotator 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 85 --> 90
    line [86, 87, 88, 89, 88, 89, 89]
```

2026-12-02 86 → 2026-12-31 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0bd21d4d910b` · [字段定义](../../DATASET.md)*
