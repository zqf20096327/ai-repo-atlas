# tuxevil/tuxevil-rotator

⭐ 88 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tuxevil/tuxevil-rotator) · 个人维护

**多提供商多账号 LLM 代理轮换网关，供 AI agent 接入**

OpenAI 兼容的本地网关，将多个免费额度 LLM 提供商（Google Antigravity、Ollama Cloud、OpenAI Codex、OpenCode Zen）聚合为单一端点：提供多账号负载均衡、按模型的额度路由、账号健康评分、Virtual Key 访问控制与成本审计。提供仪表盘、模型目录动态发现、基准分自动路由与 Playgrounds 测试。非官方工具，README 明确警告可能触发提供商 ToS 风控导致账号受限或封禁。提供非开发者路径：由 AI agent 按 docs/agent-install-prompt.md 完成安装。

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

- OpenAI 兼容单一本地端点，任意 agent 可接入
- 多账号负载均衡与按模型额度路由、账号健康评分
- Virtual Key 访问控制与成本审计
- 提供 AI agent 自动安装提示词（英/西语）

## 适用场景

- 聚合多个免费额度账号轮换使用 LLM
- 为 Claude Code/Codex 等 agent 配置统一模型端点
- 在仪表盘查看额度、成本与路由诊断

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: **Production-ready OpenAI-compatible gateway for multiple free-tier LLM providers.**
> L29: Originally built as a multi-account rotator for Google Antigravity. It now generalizes that rotation layer across f
> L27: Multi-account load balancing, per-model quota routing, account health scoring, access control with Virtual Keys, an

## 星数曲线

```mermaid
xychart-beta
    title "tuxevil/tuxevil-rotator 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-08"]
    y-axis "stars" 80 --> 89
    line [81, 82, 83, 82, 84, 85, 86, 87, 88, 88]
```

2026-11-08 81 → 2026-12-08 88（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6d6e398d1164` · [字段定义](../../DATASET.md)*
