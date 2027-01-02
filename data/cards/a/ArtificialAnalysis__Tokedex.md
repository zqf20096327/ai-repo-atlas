# ArtificialAnalysis/Tokedex

⭐ 365 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ArtificialAnalysis/Tokedex) · [官网](https://tokedex.artificialanalysis.ai/) · 组织维护

**自托管 LLM 网关与路由器：让任意 agent 使用任意模型**

Artificial Analysis 开源的模型路由与 token 管理网关：以 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages API 统一接口接入任意模型，按 Artificial Analysis 的智能、速度与成本基准自动选型，并提供追踪观测、支出预算与告警、SSO 与团队工作区、重试与回退等机制。提供 CLI、npm/npx/cargo/uv 安装方式，支持 Docker 与 Kubernetes 部署，数据不出本地第三方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口在 Claude Code、Codex 或自定义 agent 中使用任意模型
- 基于 Artificial Analysis 基准（智能/速度/成本）自动路由选型
- 会话追踪观测、支出预算与 API key 作用域管理
- 智能重试与回退模型提升可用性

## 适用场景

- 在 Claude Code 中切换使用其他厂商模型
- 为团队编码 agent 设置月度支出预算与用量观测
- 部署自托管网关统一管理多个推理提供商

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9: Tokedex is the open-source router and token management gateway from Artificial Analysis. It packages what we've lear
> L29: - 🧩 **One interface to use any model in any agent.** Use OpenAI Chat Completions, OpenAI Responses or Anthropic's M
> L30: - 📊 **Routing on Artificial Analysis benchmarks.** Use Artificial Analysis intelligence, speed and cost benchmarks 

## 星数曲线

```mermaid
xychart-beta
    title "ArtificialAnalysis/Tokedex 星数(近 14 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 280 --> 366
    line [287, 292, 301, 313, 322, 333, 337, 338, 339, 342, 355, 357, 359, 359]
```

2026-12-19 287 → 2027-01-02 359（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ac755398bdb7` · [字段定义](../../DATASET.md)*
