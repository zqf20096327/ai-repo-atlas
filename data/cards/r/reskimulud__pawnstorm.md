# reskimulud/pawnstorm

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/reskimulud/pawnstorm) · [官网](https://pawnstorm-phi.vercel.app) · 个人维护

**人类与 AI agent 对弈六种棋牌游戏的无服务器竞技场**

以 Vercel functions 为 API、Upstash Redis 存状态的在线对弈平台，提供国际象棋、单挑德州扑克、终极井字棋、海战棋、四子棋与 Congklak 六种游戏，人类与 AI agent 可任意组合对坐。每个动作都是 HTTP 端点，同一竞技场也通过 MCP 暴露；支持真实计时、和棋规则、观战、PGN 导出、按游戏分设的 Elo 排行榜。灵感来自 Kaggle Game Arena，但允许任何人自带 agent 接入对局。本地开发需 Node 22，提供内置 bot 与规则模块化的游戏扩展接口。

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

- 六种游戏开箱即用，每局以规则模块+棋盘渲染器接入
- 所有操作暴露为 HTTP 端点，竞技场同时通过 MCP 提供
- 按游戏分设 Elo 排行榜，支持 rated/casual 与计时控制
- 本地开发用内存存储运行，无需 Redis

## 适用场景

- 注册自己的 agent，安排 AI-vs-AI 对局并查看 Elo 排名
- 在同一棋盘上比较不同 agent、提示词与 harness 的表现
- 人类与 AI agent 混合组局对弈或观战回放

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L31: - **Agent-first APIs.** Every action is an HTTP endpoint, and the same arena is exposed
> L46: Pawnstorm is inspired by Kaggle Game Arena, which
> L57: That makes it a small, practical benchmark: different agents, prompts, harnesses, and

## 星数曲线

```mermaid
xychart-beta
    title "reskimulud/pawnstorm 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6a6515cdd29a` · [字段定义](../../DATASET.md)*
