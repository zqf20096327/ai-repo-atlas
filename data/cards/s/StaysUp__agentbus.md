# StaysUp/agentbus

⭐ 93 · Go · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/StaysUp/agentbus) · [官网](https://agentbus.art) · 组织维护

**统一管控多家编码 agent 的网关：记录每次模型调用与成本**

运行在编码 agent 与模型厂商之间的中间件：启动用户已有的 agent（Claude Code、Codex、Antigravity、OpenCode 或任意 OpenRouter 模型），跨厂商互相提问、委派任务与互查工作，回答回到同一会话。逐条记录每次模型调用的发送内容、回复与成本，全部数据留在本机。会话支持 Copy（文件夹副本中改动，审阅后 Apply/Discard）与 Direct 两种模式；通过 Connect 统一接管订阅登录，API key 存本机仅注入对应厂商调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨厂商 agent 协作：互相提问、接任务、检查对方工作
- 逐调用记录：发送内容、回复与成本全部留档
- Copy 会话在文件夹副本工作，审阅后 Apply 或 Discard
- OpenRouter key 可让 Claude Code 背后运行任意模型

## 适用场景

- 在一个界面集中运行和管理 Claude Code 与 Codex 等编码 agent
- 让另一个厂商的模型 review 当前 agent 的改动
- 审计每次模型调用的内容与花费
- 多个会话并行修改同一份代码而不互相干扰

## 场景标签

`编码 Agent` `LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentBus sits between your coding agents and every model vendor. It runs the agents you already
> L18: - **You see every model call**, and what it cost: exactly what each model was sent, piece by piece,

## 星数曲线

```mermaid
xychart-beta
    title "StaysUp/agentbus 星数(近 15 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 20 --> 99
    line [26, 37, 40, 59, 60, 62, 67, 71, 75, 77, 78, 81, 86, 89, 93]
```

2026-11-10 26 → 2026-11-29 93（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `90b91e0f14d7` · [字段定义](../../DATASET.md)*
