# izzoa/polyrouter

⭐ 26 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/izzoa/polyrouter) · [官网](https://polyrouter.app) · 组织维护

**给 agent 开发者的自托管 LLM 路由网关：统一端点、预算与降级**

自托管的 LLM 路由/网关：agent 经单一端点与单一 key（OpenAI 与 Anthropic 协议兼容，跨协议翻译）访问模型，支持显式优先路由、首个 token 前的 fallback、按日/周/月的原子预算拦截、不可变成本记录与元数据级用量追踪（默认不存 prompt/响应）。提供仪表盘展示成本、provider 健康与路由决策。使用自有 provider key，无抽成、无第三方代理。部署依赖 Docker Compose，开发需 Node 24.x；订阅类 provider 接入存在 ToS 风险提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双协议兼容，跨协议请求翻译
- fallback 仅发生在首个 token 前，不做静默模型切换
- 基于 Redis 原子计数器的预算拦截与不可变成本快照
- 默认仅存元数据，凭据加密存储

## 适用场景

- 多个 agent 共用一个网关端点与密钥接入各家 LLM
- 为团队按 agent 设置日/周/月支出预算与告警
- provider 故障时自动 fallback 并保留成本审计记录

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  A self-hostable LLM router / gateway: OpenAI- and Anthropic-compatible, explicit-first
> L23: polyrouter sits between your AI agents and your LLM providers. Agents use **one** endpoint
> L24: and **one** key. polyrouter picks the model, falls back when a provider fails, enforces

## 星数曲线

```mermaid
xychart-beta
    title "izzoa/polyrouter 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-24"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-25 25 → 2026-12-24 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ef6f6a24f2ea` · [字段定义](../../DATASET.md)*
