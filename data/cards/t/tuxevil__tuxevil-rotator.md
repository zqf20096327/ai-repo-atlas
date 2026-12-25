# tuxevil/tuxevil-rotator

⭐ 88 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**多提供商多账号 LLM 代理网关，带配额路由与轮换**

面向使用 AI agent 的开发者的本地 OpenAI 兼容网关：将多个免费额度提供商（Google Antigravity、Antigravity AGY、Ollama Cloud、OpenAI Codex、OpenCode Zen）聚合为单一本地端点，提供多账号负载均衡、按模型配额路由、账号健康评分、Virtual Keys 访问控制与成本审计。支持 agent 引导式安装（docs/agent-install-prompt.md），提供 Docker 镜像与 npm 包。README 明确警告流量代理可能触发提供商 ToS 执行，建议使用低风险账号。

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

- 多账号负载均衡与按模型配额路由（sticky-quota/sequential-quota）
- Virtual Keys 访问控制与成本审计、实时遥测面板
- OpenAI 兼容端点，含图像生成 /v1/images/generations
- 支持 agent 引导安装（OpenCode、Codex、Claude Code 等执行现成提示词）

## 适用场景

- 把多个免费额度账号聚合为单一本地 API 端点供 agent 调用
- 按模型配额自动在多账号间轮换以减少 429 中断
- 通过仪表盘审计各账号请求量、token 与成本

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
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 83 --> 90
    line [84, 85, 86, 87, 88, 89, 88, 88]
```

2026-11-26 84 → 2026-12-25 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fdaeddf2b630` · [字段定义](../../DATASET.md)*
