# tuxevil/tuxevil-rotator

⭐ 88 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**面向 agent 用户的多提供商多账号 LLM 代理网关**

提供 OpenAI 兼容的本地网关端点，将请求路由到多个免费额度的 LLM 提供商账号：支持多账号负载均衡、按模型配额路由、账号健康评分、Virtual Keys 访问控制与成本审计。最初为 Google Antigravity 的多账号轮换工具，现已泛化为跨提供商轮换层（Google Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen），声明新提供商可在不修改核心引擎逻辑的情况下接入。提供 npm 包、Docker 镜像及面向非开发者的 agent 引导安装文档。README 明确警告使用该代理可能导致账号受到提供商 ToS 处罚（限制、封禁），建议使用一次性账号。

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

- OpenAI 兼容单一本地端点，支持 Chat Completions、Responses 与 Anthropic Messages 线格式
- 多账号负载均衡、按模型配额路由与账号健康评分
- Virtual Keys 访问控制与成本审计、遥测仪表盘
- 提供 agent 引导安装文档（docs/agent-install-prompt.md）与旧版配置自动迁移

## 适用场景

- 让 Codex/Claude Code 等 agent 通过单一端点使用多个免费额度账号
- 按模型配额自动在多个提供商账号间轮换请求
- 对 agent 产生的 token 用量与成本进行审计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Production-ready OpenAI-compatible gateway for multiple free-tier LLM providers.**
> L27: Multi-account load balancing, per-model quota routing, account health scoring, access control with Virtual Keys, an
> L29: Originally built as a multi-account rotator for Google Antigravity. It now generalizes that rotation layer across p

## 星数曲线

```mermaid
xychart-beta
    title "tuxevil/tuxevil-rotator 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09"]
    y-axis "stars" 80 --> 89
    line [81, 82, 83, 82, 84, 85, 86, 87, 88, 88]
```

2026-11-10 81 → 2026-12-09 88（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `986d64d5092f` · [字段定义](../../DATASET.md)*
