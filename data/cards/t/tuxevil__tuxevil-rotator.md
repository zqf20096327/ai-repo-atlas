# tuxevil/tuxevil-rotator

⭐ 88 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**多提供商多账号 AI 代理轮换网关：配额路由与成本审计**

以本地单一端点形式提供 OpenAI 兼容网关，任何 agent 客户端均可接入；功能包括多账号负载均衡、按模型配额路由、账号健康评分、Virtual Keys 访问控制与成本审计。最初为 Google Antigravity 的多账号轮换工具，现泛化为跨提供商轮换层（Google Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen）。README 明确警告该非官方代理可能触发提供商 ToS 执行，导致账号受限或封禁。面向非开发者提供 agent 安装提示文档。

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

- 多账号负载均衡与按模型配额路由，单账号亦可使用
- Virtual Keys 访问控制与成本审计
- 支持 Google Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen 等提供商
- 提供 agent 安装提示文档（docs/agent-install-prompt.md，英文与西班牙文）

## 适用场景

- 为多个 AI agent 客户端提供统一的本地 OpenAI 兼容端点
- 在多个免费额度账号间轮换以跟踪配额
- 审计通过网关的请求成本与 token 用量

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
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-24", "2026-12-27"]
    y-axis "stars" 83 --> 90
    line [84, 85, 86, 87, 88, 89, 88, 88]
```

2026-11-28 84 → 2026-12-27 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a4e3a62a1dcd` · [字段定义](../../DATASET.md)*
