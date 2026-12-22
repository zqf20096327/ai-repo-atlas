# ArtificialAnalysis/Tokedex

⭐ 313 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ArtificialAnalysis/Tokedex) · [官网](https://tokedex.artificialanalysis.ai/) · 组织维护

**自托管 LLM 网关与路由器：统一接入任意模型供编码 Agent 使用**

Artificial Analysis 出品的开源路由与令牌管理网关：提供 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 三种 API 格式接入任意模型，按 Artificial Analysis 的智能/速度/成本基准自动选型路由；内置轨迹观测（数据不出第三方）、花费预算与告警、API key 分域、SSO、团队工作区，以及重试与 fallback 模型保障可用性。CLI 安装后由 Agent 引导启动网关，也可 Docker/Kubernetes 部署，提供 Python/TypeScript/Rust SDK 与纯 HTTP 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个接口用任意模型接入 Claude Code、Codex 等编码 Agent
- 基于 Artificial Analysis 基准（智能指数/速度/成本）自动路由选型
- 自托管观测能力，轨迹数据不发送第三方
- 预算告警、API key 分域、SSO 与重试/fallback 模型

## 适用场景

- 在 Claude Code 或自定义 Agent 中切换使用任意厂商模型
- 为团队管理 LLM 花费预算与 API key 权限
- 对 Agent 调用链路做轨迹追踪与调试
- 通过 fallback 模型提高 Agent 可用性

## 场景标签

`模型网关` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L9: Tokedex is the open-source router and token management gateway from Artificial Analysis. It packages what we've lear
> L15: - 🧩 **One interface to use any model in any agent.** Use OpenAI Chat Completions, OpenAI Responses or Anthropic's M
> L16: - 📊 **Routing on Artificial Analysis benchmarks.** Use Artificial Analysis intelligence, speed and cost benchmarks 

## 星数曲线

```mermaid
xychart-beta
    title "ArtificialAnalysis/Tokedex 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 285 --> 315
    line [287, 292, 301, 313]
```

2026-12-19 287 → 2026-12-22 313（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ffb3b7882e4e` · [字段定义](../../DATASET.md)*
